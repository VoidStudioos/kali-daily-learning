# 🐧 برگه تقلب لینوکس و بش (Linux & Bash Cheat Sheet)

مجموعه دستورات پرکاربرد روزانه در ترمینال کالی لینوکس برای مدیریت فایل‌ها، پردازش متن، دسترسی‌ها و مدیریت سیستم.

---

## ۱. ناوبری و مدیریت فایل‌ها

```bash
pwd                     # نمایش مسیر فعلی
ls -la                  # لیست کامل فایل‌ها شامل فایل‌های مخفی و دسترسی‌ها
cd -                    # بازگشت به مسیر قبلی
mkdir -p a/b/c          # ساخت دایرکتوری‌های تودرتو
cp -r src/ dst/         # کپی بازگشتی پوشه
mv old new              # جابجایی یا تغییر نام
rm -i file              # حذف با تاییدیه
tree -L 2               # نمایش ساختار درختی تا عمق ۲
file sample.bin         # تشخیص نوع واقعی فایل (بر اساس Magic Bytes)
stat file.txt           # نمایش جزئیات زمانی و دسترسی فایل
```

---

## ۲. جستجو و پردازش متن (`grep`, `find`, `awk`, `sed`)

```bash
# جستجو در محتوای فایل‌ها
grep -rn "pattern" /path/to/dir       # جستجوی بازگشتی با شماره خط
grep -iE "error|warn" app.log         # جستجوی چند الگو بدون حساسیت به حروف
grep -v "^#" /etc/ssh/sshd_config     # نمایش خطوط غیرکامنت

# جستجوی فایل‌ها
find /var/log -name "*.log"           # جستجو بر اساس نام
find / -type f -size +50M 2>/dev/null # فایل‌های بزرگ‌تر از ۵۰ مگابایت
find /etc -mtime -2 2>/dev/null       # فایل‌های تغییریافته در ۲ روز اخیر

# پردازش ستونی و مرتب‌سازی
cut -d: -f1 /etc/passwd               # استخراج نام کاربران
awk '{print $1, $4}' access.log       # چاپ ستون اول و چهارم
sort file.txt | uniq -c | sort -nr    # شمارش و مرتب‌سازی فراوانی خطوط
sed 's/old/new/g' file.txt            # جایگزینی متن
```

---

## ۳. دسترسی‌ها و کاربران

```bash
id                      # نمایش UID، GID و گروه‌های کاربر فعلی
whoami                  # نام کاربر فعلی
chmod 644 file.txt      # rw-r--r--
chmod 755 script.sh     # rwxr-xr-x
chmod +x script.sh      # افزودن مجوز اجرا
chown user:group file   # تغییر مالک و گروه فایل
sudo -l                 # مشاهده دستورات مجاز sudo برای کاربر فعلی
```

| عدد | دسترسی | توضیح |
|---|---|---|
| `4` | `r` (Read) | خواندن |
| `2` | `w` (Write) | نوشتن |
| `1` | `x` (Execute) | اجرا یا ورود به پوشه |

---

## ۴. پردازش‌ها، سرویس‌ها و لاگ‌ها

```bash
ps aux                  # لیست تمام پردازش‌های در حال اجرا
htop                    # پایش زنده CPU و RAM
ss -tulnp               # نمایش پورت‌های باز و سرویس‌های متصل
systemctl status ssh    # وضعیت یک سرویس
journalctl -u ssh -n 50 # ۵۰ خط آخر لاگ یک سرویس
df -h                   # فضای مصرفی دیسک‌ها
free -h                 # میزان مصرف حافظه رم
```

---

## ۵. مدیریت نشست‌های ترمینال با `tmux`

| میانبر / دستور | عملکرد |
|---|---|
| `tmux new -s lab` | ساخت نشست جدید با نام `lab` |
| `Ctrl+b` سپس `"` | تقسیم افقی پنجره |
| `Ctrl+b` سپس `%` | تقسیم عمودی پنجره |
| `Ctrl+b` سپس کلیدهای جهت | جابجایی بین پنل‌ها |
| `Ctrl+b` سپس `c` | ساخت پنجره (Window) جدید |
| `Ctrl+b` سپس `d` | جدا شدن از نشست (Detach) |
| `tmux attach -t lab` | بازگشت به نشست `lab` |
| `tmux ls` | لیست نشست‌های فعال |

---

## ۶. ساختار پایه اسکریپت Bash

```bash
#!/usr/bin/env bash
set -euo pipefail

TARGET="${1:-localhost}"
echo "[+] Checking connectivity to: $TARGET"
ping -c 2 "$TARGET"
```
