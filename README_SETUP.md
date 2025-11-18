# Bandwidth Sharing Platform - Setup Guide

## To'liq o'rnatish qo'llanmasi

### 1. Talablar

- **Server**: Linux (Ubuntu 20.04+ tavsiya etiladi)
- **Python**: 3.11+
- **PostgreSQL**: 15+
- **Redis**: 7+
- **WireGuard**: Installed on server
- **Docker & Docker Compose** (tavsiya etiladi)

### 2. WireGuard Server sozlash

```bash
# WireGuard o'rnatish (Ubuntu)
sudo apt update
sudo apt install wireguard

# Server keypair yaratish
wg genkey | tee server_privatekey | wg pubkey > server_publickey

# Server private key
cat server_privatekey

# Server public key (bu clientlarga kerak!)
cat server_publickey

# WireGuard interface sozlash
sudo nano /etc/wireguard/wg0.conf
```

**wg0.conf** (server):
```ini
[Interface]
PrivateKey = <server_privatekey>
Address = 10.8.0.1/24
ListenPort = 51820
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE

# Peers will be added dynamically by backend
```

```bash
# IP forwarding yoqish
sudo sysctl -w net.ipv4.ip_forward=1
echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.conf

# WireGuard ishga tushirish
sudo wg-quick up wg0
sudo systemctl enable wg-quick@wg0
```

### 3. Loyihani clone qilish

```bash
git clone https://github.com/yourusername/bandwidth-sharing-platform.git
cd bandwidth-sharing-platform
```

### 4. Environment o'rnatish

```bash
# .env faylini yaratish
cp .env.example .env
nano .env
```

**MUHIM: .env faylini to'ldiring:**

```bash
# Database
DATABASE_URL=postgresql://bandwidth_user:STRONG_PASSWORD@localhost:5432/bandwidth_platform
REDIS_URL=redis://localhost:6379/0

# Telegram Bot
TELEGRAM_BOT_TOKEN=123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11  # @BotFather dan oling
TELEGRAM_ADMIN_CHAT_ID=your_telegram_user_id  # @userinfobot dan oling

# WireGuard
WG_INTERFACE=wg0
WG_SERVER_ENDPOINT=your.server.ip:51820  # Server public IP
WG_SERVER_PUBLIC_KEY=<cat server_publickey>  # ⚠️ PUBLIC key!
WG_SERVER_PRIVATE_KEY=<cat server_privatekey>  # Faqat server uchun
WG_SUBNET=10.8.0.0/24
WG_DNS=1.1.1.1,8.8.8.8

# Security
SECRET_KEY=generate_random_32_chars_here
ENCRYPTION_KEY=<python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())">

# Pricing
PRICE_PER_GB_USDT=0.75

# Blockchain (BEP-20 BSC)
BSC_RPC_URL=https://bsc-dataseed.binance.org/
USDT_CONTRACT_ADDRESS=0x55d398326f99059fF775485246999027B3197955  # BSC USDT
HOT_WALLET_ADDRESS=0xYourWalletAddress
HOT_WALLET_PRIVATE_KEY=your_wallet_private_key  # ⚠️ XAVFSIZ SAQLANG!

# Payout Settings
MIN_PAYOUT_AMOUNT=10.0
PAYOUT_FEE_USDT=0.5
```

### 5. Docker bilan ishga tushirish (TAVSIYA)

```bash
# Windows
start.bat

# Linux/Mac
chmod +x start.sh
./start.sh
```

Bu script avtomatik:
- Docker containerlarni ishga tushiradi
- Database yaratadi va migrate qiladi
- Test buyerlarni seed qiladi

### 6. Manual o'rnatish (Docker siz)

```bash
# Python virtual environment
python3 -m venv venv
source venv/bin/activate  # Linux/Mac
# yoki
venv\Scripts\activate  # Windows

# Dependencies
pip install -r requirements.txt

# PostgreSQL database yaratish
sudo -u postgres psql
CREATE DATABASE bandwidth_platform;
CREATE USER bandwidth_user WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE bandwidth_platform TO bandwidth_user;
\q

# Database init
python database/init.py

# Seed buyers
python database/seed_buyers.py
```

**Servislarni ishga tushirish:**

```bash
# Terminal 1 - Backend
cd backend
uvicorn main:app --host 0.0.0.0 --port 8000

# Terminal 2 - Bot
cd bot
python main.py

# Terminal 3 - Traffic Collector
cd services/traffic-collector
python collector.py

# Terminal 4 - Security Filter
cd services/security-filter
python filter.py

# Terminal 5 - Payout Worker
cd services/payout-worker
python payout.py
```

### 7. Tekshirish

```bash
# Backend API
curl http://localhost:8000/health
# {"status":"healthy"}

# Database
psql postgresql://bandwidth_user:password@localhost:5432/bandwidth_platform
\dt  # Jadvallarni ko'rish
SELECT * FROM settings;
\q

# WireGuard
sudo wg show wg0

# Docker logs
docker-compose logs -f backend
docker-compose logs -f bot
```

### 8. Bot ishlatish

1. Telegram da botingizni toping: `@YourBotUsername`
2. `/start` - Ro'yxatdan o'tish
3. WireGuard config faylini yuklab oling
4. WireGuard app ga import qiling:
   - [Windows](https://www.wireguard.com/install/)
   - [macOS](https://apps.apple.com/us/app/wireguard/id1451685025)
   - [iOS](https://apps.apple.com/us/app/wireguard/id1441195209)
   - [Android](https://play.google.com/store/apps/details?id=com.wireguard.android)
5. Connect bosing!

### 9. Admin paneli (TODO)

Admin API endpoints:
- `GET /api/admin/stats/overview` - Umumiy statistika
- `GET /api/admin/users` - Barcha foydalanuvchilar
- `GET /api/admin/tunnels` - Barcha tunnellar
- `GET /api/admin/abuse-log` - Xavfsizlik loglari

### 10. Monitoring

```bash
# Prometheus (agar sozlagan bo'lsangiz)
http://localhost:9090

# Loglarni ko'rish
docker-compose logs -f

# Tunnel statistics
sudo wg show wg0

# Database stats
psql bandwidth_platform -c "SELECT * FROM user_stats;"
```

### 11. Xavfsizlik

⚠️ **MUHIM XAVFSIZLIK CHORALARI:**

1. **.env faylini hech qachon Git ga commit qilmang!**
2. **HOT_WALLET_PRIVATE_KEY ni xavfsiz joyda saqlang**
3. **PostgreSQL parolini strong qiling**
4. **Production da firewall sozlang:**
   ```bash
   sudo ufw allow 51820/udp  # WireGuard
   sudo ufw allow 22/tcp     # SSH
   sudo ufw allow 80/tcp     # HTTP (optional)
   sudo ufw allow 443/tcp    # HTTPS (optional)
   sudo ufw enable
   ```
5. **HTTPS ni yoqing (Let's Encrypt + nginx)**
6. **Regular backuplar qiling**

### 12. Troubleshooting

**WireGuard peer qo'shilmayapti:**
```bash
# Logs tekshirish
docker-compose logs backend

# Manual peer qo'shish
sudo wg set wg0 peer <PUBLIC_KEY> allowed-ips 10.8.0.100/32
```

**Database connection xatosi:**
```bash
# PostgreSQL ishlayaptimi?
sudo systemctl status postgresql

# Connection test
psql $DATABASE_URL
```

**Bot javob bermayapti:**
```bash
# Bot logs
docker-compose logs bot

# Token to'g'rimi?
echo $TELEGRAM_BOT_TOKEN
```

### 13. Production deployment

Production uchun qo'shimcha:
- Nginx reverse proxy
- SSL/TLS (Let's Encrypt)
- Automated backups
- Log rotation
- Rate limiting
- DDoS protection

### 14. Qo'llab-quvvatlash

Issues: https://github.com/yourusername/bandwidth-sharing-platform/issues

## To'liq tayyorlangan! 🎉

Sizning bandwidth sharing platformangiz ishlashga tayyor.
