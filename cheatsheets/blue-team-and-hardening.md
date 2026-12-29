# 🛡️ برگه تقلب دفاع، سخت‌سازی و فارنزیک (Blue Team & Forensics)

یادگیری ابزارهای کالی زمانی کامل می‌شود که بدانید چگونه سیستم‌ها را ایمن کنید، نفوذ را تشخیص دهید و شواهد را بررسی نمایید.

---

## ۱. فایروال ساده با `ufw`

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp              # یا پورت SSH سفارشی
sudo ufw enable
sudo ufw status verbose
```

---

## ۲. سخت‌سازی پایه SSH (`/etc/ssh/sshd_config`)

تنظیمات پیشنهادی برای سرورهای لینوکسی:

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
X11Forwarding no
```

بررسی صحت فایل تنظیمات قبل از ری‌استارت سرویس:
```bash
sudo sshd -t && sudo systemctl reload ssh
```

---

## ۳. جلوگیری از تلاش‌های مکرر ورود با `fail2ban`

```bash
sudo apt install -y fail2ban
sudo systemctl enable --now fail2ban
sudo fail2ban-client status
sudo fail2ban-client status sshd
```

---

## ۴. بررسی لاگ‌های حیاتی لینوکس

| مسیر لاگ | محتوا |
|---|---|
| `/var/log/auth.log` | رویدادهای ورود، SSH، sudo و خطاهای احراز هویت |
| `/var/log/syslog` | رویدادهای عمومی سیستم |
| `/var/log/apache2/access.log` | درخواست‌های ورودی وب‌سرور Apache |
| `/var/log/nginx/access.log` | درخواست‌های ورودی وب‌سرور Nginx |
| `/var/log/audit/audit.log` | لاگ‌های دقیق سیستم `auditd` |

```bash
# بررسی تلاش‌های ناموفق ورود SSH
sudo grep "Failed password" /var/log/auth.log | tail -n 20

# بررسی آخرین ورودهای موفق کاربران
last -n 15

# بررسی سرویس‌های زمان‌بندی‌شده (Cron)
crontab -l
ls -la /etc/cron* /var/spool/cron/crontabs/
```

---

## ۵. ممیزی امنیتی سیستم با `lynis`

```bash
sudo apt install -y lynis
sudo lynis audit system
```
خروجی Lynis امتیاز سخت‌سازی (Hardening Index) و فهرست پیشنهادهای عملی برای بهبود امنیت سیستم را ارائه می‌دهد.

---

## ۶. ابزارهای پایه فارنزیک و تحلیل فایل در کالی

```bash
# بررسی نوع و هش یکپارچگی فایل (Chain of Custody)
file evidence.bin
sha256sum evidence.bin

# استخراج متادیتا از اسناد و تصاویر
exiftool document.pdf

# استخراج رشته‌های متنی قابل خواندن از فایل باینری
strings -n 6 sample.bin | head -n 50

# بررسی فایل‌های نهفته در ایمیج یا فریم‌ور
binwalk firmware.bin
```
