"""
BTC signal bot: Binance -> RSI/EMA/MACD -> Telegram, tự ghi kết quả THẬT để thống kê win rate.

Cài đặt:
    pip install requests

Chạy:
    export TELEGRAM_TOKEN="123456:ABC..."     # lấy từ @BotFather
    export TELEGRAM_CHAT_ID="-100xxxxxxxxxx"  # id kênh/nhóm/chat (bot phải là admin của kênh)
    python btc_signal_bot.py

Biến tùy chọn:
    SYMBOL=BTCUSDT  INTERVAL=1m  HORIZON=5   (số nến chờ để chấm kết quả)
    BINANCE_BASE=https://data-api.binance.vision   (nếu api.binance.com bị chặn ở vùng của bạn)

Quy tắc chấm kết quả (cố định, không chỉnh sau khi biết kết quả):
    - Tín hiệu phát ra lúc nến đóng cửa, giá vào = giá đóng cửa của nến đó.
    - Sau HORIZON nến, so giá đóng cửa với giá vào.
    - BUY thắng nếu giá cao hơn, SELL thắng nếu giá thấp hơn, bằng nhau = HÒA (không tính vào win rate).
    - Chưa trừ phí/trượt giá. Win rate thực tế thường quanh 50%, đừng ngạc nhiên nếu vậy.
"""

import logging
import os
import sqlite3
import sys
import time

import requests

# ---------------------------------------------------------------- cấu hình
TOKEN = os.getenv("TELEGRAM_TOKEN", "")
CHAT_ID = os.getenv("TELEGRAM_CHAT_ID", "")
SYMBOL = os.getenv("SYMBOL", "BTCUSDT")
INTERVAL = os.getenv("INTERVAL", "1m")
HORIZON = int(os.getenv("HORIZON", "5"))
BINANCE_BASE = os.getenv("BINANCE_BASE", "https://api.binance.com")
DB_PATH = os.getenv("DB_PATH", "signals.db")
POLL_SECONDS = 10
CANDLE_LIMIT = 200

INTERVAL_MS = {"1m": 60_000, "3m": 180_000, "5m": 300_000, "15m": 900_000}[INTERVAL]

DISCLAIMER = (
    "⚠️ Đây KHÔNG phải lời khuyên đầu tư. Chỉ là tín hiệu kỹ thuật tự động, "
    "có thể sai. Giao dịch có rủi ro mất vốn."
)

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")
log = logging.getLogger("btc-bot")


# ---------------------------------------------------------------- chỉ báo
def ema(values, period):
    k = 2 / (period + 1)
    out = [values[0]]
    for v in values[1:]:
        out.append(v * k + out[-1] * (1 - k))
    return out


def rsi(closes, period=14):
    """RSI kiểu Wilder. Trả về list cùng độ dài, phần đầu là None."""
    out = [None] * len(closes)
    if len(closes) <= period:
        return out
    gains, losses = [], []
    for i in range(1, period + 1):
        d = closes[i] - closes[i - 1]
        gains.append(max(d, 0))
        losses.append(max(-d, 0))
    avg_gain = sum(gains) / period
    avg_loss = sum(losses) / period

    def calc(g, l):
        return 100.0 if l == 0 else 100 - 100 / (1 + g / l)

    out[period] = calc(avg_gain, avg_loss)
    for i in range(period + 1, len(closes)):
        d = closes[i] - closes[i - 1]
        avg_gain = (avg_gain * (period - 1) + max(d, 0)) / period
        avg_loss = (avg_loss * (period - 1) + max(-d, 0)) / period
        out[i] = calc(avg_gain, avg_loss)
    return out


def macd(closes, fast=12, slow=26, signal=9):
    ema_fast, ema_slow = ema(closes, fast), ema(closes, slow)
    line = [a - b for a, b in zip(ema_fast, ema_slow)]
    sig = ema(line, signal)
    hist = [a - b for a, b in zip(line, sig)]
    return line, sig, hist


def decide(closes):
    """
    Quy tắc đơn giản, minh bạch:
      BUY : EMA9 cắt lên EMA21, MACD histogram > 0, RSI < 70
      SELL: EMA9 cắt xuống EMA21, MACD histogram < 0, RSI > 30
    Trả về (side | None, dict chỉ báo).
    """
    e9, e21 = ema(closes, 9), ema(closes, 21)
    _, _, hist = macd(closes)
    r = rsi(closes)
    info = {"rsi": r[-1], "ema9": e9[-1], "ema21": e21[-1], "macd_hist": hist[-1]}
    if r[-1] is None:
        return None, info

    crossed_up = e9[-2] <= e21[-2] and e9[-1] > e21[-1]
    crossed_down = e9[-2] >= e21[-2] and e9[-1] < e21[-1]

    if crossed_up and hist[-1] > 0 and r[-1] < 70:
        return "BUY", info
    if crossed_down and hist[-1] < 0 and r[-1] > 30:
        return "SELL", info
    return None, info


# ---------------------------------------------------------------- Binance
def fetch_closed_candles():
    """Lấy nến, bỏ nến cuối (đang chạy, chưa đóng). Trả về list (open_time, close, volume)."""
    resp = requests.get(
        f"{BINANCE_BASE}/api/v3/klines",
        params={"symbol": SYMBOL, "interval": INTERVAL, "limit": CANDLE_LIMIT},
        timeout=10,
    )
    resp.raise_for_status()
    rows = resp.json()[:-1]
    return [(int(r[0]), float(r[4]), float(r[5])) for r in rows]


# ---------------------------------------------------------------- Telegram
def tg_send(text):
    if not TOKEN or not CHAT_ID:
        log.warning("Chưa cấu hình Telegram, chỉ in ra console:\n%s", text)
        return
    try:
        r = requests.post(
            f"https://api.telegram.org/bot{TOKEN}/sendMessage",
            json={"chat_id": CHAT_ID, "text": text},
            timeout=10,
        )
        if not r.ok:
            log.error("Telegram lỗi: %s", r.text)
    except requests.RequestException as e:
        log.error("Không gửi được Telegram: %s", e)


_update_offset = 0


def tg_poll_commands():
    """Trả lời /stats khi có người nhắn bot. (Không áp dụng cho channel post.)"""
    global _update_offset
    if not TOKEN:
        return
    try:
        r = requests.get(
            f"https://api.telegram.org/bot{TOKEN}/getUpdates",
            params={"offset": _update_offset, "timeout": 0},
            timeout=10,
        )
        for upd in r.json().get("result", []):
            _update_offset = upd["update_id"] + 1
            text = (upd.get("message") or {}).get("text", "")
            if text.startswith("/stats"):
                tg_send(stats_text())
    except Exception as e:  # noqa: BLE001
        log.debug("poll lỗi: %s", e)


# ---------------------------------------------------------------- lưu trữ
def db_connect():
    db = sqlite3.connect(DB_PATH)
    db.execute(
        """CREATE TABLE IF NOT EXISTS signals (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            candle_open_time INTEGER UNIQUE,
            side TEXT, entry REAL, rsi REAL,
            resolve_open_time INTEGER,
            exit_price REAL, result TEXT   -- NULL = đang chờ; WIN / LOSS / DRAW
        )"""
    )
    db.commit()
    return db


def stats_text(db=None):
    own = db is None
    db = db or db_connect()
    wins, losses, draws, pending = (
        db.execute("SELECT COUNT(*) FROM signals WHERE result='WIN'").fetchone()[0],
        db.execute("SELECT COUNT(*) FROM signals WHERE result='LOSS'").fetchone()[0],
        db.execute("SELECT COUNT(*) FROM signals WHERE result='DRAW'").fetchone()[0],
        db.execute("SELECT COUNT(*) FROM signals WHERE result IS NULL").fetchone()[0],
    )
    if own:
        db.close()
    decided = wins + losses
    rate = f"{wins / decided * 100:.1f}%" if decided else "chưa có dữ liệu"
    return (
        f"📊 THỐNG KÊ THẬT ({SYMBOL}, {INTERVAL}, chấm sau {HORIZON} nến)\n"
        f"Thắng: {wins} | Thua: {losses} | Hòa: {draws} | Đang chờ: {pending}\n"
        f"Win rate: {rate} (trên {decided} lệnh đã chốt)\n"
        f"Chưa tính phí/trượt giá.\n\n{DISCLAIMER}"
    )


# ---------------------------------------------------------------- vòng lặp chính
def resolve_pending(db, candles):
    by_time = {t: c for t, c, _ in candles}
    rows = db.execute(
        "SELECT id, side, entry, resolve_open_time FROM signals WHERE result IS NULL"
    ).fetchall()
    for sid, side, entry, resolve_t in rows:
        exit_price = by_time.get(resolve_t)
        if exit_price is None:
            if resolve_t < candles[0][0]:  # quá cũ, không còn dữ liệu để chấm
                db.execute("UPDATE signals SET result='DRAW' WHERE id=?", (sid,))
                db.commit()
            continue
        if exit_price == entry:
            result = "DRAW"
        elif (side == "BUY") == (exit_price > entry):
            result = "WIN"
        else:
            result = "LOSS"
        db.execute(
            "UPDATE signals SET exit_price=?, result=? WHERE id=?",
            (exit_price, result, sid),
        )
        db.commit()
        icon = {"WIN": "✅ THẮNG", "LOSS": "❌ THUA", "DRAW": "➖ HÒA"}[result]
        tg_send(
            f"{icon} | {side} {SYMBOL}\n"
            f"Vào: {entry:,.2f} → Chốt: {exit_price:,.2f} "
            f"({(exit_price - entry) / entry * 100:+.3f}%)\n\n{stats_text(db)}"
        )


def main():
    if not TOKEN or not CHAT_ID:
        log.warning("Thiếu TELEGRAM_TOKEN / TELEGRAM_CHAT_ID: bot sẽ chỉ in ra console.")
    db = db_connect()
    last_processed = None
    tg_send(f"🤖 Bot đã khởi động ({SYMBOL}, {INTERVAL}).\n{DISCLAIMER}")

    while True:
        try:
            candles = fetch_closed_candles()
            latest_t, latest_close, latest_vol = candles[-1]

            if latest_t != last_processed:
                last_processed = latest_t
                resolve_pending(db, candles)

                closes = [c for _, c, _ in candles]
                side, ind = decide(closes)
                log.info("nến %s close=%.2f rsi=%s -> %s", latest_t, latest_close,
                         f"{ind['rsi']:.1f}" if ind["rsi"] else None, side)

                if side:
                    resolve_t = latest_t + HORIZON * INTERVAL_MS
                    try:
                        db.execute(
                            "INSERT INTO signals (candle_open_time, side, entry, rsi, resolve_open_time)"
                            " VALUES (?,?,?,?,?)",
                            (latest_t, side, latest_close, ind["rsi"], resolve_t),
                        )
                        db.commit()
                    except sqlite3.IntegrityError:
                        pass  # đã xử lý nến này rồi
                    else:
                        emoji = "🟢" if side == "BUY" else "🔴"
                        tg_send(
                            f"{emoji} TÍN HIỆU {side} | {SYMBOL} | khung {INTERVAL}\n"
                            f"Giá vào: {latest_close:,.2f}\n"
                            f"RSI: {ind['rsi']:.1f} | EMA9: {ind['ema9']:,.2f} | "
                            f"EMA21: {ind['ema21']:,.2f}\n"
                            f"MACD hist: {ind['macd_hist']:+.2f} | Vol: {latest_vol:.2f}\n"
                            f"Sẽ chấm kết quả sau {HORIZON} nến.\n\n{DISCLAIMER}"
                        )

            tg_poll_commands()
        except requests.RequestException as e:
            log.error("Lỗi mạng/Binance: %s", e)
        except KeyboardInterrupt:
            log.info("Dừng bot.")
            sys.exit(0)
        except Exception:  # noqa: BLE001
            log.exception("Lỗi không mong đợi")
        time.sleep(POLL_SECONDS)


if __name__ == "__main__":
    main()
