# ✈️ PRE-FLIGHT CHECKLIST - Ishga tushirishdan oldin

## ☑️ 1. SERVER REQUIREMENTS

```bash
# Check kiling:
uname -a                    # Linux kernel
python3 --version           # Python 3.11+
docker --version            # Docker 20.10+
docker-compose --version    # Docker Compose 1.29+
wg --version               # WireGuard

# Disk space
df -h
# Need: 10GB+ free

# RAM
free -h
# Need: 2GB+ (4GB recommended)
```

**MISSING BO'LSA:**
```bash
# Python 3.11
sudo apt update
sudo apt install python3.11 python3.11-venv python3-pip

# Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER

# Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/download/v2.23.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# WireGuard
sudo apt install wireguard
```

---

## ☑️ 2. WIREGUARD SETUP

```bash
# 1. Generate server keys
cd /etc/wireguard
sudo wg genkey | sudo tee server_privatekey | sudo wg pubkey | sudo tee server_publickey

# 2. Save keys
echo "Private: $(sudo cat server_privatekey)"
echo "Public: $(sudo cat server_publickey)"

# 3. Create wg0.conf
sudo bash -c 'cat > /etc/wireguard/wg0.conf << EOF
[Interface]
PrivateKey = $(cat server_privatekey)
Address = 10.8.0.1/24
ListenPort = 51820
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE
EOF'

# 4. Replace eth0 with your interface
ip route | grep default
# Agar ens3 bo'lsa: sed -i 's/eth0/ens3/g' /etc/wireguard/wg0.conf

# 5. Enable IP forwarding
sudo sysctl -w net.ipv4.ip_forward=1
echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.conf

# 6. Start WireGuard
sudo wg-quick up wg0
sudo systemctl enable wg-quick@wg0

# 7. Verify
sudo wg show wg0
```

**EXPECTED OUTPUT:**
```
interface: wg0
  public key: <server public key>
  private key: (hidden)
  listening port: 51820
```

---

## ☑️ 3. FIREWALL

```bash
# UFW (Ubuntu)
sudo ufw allow 51820/udp     # WireGuard
sudo ufw allow 22/tcp        # SSH
sudo ufw allow 80/tcp        # HTTP (optional)
sudo ufw allow 443/tcp       # HTTPS (optional)
sudo ufw --force enable

# Verify
sudo ufw status
```

---

## ☑️ 4. TELEGRAM BOT

**A) Create bot:**
1. Telegram da @BotFather ni toping
2. `/newbot` yuboring
3. Bot nomi va username kiriting
4. **TOKEN ni saqlang!** (1234567890:ABCDEF...)

**B) Get your chat ID:**
1. @userinfobot ni toping
2. `/start` yuboring
3. **ID ni saqlang!** (123456789)

**C) Test bot:**
```bash
# Replace with your token
curl "https://api.telegram.org/bot<YOUR_TOKEN>/getMe"

# Should return bot info
```

---

## ☑️ 5. BSC WALLET (BEP-20)

**TESTNET (Test uchun):**
```bash
# BSC Testnet RPC
BSC_RPC_URL=https://data-seed-prebsc-1-s1.binance.org:8545/
USDT_CONTRACT_ADDRESS=0x...  # Testnet USDT

# Testnet faucet: https://testnet.binance.org/faucet-smart
```

**MAINNET (Production):**
```bash
BSC_RPC_URL=https://bsc-dataseed.binance.org/
USDT_CONTRACT_ADDRESS=0x55d398326f99059fF775485246999027B3197955
HOT_WALLET_ADDRESS=0xYOUR_ADDRESS
HOT_WALLET_PRIVATE_KEY=YOUR_KEY  # NO 0x prefix!
```

**Private key format:**
```
✅ Correct: abcdef1234567890...  (64 chars, no 0x)
❌ Wrong:   0xabcdef1234567890...
```

---

## ☑️ 6. .env FILE

```bash
cd bandwidth-sharing-platform
cp .env.example .env
nano .env
```

**FILL THESE (MINIMUM):**
```bash
POSTGRES_PASSWORD=your_strong_password
TELEGRAM_BOT_TOKEN=1234567890:ABC...
TELEGRAM_ADMIN_CHAT_ID=123456789
WG_SERVER_ENDPOINT=YOUR_SERVER_IP:51820
WG_SERVER_PUBLIC_KEY=<from step 2>
WG_SERVER_PRIVATE_KEY=<from step 2>
SECRET_KEY=$(openssl rand -hex 32)
ENCRYPTION_KEY=$(python3 -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())")
HOT_WALLET_ADDRESS=0x...
HOT_WALLET_PRIVATE_KEY=...
```

**Generate commands:**
```bash
# SECRET_KEY
openssl rand -hex 32

# ENCRYPTION_KEY
pip3 install cryptography
python3 -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

**Validate .env:**
```bash
# Check all required vars
grep -E "^(TELEGRAM_BOT_TOKEN|WG_SERVER_PUBLIC_KEY|HOT_WALLET_ADDRESS)=" .env

# Should show 3 lines with real values (not placeholders)
```

---

## ☑️ 7. FINAL CHECK

```bash
# 1. WireGuard running?
sudo wg show wg0 | grep "listening port"

# 2. Docker running?
docker ps

# 3. .env file exists?
ls -la .env

# 4. All files present?
ls -la database/schema.sql
ls -la backend/main.py
ls -la bot/main.py
ls -la docker-compose.yml

# 5. Ports available?
sudo netstat -tulpn | grep -E "(51820|5432|6379|8000)"
# Should be empty (ports free)
```

---

## ☑️ 8. READY TO START!

**ALL GREEN? Start now:**
```bash
chmod +x start.sh
./start.sh
```

**OR manually:**
```bash
docker-compose up -d
sleep 10
python3 database/init.py
python3 database/seed_buyers.py
```

**Watch logs:**
```bash
docker-compose logs -f
```

---

## ❌ TROUBLESHOOTING

### WireGuard not starting
```bash
sudo systemctl status wg-quick@wg0
sudo journalctl -u wg-quick@wg0 -n 50
```

### Docker permission denied
```bash
sudo usermod -aG docker $USER
# Logout and login again
```

### Port already in use
```bash
# Find process
sudo netstat -tulpn | grep 51820
# Kill it
sudo kill <PID>
```

### Database init fails
```bash
docker-compose logs postgres
# Check POSTGRES_PASSWORD in .env
```

---

## ✅ SUCCESS INDICATORS

1. `sudo wg show wg0` - shows interface
2. `curl localhost:8000/health` - returns {"status":"healthy"}
3. `docker-compose ps` - all services Up (healthy)
4. Telegram bot responds to `/start`
5. After client connects: `sudo wg show wg0` shows peer

**Ready to GO! 🚀**
