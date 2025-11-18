# ⚡ TEZKOR ISHGA TUSHIRISH - 1 SOAT

## ✅ Pre-Checklist (5 daqiqa)

**Serverda borligini tekshiring:**
```bash
# WireGuard
wg --version

# Docker
docker --version
docker-compose --version

# Python
python3 --version  # 3.11+

# PostgreSQL (agar local)
psql --version
```

---

## 🔧 1-QADAM: WireGuard Sozlash (10 daqiqa)

```bash
# WireGuard o'rnatish (Ubuntu)
sudo apt update
sudo apt install wireguard -y

# Server keypair yaratish
cd /etc/wireguard
sudo wg genkey | sudo tee server_privatekey | sudo wg pubkey | sudo tee server_publickey

# Private key
sudo cat server_privatekey
# COPY THIS! Kerak bo'ladi

# Public key
sudo cat server_publickey
# COPY THIS! Client configlarga kerak

# wg0.conf yaratish
sudo nano /etc/wireguard/wg0.conf
```

**wg0.conf ga quyidagini yozing:**
```ini
[Interface]
PrivateKey = <server_privatekey>
Address = 10.8.0.1/24
ListenPort = 51820
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE
```

**eth0 o'rniga sizning network interface:**
```bash
ip route | grep default
# Result: default via X.X.X.X dev ens3
# Use: ens3 (yoki eth0)
```

```bash
# IP forwarding yoqish
sudo sysctl -w net.ipv4.ip_forward=1
echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.conf

# WireGuard ishga tushirish
sudo wg-quick up wg0
sudo systemctl enable wg-quick@wg0

# Tekshirish
sudo wg show wg0
```

---

## 🔧 2-QADAM: Loyihani Yuklash (2 daqiqa)

```bash
# Git clone (yoki upload via SCP)
cd ~
git clone <your-repo-url> bandwidth-sharing-platform
cd bandwidth-sharing-platform

# Yoki SCP orqali (local mashinadan):
# scp -r C:\Users\Administrator\bandwidth-sharing-platform user@server:/home/user/
```

---

## 🔧 3-QADAM: .env Sozlash (5 daqiqa)

```bash
cp .env.example .env
nano .env
```

**MINIMAL KERAKLI SOZLAMALAR:**

```bash
# Database (default OK agar Docker)
DATABASE_URL=postgresql://bandwidth_user:STRONG_PASSWORD_HERE@localhost:5432/bandwidth_platform
POSTGRES_PASSWORD=STRONG_PASSWORD_HERE

# Telegram Bot (MUHIM!)
TELEGRAM_BOT_TOKEN=1234567890:ABCDEFGHIJKLMNOPQRSTUVWXYZ  # @BotFather
TELEGRAM_ADMIN_CHAT_ID=123456789  # @userinfobot

# WireGuard (MUHIM!)
WG_SERVER_ENDPOINT=YOUR_SERVER_IP:51820  # 123.45.67.89:51820
WG_SERVER_PUBLIC_KEY=<cat /etc/wireguard/server_publickey>
WG_SERVER_PRIVATE_KEY=<cat /etc/wireguard/server_privatekey>

# Security (generate qiling!)
SECRET_KEY=$(openssl rand -hex 32)
ENCRYPTION_KEY=$(python3 -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())")

# Blockchain (MUHIM!)
HOT_WALLET_ADDRESS=0xYourBEP20WalletAddress
HOT_WALLET_PRIVATE_KEY=your_private_key_NO_0x
```

**Tez generate:**
```bash
# SECRET_KEY
openssl rand -hex 32

# ENCRYPTION_KEY
python3 -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

---

## 🔧 4-QADAM: Docker bilan Ishga Tushirish (10 daqiqa)

```bash
# Automatic script
chmod +x start.sh
./start.sh

# Yoki qo'lda:
docker-compose up -d
sleep 10
python3 database/init.py
python3 database/seed_buyers.py
```

**Loglarni ko'rish:**
```bash
docker-compose logs -f
```

**Muammo bo'lsa:**
```bash
docker-compose down
docker-compose up -d
docker-compose logs backend
```

---

## ✅ 5-QADAM: Tekshirish (3 daqiqa)

### Backend API
```bash
curl http://localhost:8000/health
# Expected: {"status":"healthy"}
```

### Database
```bash
docker exec -it bandwidth_postgres psql -U bandwidth_user -d bandwidth_platform -c "SELECT * FROM settings;"
```

### WireGuard
```bash
sudo wg show wg0
# Ko'rinishi kerak: interface wg0, peers yo'q (hali)
```

### Bot
Telegram da botingizni toping va `/start` yuboring

---

## 🔥 XATOLARNI TUZATISH

### "wg: command not found"
```bash
sudo apt install wireguard
```

### "Permission denied: /dev/net/tun"
```bash
# Docker compose da allaqachon bor:
# privileged: true
# cap_add: NET_ADMIN
# devices: /dev/net/tun
```

### "Backend unhealthy"
```bash
docker-compose logs backend
# Ko'p hollarda: WireGuard yo'q yoki .env xato
```

### "Bot not responding"
```bash
docker-compose logs bot
# TELEGRAM_BOT_TOKEN to'g'rimi?
```

### "Database connection failed"
```bash
docker-compose ps
# postgres healthy bo'lishi kerak
docker-compose restart postgres
```

---

## 🎯 FINAL TEST

1. Telegram bot `/start`
2. Config file yuklab olish
3. WireGuard app ga import qilish
4. Connect
5. Server check:
```bash
sudo wg show wg0
# Yangi peer ko'rinishi kerak!
```

6. Traffic test:
```bash
# Client tomondan internet ishlatish
# 30 sekund kutish
# Bot `/balance` - balans oshgan bo'lishi kerak
```

---

## ⏱️ UMUMIY VAQT: ~30-40 DAQIQA

- WireGuard: 10 min
- Loyiha setup: 5 min
- .env: 5 min
- Docker: 10 min
- Test: 5 min
- **Reserve: 20 min (troubleshooting)**

---

## 🆘 YORDAM KERAK BO'LSA

1. Loglarni yig'ing:
```bash
docker-compose logs > logs.txt
sudo wg show wg0 > wg_status.txt
cat .env | grep -v PRIVATE_KEY > env_safe.txt
```

2. README_SETUP.md va DEPLOYMENT_CHECKLIST.md ni o'qing

3. Issues: GitHub repo

**Omad! 🚀**
