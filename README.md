# 🌐 Bandwidth Sharing Platform

**VPN/WireGuard asosidagi bandwidth ulashish va USDT (BEP-20) orqali daromad olish platformasi**

[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.109-green.svg)](https://fastapi.tiangolo.com/)
[![Docker](https://img.shields.io/badge/Docker-Ready-blue.svg)](https://www.docker.com/)
[![WireGuard](https://img.shields.io/badge/WireGuard-Enabled-orange.svg)](https://www.wireguard.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 📖 Loyiha haqida

Bu platforma foydalanuvchilarga o'z internet trafigini ulashish va har 1 GB uchun USDT (BEP-20) orqali daromad olish imkonini beradi.

**Asosiy xususiyatlar:**
- 🔐 WireGuard VPN tunnel (xavfsiz)
- 📊 Real-time trafik monitoring
- 💰 Avtomatik balans hisoblash
- 💸 USDT BEP-20 to'lovlar
- 🤖 Telegram bot orqali boshqaruv
- 🛡️ Xavfsizlik filtrlari (ASN, datacenter detection)
- 🔄 Buyer rotation system
- 📈 Admin panel (API)

## Texnologiya Stack

- **Backend**: Python 3.11+ (FastAPI)
- **Bot**: Python (aiogram 3.x)
- **Database**: PostgreSQL 15+
- **Cache/Queue**: Redis
- **VPN**: WireGuard
- **Blockchain**: Web3.py (USDT BEP-20)
- **Monitoring**: Prometheus + Grafana

## 🏗️ Arxitektura

```
USER → WireGuard Tunnel → Gateway → Security Filter → Buyer Routing → BUYER
          ↓                              ↓                    ↓
    Traffic Stats              Abuse Detection        Balance Update
```

**Servislar:**
- **Backend API** (FastAPI) - Tunnel management, admin endpoints
- **Telegram Bot** (aiogram) - User interface
- **Traffic Collector** - Real-time stats gathering
- **Security Filter** - IP reputation, rate limiting
- **Payout Worker** - USDT BEP-20 payments

## 📁 Loyiha Strukturasi

```
bandwidth-sharing-platform/
├── backend/                # FastAPI backend API
│   ├── app/
│   │   ├── routers/       # API endpoints
│   │   ├── wireguard.py   # WG manager
│   │   └── database.py    # DB connection
│   └── main.py
├── bot/                    # Telegram bot
│   ├── main.py            # Bot handlers
│   ├── database.py        # DB operations
│   └── messages.py        # UZ messages
├── services/              # Microservices
│   ├── traffic-collector/ # Trafik monitoring
│   ├── security-filter/   # Xavfsizlik
│   └── payout-worker/     # USDT payments
├── database/              # PostgreSQL
│   ├── schema.sql         # DB schema
│   ├── init.py            # Initialization
│   └── seed_buyers.py     # Test data
├── docker-compose.yml     # Docker setup
└── start.sh               # Quick start script
```

## 🚀 Tezkor Ishga Tushirish

### 1️⃣ Talablar
- Linux server (Ubuntu 20.04+)
- Python 3.11+
- Docker & Docker Compose
- WireGuard

### 2️⃣ O'rnatish

```bash
# Clone repository
git clone https://github.com/YOUR_USERNAME/bandwidth-platform.git
cd bandwidth-platform

# Configure environment
cp .env.example .env
nano .env  # Fill with your values

# Start all services
chmod +x start.sh
./start.sh
```

### 3️⃣ Verification

```bash
# Check backend
curl http://localhost:8000/health

# Check services
docker-compose ps

# View logs
docker-compose logs -f
```

📚 **To'liq qo'llanma:** [QUICK_START.md](QUICK_START.md)

## 🎯 Qanday Ishlaydi?

### Foydalanuvchi uchun:
1. Telegram bot da `/start`
2. WireGuard config yuklab olish
3. WireGuard app ga import
4. Connect!
5. Internet ishlatish → Balans avtomatik oshadi
6. `/withdraw` - Pul yechish (USDT BEP-20)

### Texnik jarayon:
1. **Tunnel Creation**: User uchun unikal WireGuard keypair
2. **Traffic Monitoring**: Har 30 sekundda stats yig'ish
3. **Balance Update**: `trafik (GB) × narx` avtomatik hisob
4. **Security Check**: IP reputation, rate limiting
5. **Payout**: USDT BEP-20 to'lovlar

## 📊 Features

- ✅ **User Management** - Telegram bot orqali
- ✅ **Tunnel Management** - WireGuard integration
- ✅ **Real-time Stats** - Trafik monitoring
- ✅ **Auto Billing** - Balance avtomatik hisob
- ✅ **Security** - IP filtering, rate limiting
- ✅ **Blockchain** - USDT BEP-20 payments
- ✅ **Admin API** - Statistics, management
- ✅ **Docker Ready** - One-command deployment
