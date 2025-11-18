# AGENTS.md - AI Agent Instructions

## Loyiha haqida

Bu VPN/WireGuard asosidagi bandwidth sharing platformasi. Foydalanuvchilar o'z internetidan ulashib USDT BEP-20 orqali daromad olishadi.

## Texnologiyalar

- Backend: Python 3.11+ (FastAPI)
- Bot: Python (aiogram 3.x)
- Database: PostgreSQL 15+
- Cache: Redis
- VPN: WireGuard
- Blockchain: Web3.py (USDT BEP-20 - BSC)

## Ishga tushirish

### Development

```bash
# Virtual environment
python -m venv venv
venv\Scripts\activate  # Windows

# Dependencies
pip install -r requirements.txt

# .env sozlash
copy .env.example .env
# .env faylini to'ldiring (MUHIM!)

# Database initialization
python database/init.py

# Seed buyers (optional)
python database/seed_buyers.py
```

### Docker bilan (Tavsiya etiladi)

```bash
# Windows
start.bat

# Linux/Mac
chmod +x start.sh
./start.sh

# Yoki qo'lda:
docker-compose up -d
python database/init.py
python database/seed_buyers.py

# Loglarni ko'rish
docker-compose logs -f

# To'xtatish
docker-compose down
```

### Alohida servislar

```bash
# Backend
cd backend
uvicorn main:app --reload

# Bot
cd bot
python main.py

# Traffic Collector
cd services/traffic-collector
python collector.py

# Security Filter
cd services/security-filter
python filter.py

# Payout Worker
cd services/payout-worker
python payout.py
```

## Test qilish

```bash
# Backend API test
curl http://localhost:8000/health

# Database connection test
psql postgresql://user:password@localhost:5432/bandwidth_platform

# WireGuard check
wg show wg0
```

## Muhim fayllar

- `database/schema.sql` - Database schema
- `.env` - Environment variables (git ignore)
- `backend/main.py` - Backend API entry point
- `bot/main.py` - Telegram bot entry point
- `backend/app/wireguard.py` - WireGuard manager

## API Endpoints

- `POST /api/tunnels/create` - Tunnel yaratish
- `GET /api/tunnels/{id}/config` - Config olish
- `GET /api/tunnels/{id}/stats` - Statistika
- `POST /api/buyers/allocate` - Trafik ajratish
- `GET /api/admin/users` - Userlar ro'yxati
- `GET /api/admin/stats/overview` - Umumiy statistika

## Environment Variables

Kerakli muhim o'zgaruvchilar:

```
DATABASE_URL=postgresql://...
TELEGRAM_BOT_TOKEN=...
WG_SERVER_ENDPOINT=your.server.ip:51820
WG_SERVER_PRIVATE_KEY=...
BSC_RPC_URL=https://bsc-dataseed.binance.org/
HOT_WALLET_PRIVATE_KEY=...
```

## Code Style

- Python: PEP 8
- Logging: logging module
- Async: asyncio, asyncpg
- Error handling: try/except with logging

## Xavfsizlik

- Private keylar shifrlangan saqlanadi
- Wallet private key .env da (git ignore)
- API keys database da
- Admin panelda authentication kerak (TODO)
