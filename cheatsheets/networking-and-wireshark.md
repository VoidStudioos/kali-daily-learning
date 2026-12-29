# 🌐 برگه تقلب شبکه، DNS و تحلیل ترافیک (Networking & Wireshark)

---

## ۱. بررسی تنظیمات شبکه در کالی لینوکس

```bash
ip a                        # نمایش کارت‌های شبکه و آدرس‌های IP
ip r                        # نمایش جدول مسیریابی (Routing Table)
ip neigh                    # نمایش جدول ARP (دستگاه‌های شبکه محلی)
ss -tulnp                   # پورت‌های TCP/UDP در حال گوش دادن
nmcli device status         # وضعیت اتصال NetworkManager
cat /etc/resolv.conf        # سرورهای DNS تنظیم‌شده
```

---

## ۲. عیب‌یابی ارتباط و DNS

```bash
ping -c 4 192.168.56.101          # تست ارتباط ICMP
traceroute example.com            # ردیابی مسیر بسته‌ها تا مقصد
mtr example.com                   # ترکیب زنده ping و traceroute

# ابزارهای DNS
dig example.com A +short          # رکورد IPv4
dig example.com MX +short         # سرورهای ایمیل
dig example.com TXT +short        # رکوردهای TXT (SPF/DMARC/...)
dig example.com NS +short         # نیم‌سرورها
dig @8.8.8.8 example.com ANY      # پرس‌وجو از یک DNS خاص
dig -x 8.8.8.8                    # Reverse DNS Lookup
whois example.com                 # اطلاعات ثبت دامنه
```

---

## ۳. پورت‌های پرتکرار و استاندارد

| پورت | پروتکل | سرویس |
|---|---|---|
| `21` | TCP | FTP |
| `22` | TCP | SSH |
| `25` | TCP | SMTP |
| `53` | TCP/UDP | DNS |
| `80` | TCP | HTTP |
| `110` / `143` | TCP | POP3 / IMAP |
| `123` | UDP | NTP |
| `161` | UDP | SNMP |
| `389` / `636` | TCP | LDAP / LDAPS |
| `443` | TCP | HTTPS |
| `445` | TCP | SMB |
| `3306` | TCP | MySQL / MariaDB |
| `3389` | TCP | RDP |
| `5432` | TCP | PostgreSQL |
| `6379` | TCP | Redis |

---

## ۴. ضبط و تحلیل ترافیک با `tcpdump`

```bash
# لیست رابط‌های شبکه
sudo tcpdump -D

# ضبط ترافیک روی کارت شبکه مشخص و ذخیره در فایل PCAP
sudo tcpdump -i eth0 -w capture.pcap

# مشاهده ترافیک مربوط به یک هاست یا پورت
sudo tcpdump -i eth0 host 192.168.56.101
sudo tcpdump -i eth0 port 53 -n
sudo tcpdump -i eth0 'tcp and (port 80 or port 443)'

# خواندن فایل PCAP ذخیره‌شده
tcpdump -r capture.pcap -nn -c 20
```

---

## ۵. فیلترهای نمایش پرکاربرد در Wireshark

| فیلتر | کاربرد |
|---|---|
| `ip.addr == 192.168.56.101` | تمام بسته‌های مرتبط با یک IP |
| `ip.src == 192.168.56.10` | بسته‌های ارسالی از یک IP خاص |
| `tcp.port == 443` | ترافیک روی پورت ۴۴۳ |
| `http.request` | فقط درخواست‌های HTTP |
| `http.response.code == 404` | پاسخ‌های HTTP با کد ۴۰۴ |
| `dns` | تمام پرس‌وجوهای DNS |
| `tls.handshake.type == 1` | بسته‌های Client Hello در TLS |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | تشخیص شروع اتصالات TCP (SYN) |
| `!(arp || icmp || dns)` | حذف ترافیک نویز و پایه |

---

## ۶. تحلیل سریع PCAP در ترمینال با `tshark`

```bash
# خلاصه آمار پروتکل‌ها در فایل PCAP
tshark -r capture.pcap -q -z io,phs

# استخراج تمام دامنه‌های پرس‌وجو شده در DNS
tshark -r capture.pcap -Y "dns.qry.name" -T fields -e dns.qry.name | sort -u

# استخراج درخواست‌های HTTP
tshark -r capture.pcap -Y "http.request" -T fields -e ip.src -e http.host -e http.request.uri
```
