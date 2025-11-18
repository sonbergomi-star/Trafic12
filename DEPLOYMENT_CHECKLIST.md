# Production Deployment Checklist

## Pre-deployment

- [ ] Server tayyorlandi (Ubuntu 20.04+)
- [ ] Domain sotib olindi va DNS sozlandi
- [ ] SSL sertifikat olindi (Let's Encrypt)
- [ ] WireGuard o'rnatildi va sozlandi
- [ ] PostgreSQL o'rnatildi
- [ ] Redis o'rnatildi
- [ ] Docker va Docker Compose o'rnatildi

## Configuration

- [ ] `.env` fayli to'ldirildi
- [ ] `WG_SERVER_PUBLIC_KEY` to'g'ri sozlandi
- [ ] `WG_SERVER_ENDPOINT` to'g'ri (public IP:51820)
- [ ] `TELEGRAM_BOT_TOKEN` @BotFather dan olindi
- [ ] `HOT_WALLET_PRIVATE_KEY` xavfsiz saqlandi
- [ ] `SECRET_KEY` random generatsiya qilindi (32+ chars)
- [ ] `ENCRYPTION_KEY` Fernet key generatsiya qilindi
- [ ] `DATABASE_URL` strong password bilan
- [ ] `TELEGRAM_ADMIN_CHAT_ID` to'g'ri ID

## Security

- [ ] Firewall sozlandi (ufw yoki iptables)
- [ ] SSH faqat key authentication
- [ ] PostgreSQL faqat localhost dan (yoki VPC)
- [ ] Redis password sozlandi
- [ ] Fail2ban o'rnatildi
- [ ] Rate limiting sozlandi
- [ ] `.env` faylini `.gitignore` ga qo'shildi
- [ ] Private keylar encrypted storage da

## Database

- [ ] PostgreSQL ishlayapti
- [ ] Database yaratildi
- [ ] `python database/init.py` ishga tushirildi
- [ ] Migrations muvaffaqiyatli bajarildi
- [ ] Settings to'g'ri seed qilindi
- [ ] Backup strategiya sozlandi

## Services

- [ ] Backend API ishlayapti (http://localhost:8000/health)
- [ ] Telegram bot ishga tushirildi
- [ ] Traffic collector ishlayapti
- [ ] Security filter ishlayapti
- [ ] Payout worker ishlayapti
- [ ] Barcha servislar systemd/supervisor orqali

## WireGuard

- [ ] wg0 interface ishlayapti
- [ ] IP forwarding yoqilgan (sysctl)
- [ ] Firewall rules to'g'ri (MASQUERADE)
- [ ] Test tunnel yaratildi
- [ ] Handshake ishlayapti

## Monitoring

- [ ] Logs yig'ilayapti
- [ ] Log rotation sozlandi
- [ ] Prometheus metrikalari (optional)
- [ ] Healthcheck endpointlari ishlayapti
- [ ] Alert system sozlandi (optional)

## Testing

- [ ] Bot /start buyrug'i ishlaydi
- [ ] Tunnel yaratish ishlaydi
- [ ] Config file download ishlaydi
- [ ] WireGuard ulanish ishlaydi
- [ ] Traffic monitoring ishlaydi
- [ ] Balance update ishlaydi
- [ ] Payout test qilindi (testnet)
- [ ] Security filter test qilindi

## Backups

- [ ] PostgreSQL auto backup (cron)
- [ ] `.env` fayl backupi (encrypted)
- [ ] WireGuard server config backupi
- [ ] Database dump strategiya
- [ ] Recovery test o'tkazildi

## Documentation

- [ ] API documentation
- [ ] Admin qo'llanma
- [ ] User qo'llanma (bot ishlatish)
- [ ] Troubleshooting guide
- [ ] Runbook (incident response)

## Go-live

- [ ] Barcha servislar ishga tushirildi
- [ ] Health checklar green
- [ ] Test foydalanuvchi tugadi
- [ ] Monitoring dashboards to'plandi
- [ ] Team ni xabardor qilindi
- [ ] Incident response plan tayyor

## Post-deployment

- [ ] 24 soat monitoring
- [ ] Performance metrikalari yig'ish
- [ ] User feedbackni monitoring
- [ ] Logs doimiy monitoring
- [ ] Backup tekshirish

## Notes

Production deployment sanalari:
- Setup: ___________
- Testing: ___________
- Go-live: ___________

Responsible team members:
- DevOps: ___________
- Backend: ___________
- Support: ___________

Emergency contacts:
- On-call: ___________
- Telegram: ___________
