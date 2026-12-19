import asyncio
import json
import sqlite3
from datetime import datetime, timezone, timedelta
import aiohttp

BOT_TOKEN = "9222742975:AAEfJ3QaK6ejwTh4X2PM_ZExUuG-pQJ3n-U"
CHAT_ID = "@AIMRZERO_BOT"  # hoặc -100xxxxxxxxxx
BASE_URL = f"https://api.telegram.org/bot9222742975:AAEfJ3QaK6ejwTh4X2PM_ZExUuG-pQJ3n-U/getMe"

SYMBOL = "BTCUSDT"
CYCLE_SEC = 30
STAKE = 1.0
PAYOUT_RATE = 0.95
BANNER_BUY = "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSHYADG33DX_2Bn0ee0QcCUgqUnii9TTkiNq8U2BHOT2CdOfi-8RrsfmTqv&s=10"
BANNER_SELL = "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSHYADG33DX_2Bn0ee0QcCUgqUnii9TTkiNq8U2BHOT2CdOfi-8RrsfmTqv&s=10"
BANNER_WAIT = "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSHYADG33DX_2Bn0ee0QcCUgqUnii9TTkiNq8U2BHOT2CdOfi-8RrsfmTqv&s=10"
VN_TZ = timezone(timedelta(hours=7))


def init_db(path="signals_30s.db"):
    conn = sqlite3.connect(path)
    conn.execute("""
        CREATE TABLE IF NOT EXISTS sessions (
            slot_id INTEGER PRIMARY KEY,
            session_code INTEGER NOT NULL,
            message_id INTEGER,
            side TEXT NOT NULL,
            entry_price REAL NOT NULL,
            stake REAL NOT NULL,
            settled INTEGER DEFAULT 0,
            pnl REAL DEFAULT 0
        )
    """)
    conn.commit()
    return conn


def calc_rsi(prices, period=14):
    if len(prices) < period + 1:
        return 50.0
    gains, losses = [], []
    for i in range(1, len(prices)):
        d = prices[i] - prices[i - 1]
        gains.append(max(d, 0.0))
        losses.append(max(-d, 0.0))
    avg_g = sum(gains[-period:]) / period
    avg_l = sum(losses[-period:]) / period
    if avg_l == 0:
        return 100.0
    rs = avg_g / avg_l
    return 100.0 - (100.0 / (1.0 + rs))


def build_signal(prices, vol_bucket, vol_avg):
    rsi = calc_rsi(prices, 14)
    vol_ratio = round((vol_bucket / vol_avg) * 100) if vol_avg > 0 else 100

    if rsi >= 58:
        side, trend, banner = "MUA", "BULLISH", BANNER_BUY
    elif rsi <= 42:
        side, trend, banner = "BÁN", "BEARISH", BANNER_SELL
    else:
        side, trend, banner = "CHỜ", "SIDEWAYS", BANNER_WAIT

    confidence = min(95, max(55, int(50 + abs(rsi - 50) * 1.8)))
    return {
        "price": prices[-1],
        "rsi": round(rsi, 1),
        "vol": vol_ratio,
        "side": side,
        "trend": trend,
        "confidence": confidence,
        "banner": banner,
    }


def calc_real_pnl(side: str, entry_price: float, close_price: float, stake: float) -> float:
    if side == "CHỜ" or close_price == entry_price:
        return 0.0
    win = (side == "MUA" and close_price > entry_price) or (side == "BÁN" and close_price < entry_price)
    return round(stake * PAYOUT_RATE if win else -stake, 2)


async def tg_post(session, method, payload):
    async with session.post(f"{BASE_URL}/{method}", json=payload, timeout=15) as r:
        return await r.json()


async def fetch_current_price(session):
    url = f"https://api.binance.com/api/v3/ticker/price?symbol={SYMBOL}"
    async with session.get(url, timeout=10) as r:
        data = await r.json()
        return float(data["price"])


async def settle_and_open(session, conn, slot_id: int, price: float, prices: list, vols: list, base_code: int):
    cur = conn.execute(
        "SELECT slot_id, session_code, message_id, side, entry_price, stake "
        "FROM sessions WHERE settled = 0 AND slot_id < ? ORDER BY slot_id DESC LIMIT 1",
        (slot_id,),
    ).fetchone()

    if cur:
        prev_slot, prev_code, prev_msg_id, prev_side, entry_px, stake = cur
        pnl = calc_real_pnl(prev_side, entry_px, price, stake)
        conn.execute(
            "UPDATE sessions SET settled = 1, pnl = ? WHERE slot_id = ?",
            (pnl, prev_slot),
        )
        conn.commit()

        icon = "⚪" if prev_side == "CHỜ" else ("✅" if pnl > 0 else "❌")
        sign = "+" if pnl > 0 else ""
        text = (
            f"Phiên {prev_code} {icon} {sign}{pnl:.2f}$ "
            f"(Entry: {entry_px:.2f} → Exit: {price:.2f})"
        )
        payload = {"chat_id": CHAT_ID, "text": text}
        if prev_msg_id:
            payload["reply_to_message_id"] = prev_msg_id
        await tg_post(session, "sendMessage", payload)

    if conn.execute("SELECT 1 FROM sessions WHERE slot_id = ?", (slot_id,)).fetchone():
        return

    total_rows = conn.execute("SELECT COUNT(*) FROM sessions").fetchone()[0]
    session_code = base_code + total_rows + 1
    vol_avg = sum(vols[-10:]) / max(1, len(vols[-10:]))
    sig = build_signal(prices, vols[-1] if vols else 0.0, vol_avg)

    now_vn = datetime.now(VN_TZ).strftime("%H:%M:%S")
    dot = "🟢" if sig["side"] == "MUA" else ("🔴" if sig["side"] == "BÁN" else "🟡")
    caption = (
        f"{dot} <b>MR.ZERO AI TRADING</b>\n\n"
        f"📊 Tỉ Giá: BTC/USDT | ⏱ Khung 30S\n"
        f"🎯 Hãy Vào Lệnh : {sig['side']} {dot}\n"
        f"💰 Số Tiền Vào Lệnh: {STAKE:.0f}$\n\n"
        f"📈 Độ Tin Cậy: {sig['confidence']}%\n\n"
        f"📉 RSI {sig['rsi']} | VOL IDX {sig['vol']}\n"
        f"✅ Trạng Thái NĐT: {sig['trend']}\n"
        f"⏳ Phiên Giao dịch: {now_vn} (#{session_code})"
    )
    res = await tg_post(
        session,
        "sendPhoto",
        {
            "chat_id": CHAT_ID,
            "photo": sig["banner"],
            "caption": caption,
            "parse_mode": "HTML",
        },
    )
    msg_id = res.get("result", {}).get("message_id")

    conn.execute(
        "INSERT INTO sessions (slot_id, session_code, message_id, side, entry_price, stake, settled) "
        "VALUES (?, ?, ?, ?, ?, ?, 0)",
        (slot_id, session_code, msg_id, sig["side"], price, STAKE),
    )
    conn.commit()


async def run_bot():
    conn = init_db()
    ws_url = f"wss://stream.binance.com:9443/ws/{SYMBOL.lower()}@aggTrade"
    base_code = 882553

    prices = []
    vols = []
    bucket_vol = 0.0
    last_slot = None

    async with aiohttp.ClientSession() as session:
        init_px = await fetch_current_price(session)
        prices = [init_px] * 15
        vols = [1.0] * 10

        while True:
            try:
                async with session.ws_connect(ws_url, heartbeat=20) as ws:
                    async for msg in ws:
                        if msg.type != aiohttp.WSMsgType.TEXT:
                            continue
                        data = json.loads(msg.data)
                        px = float(data["p"])
                        qty = float(data["q"])
                        ts_sec = int(data["T"]) // 1000
                        slot_id = ts_sec // CYCLE_SEC

                        if last_slot is None:
                            last_slot = slot_id

                        if slot_id > last_slot:
                            prices.append(px)
                            prices = prices[-60:]
                            vols.append(bucket_vol)
                            vols = vols[-30:]

                            await settle_and_open(
                                session, conn, slot_id, px, prices, vols, base_code
                            )
                            bucket_vol = 0.0
                            last_slot = slot_id

                        bucket_vol += qty
            except Exception as e:
                print(f"[WS reconnect] {e}")
                await asyncio.sleep(3)


if __name__ == "__main__":
    asyncio.run(run_bot())
