# 🖥️ WINDOWS LOCAL SETUP - Qisman Test

## ⚠️ MUHIM OGOHLANTIRISH

**Windows da FULL deployment MUMKIN EMAS** chunki:
- ❌ WireGuard `/dev/net/tun` device yo'q
- ❌ Docker privileged mode WSL2 da limited
- ❌ `wg` commands Windows da boshqacha ishlaydi

**Windows da faqat QISMAN test qilish mumkin:**
- ✅ Backend API (WireGuard siz)
- ✅ Database schema
- ✅ Bot logic (tunnel yaratish ishlamaydi)
- ✅ Code syntax check

---

## 🎯 3 VARIANT

### VARIANT 1: FULL PRODUCTION (Linux Server) ⭐ TAVSIYA

**Kerak:**
- Linux server (Ubuntu 20.04+)
- SSH access
- 2GB+ RAM, 10GB disk

**Qadamlar:**
1. Loyihani serverga ko'chiring:
   ```powershell
   scp -r C:\Users\Administrator\bandwidth-sharing-platform user@server:/home/user/
   ```

2. Server da:
   ```bash
   cd bandwidth-sharing-platform
   cat START_HERE.md  # Follow guide
   ```

3. **1 soatda tayyor!** 🚀

---

### VARIANT 2: WSL2 (Windows Subsystem for Linux)

**Install WSL2:**
```powershell
# PowerShell (Admin)
wsl --install -d Ubuntu-22.04
```

**Setup:**
```bash
# WSL2 ichida
cd /mnt/c/Users/Administrator/bandwidth-sharing-platform

# Install requirements
sudo apt update
sudo apt install docker.io docker-compose wireguard python3 python3-pip

# Follow QUICK_START.md
```

**Muammo:** WireGuard WSL2 da ham to'liq ishlamasligi mumkin.

---

### VARIANT 3: Windows Local (Qisman Test)

**Nima ishlaydi:**
- ✅ Database (PostgreSQL Docker)
- ✅ Backend API (WireGuard calls fail bo'ladi)
- ✅ Bot logic
- ✅ Code testing

**Nima ISHLAMAYDI:**
- ❌ WireGuard tunnel creation
- ❌ Traffic monitoring
- ❌ End-to-end test

**Setup:**

#### 1. Install Docker Desktop for Windows
- Download: https://www.docker.com/products/docker-desktop/
- Install va restart
- WSL2 backend enable qiling

#### 2. Install Python 3.11+
```powershell
# Microsoft Store dan yoki
winget install Python.Python.3.11
```

#### 3. Start Minimal Services
```powershell
cd C:\Users\Administrator\bandwidth-sharing-platform

# Faqat database va backend
docker-compose up -d postgres redis backend

# Wait 10 seconds
timeout /t 10

# Initialize database
python database\init.py

# Check
curl http://localhost:8000/health
```

#### 4. What Works
- ✅ Backend API: http://localhost:8000/docs
- ✅ Database: `docker exec -it bandwidth_postgres psql -U bandwidth_user -d bandwidth_platform`
- ✅ Settings: `SELECT * FROM settings;`

#### 5. What Doesn't Work
- ❌ `/api/tunnels/create` - WireGuard yo'q
- ❌ Traffic collector - `wg show` fail
- ❌ Full E2E test

---

## 💡 TAVSIYA

### Agar test qilmoqchi bo'lsangiz:
**→ WSL2** ishlatish (VARIANT 2)

### Agar production deploy qilmoqchi bo'lsangiz:
**→ Linux Server** kerak (VARIANT 1) ⭐

---

## 🚀 PRODUCTION DEPLOYMENT (Linux)

### A) VPS/Cloud Server olish

**Tavsiya providerlar:**
- DigitalOcean - $6/mo droplet
- Vultr - $5/mo
- Linode - $5/mo
- AWS EC2 - t2.micro (free tier)
- Hetzner - €4/mo

**Minimal specs:**
- 2 CPU cores
- 2GB RAM
- 20GB SSD
- Ubuntu 22.04 LTS

### B) Deploy qilish (1 soat)

```bash
# 1. Server ga SSH
ssh root@your_server_ip

# 2. Loyihani upload
# (Local Windows PowerShell)
scp -r C:\Users\Administrator\bandwidth-sharing-platform root@your_server_ip:/root/

# 3. Server da deploy
cd /root/bandwidth-sharing-platform
cat START_HERE.md
# Follow instructions
```

### C) Success!
- ✅ Backend: http://your_server_ip:8000
- ✅ WireGuard: Working
- ✅ Bot: Working
- ✅ Full E2E: Working

---

## 📊 COMPARISON

| Feature | Windows Local | WSL2 | Linux Server |
|---------|---------------|------|--------------|
| Backend API | ✅ | ✅ | ✅ |
| Database | ✅ | ✅ | ✅ |
| Bot | ⚠️ Partial | ✅ | ✅ |
| WireGuard | ❌ | ⚠️ Limited | ✅ |
| Traffic Monitor | ❌ | ⚠️ Limited | ✅ |
| Full E2E | ❌ | ⚠️ Maybe | ✅ |
| Production | ❌ NO | ❌ NO | ✅ YES |

---

## 🎯 XULOSA

**Windows Local:**
- Faqat development/testing
- WireGuard ishlamaydi
- Production uchun EMAS

**Linux Server:**
- Production ready
- Barcha funksiyalar ishlaydi
- 1 soatda deploy

**Sizga kerak:** 🐧 **LINUX SERVER**

---

## 💰 Server narxlari (oyiga)

- DigitalOcean: $6
- Vultr: $5
- Linode: $5
- Hetzner: €4

**Setup qilaman?** Server olganingizdan keyin [START_HERE.md](START_HERE.md) ga qarang!

---

**Agar hozir server bo'lmasa:**
1. VPS oling (yuqoridagi providerlardan)
2. SSH access oling
3. Loyihani SCP orqali upload qiling
4. 1 soatda deploy!

**Savol?** 🤔
