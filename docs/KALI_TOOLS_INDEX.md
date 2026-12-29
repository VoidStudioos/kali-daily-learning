# 🧰 فهرست جامع ابزارهای کالی لینوکس در این دوره (Kali Tools Index)

در این صفحه، بیش از **۸۵ ابزار و مفهوم کلیدی کالی لینوکس** به‌صورت دسته‌بندی‌شده به همراه کاربرد آموزشی و لینک مستقیم به روز آموزش آن‌ها در برنامه ۶۰ روزه آمده است.

---

## ۱. پایه‌های لینوکس، ترمینال و مدیریت سیستم (هفته ۱)

| ابزار | کاربرد | روز آموزش |
|---|---|---|
| `apt` / `dpkg` | مدیریت بسته‌ها و متاپکیج‌های کالی | [روز ۰۱](../weeks/week-01-foundations-and-lab/README.md#day-01) |
| `bash` / `zsh` | شل خط فرمان و اسکریپت‌نویسی خودکارسازی | [روز ۰۲](../weeks/week-01-foundations-and-lab/README.md#day-02) و [روز ۰۶](../weeks/week-01-foundations-and-lab/README.md#day-06) |
| `nano` / `vim` | ویرایشگرهای متن خط فرمان | [روز ۰۲](../weeks/week-01-foundations-and-lab/README.md#day-02) |
| `grep` / `awk` / `sed` / `cut` | جستجو، فیلتر و پردازش متن و لاگ‌ها | [روز ۰۳](../weeks/week-01-foundations-and-lab/README.md#day-03) |
| `find` / `sort` / `uniq` | جستجوی فایل‌ها و تحلیل فراوانی خطوط | [روز ۰۳](../weeks/week-01-foundations-and-lab/README.md#day-03) |
| `chmod` / `chown` / `sudo` | مدیریت دسترسی‌ها، مالکیت و اصل حداقل دسترسی | [روز ۰۴](../weeks/week-01-foundations-and-lab/README.md#day-04) |
| `ps` / `htop` / `ss` / `systemctl` | پایش پردازش‌ها، پورت‌های باز و سرویس‌ها | [روز ۰۴](../weeks/week-01-foundations-and-lab/README.md#day-04) |
| `journalctl` | بررسی لاگ‌های systemd | [روز ۰۴](../weeks/week-01-foundations-and-lab/README.md#day-04) |
| `docker` | اجرای کانتینرهای آزمایشگاهی محلی (DVWA / Juice Shop) | [روز ۰۵](../weeks/week-01-foundations-and-lab/README.md#day-05) |
| `tmux` / `python3` | مدیریت چند نشست ترمینال و اسکریپت‌نویسی | [روز ۰۶](../weeks/week-01-foundations-and-lab/README.md#day-06) |

---

## ۲. شبکه، DNS، تحلیل ترافیک و OSINT (هفته ۲)

| ابزار | کاربرد | روز آموزش |
|---|---|---|
| `ip` / `ping` / `traceroute` / `mtr` | عیب‌یابی شبکه، مسیریابی و جدول ARP | [روز ۰۸](../weeks/week-02-networking-and-osint/README.md#day-08) |
| `dig` / `host` / `nslookup` | پرس‌وجو و تحلیل رکوردهای DNS | [روز ۰۹](../weeks/week-02-networking-and-osint/README.md#day-09) |
| `tcpdump` | ضبط و فیلتر ترافیک شبکه در ترمینال | [روز ۰۹](../weeks/week-02-networking-and-osint/README.md#day-09) |
| `wireshark` / `tshark` | تحلیل عمیق بسته‌های شبکه (PCAP) | [روز ۱۰](../weeks/week-02-networking-and-osint/README.md#day-10) |
| `whois` / `crt.sh` | بررسی اطلاعات ثبت دامنه و شفافیت گواهی‌ها | [روز ۱۱](../weeks/week-02-networking-and-osint/README.md#day-11) |
| `theHarvester` / `subfinder` / `amass` | مدیریت سطح حمله خارجی و کشف دارایی مجاز | [روز ۱۱](../weeks/week-02-networking-and-osint/README.md#day-11) |
| `dnsrecon` | بررسی رکوردهای DNS و امنیت دامنه | [روز ۱۲](../weeks/week-02-networking-and-osint/README.md#day-12) |
| `exiftool` | بررسی و پاک‌سازی متادیتای تصاویر و اسناد | [روز ۱۳](../weeks/week-02-networking-and-osint/README.md#day-13) |
| `Shodan` / `Censys` | موتورهای جستجوی دارایی‌ها و سرویس‌های عمومی | [روز ۱۳](../weeks/week-02-networking-and-osint/README.md#day-13) |

---

## ۳. کشف شبکه، اسکن مجاز و شمارش سرویس‌ها (هفته ۳)

| ابزار | کاربرد | روز آموزش |
|---|---|---|
| `arp-scan` / `netdiscover` | کشف میزبان‌های فعال در شبکه محلی آزمایشگاهی | [روز ۱۵](../weeks/week-03-scanning-and-enumeration/README.md#day-15) |
| `nmap` | کشف میزبان، پورت، نسخه سرویس، سیستم‌عامل و NSE | [روز ۱۶](../weeks/week-03-scanning-and-enumeration/README.md#day-16) و [روز ۱۷](../weeks/week-03-scanning-and-enumeration/README.md#day-17) |
| `masscan` / `rustscan` | آشنایی با اسکنرهای سریع پورت برای شبکه‌های بزرگ | [روز ۱۷](../weeks/week-03-scanning-and-enumeration/README.md#day-17) |
| `smbclient` / `enum4linux-ng` | بررسی پیکربندی و اشتراک‌های پروتکل SMB | [روز ۱۸](../weeks/week-03-scanning-and-enumeration/README.md#day-18) |
| `snmpwalk` / `ldapsearch` | آشنایی با سرویس‌های SNMP و LDAP و ایمن‌سازی آن‌ها | [روز ۱۹](../weeks/week-03-scanning-and-enumeration/README.md#day-19) |
| `netcat` (`nc`) / `socat` | تست پورت، بررسی بنر سرویس و عیب‌یابی شبکه | [روز ۲۰](../weeks/week-03-scanning-and-enumeration/README.md#day-20) |

---

## ۴. مدیریت آسیب‌پذیری و پایه‌های امنیت وب (هفته ۴)

| ابزار | کاربرد | روز آموزش |
|---|---|---|
| `searchsploit` / `NVD` | جستجوی مراجع CVE، CVSS و نسخه‌های اصلاح‌شده | [روز ۲۲](../weeks/week-04-vulnerability-and-web-basics/README.md#day-22) |
| `nikto` / `nuclei` / `OpenVAS` | اسکنرهای ممیزی پیکربندی و آسیب‌پذیری | [روز ۲۳](../weeks/week-04-vulnerability-and-web-basics/README.md#day-23) |
| `curl` | ارسال درخواست‌های دقیق HTTP و تحلیل هدرها و کوکی‌ها | [روز ۲۴](../weeks/week-04-vulnerability-and-web-basics/README.md#day-24) |
| `whatweb` | شناسایی فناوری‌ها و پشته نرم‌افزاری وب | [روز ۲۵](../weeks/week-04-vulnerability-and-web-basics/README.md#day-25) |
| `gobuster` / `ffuf` / `feroxbuster` | بررسی ساختار مسیرهای وب در محیط آزمایشگاهی | [روز ۲۶](../weeks/week-04-vulnerability-and-web-basics/README.md#day-26) |
| `wpscan` | ممیزی امنیت سایت‌های وردپرس آزمایشی | [روز ۲۷](../weeks/week-04-vulnerability-and-web-basics/README.md#day-27) |

---

## ۵. Burp Suite و مفاهیم OWASP Top 10 (هفته ۵)

| ابزار | کاربرد | روز آموزش |
|---|---|---|
| `burpsuite` | پروکسی رهگیری، Scope، Repeater، Decoder، Comparer | [روز ۲۹](../weeks/week-05-burp-and-owasp/README.md#day-29) و [روز ۳۰](../weeks/week-05-burp-and-owasp/README.md#day-30) |
| `zaproxy` (OWASP ZAP) | پروکسی و ابزار متن‌باز تست امنیت اپلیکیشن وب | [روز ۳۰](../weeks/week-05-burp-and-owasp/README.md#day-30) |
| `sqlmap` (شناختی) | آشنایی مفهومی با ممیزی تزریق SQL و دفاع Prepared Statements | [روز ۳۱](../weeks/week-05-burp-and-owasp/README.md#day-31) |
| `jwt.io` / `Burp Decoder` | بررسی ساختار و امنیت توکن‌های JWT | [روز ۳۳](../weeks/week-05-burp-and-owasp/README.md#day-33) |

---

## ۶. رمزنگاری کاربردی، TLS و امنیت احراز هویت (هفته ۶)

| ابزار | کاربرد | روز آموزش |
|---|---|---|
| `base64` / `sha256sum` | کدگذاری و بررسی یکپارچگی فایل‌ها | [روز ۳۶](../weeks/week-06-cryptography-and-passwords/README.md#day-36) |
| `openssl` | تولید کلید/گواهی آزمایشی و بررسی امنیت TLS | [روز ۳۷](../weeks/week-06-cryptography-and-passwords/README.md#day-37) |
| `mkpasswd` | درک ساختار هش‌های لینوکس و نقش Salt | [روز ۳۸](../weeks/week-06-cryptography-and-passwords/README.md#day-38) |
| `hashid` / `john` / `hashcat` / `seclists` | آشنایی مفهومی با ممیزی قدرت رمز عبور و آنتروپی | [روز ۳۹](../weeks/week-06-cryptography-and-passwords/README.md#day-39) |
| `hydra` (شناختی) / `fail2ban` | شناخت ریسک حملات آنلاین ورود و پیاده‌سازی دفاع | [روز ۴۰](../weeks/week-06-cryptography-and-passwords/README.md#day-40) |
| `ssh-keygen` / `gitleaks` | مدیریت کلیدهای `ed25519` و جلوگیری از افشای Secrets | [روز ۴۱](../weeks/week-06-cryptography-and-passwords/README.md#day-41) |

---

## ۷. فریم‌ورک‌های ارزیابی، سطح دسترسی و تونل‌زنی (هفته ۷)

| ابزار | کاربرد | روز آموزش |
|---|---|---|
| `msfconsole` / `msfdb` | آشنایی با معماری Metasploit، پایگاه‌داده و Workspace | [روز ۴۳](../weeks/week-07-assessment-and-architecture/README.md#day-43) |
| `MITRE ATT&CK` / `PTES` | چارچوب‌های استاندارد ارزیابی امنیت و دفاع | [روز ۴۴](../weeks/week-07-assessment-and-architecture/README.md#day-44) |
| `ss` / `lsof` / `pstree` | پایش اتصالات شبکه و درخت پردازش‌ها | [روز ۴۵](../weeks/week-07-assessment-and-architecture/README.md#day-45) |
| `getcap` / `find -perm` / `GTFOBins` | ممیزی SUID، Capabilities، Cron و قوانین `sudo` | [روز ۴۶](../weeks/week-07-assessment-and-architecture/README.md#day-46) |
| `impacket` (شناختی) | آشنایی با اکوسیستم پروتکل‌های ویندوز و Active Directory | [روز ۴۷](../weeks/week-07-assessment-and-architecture/README.md#day-47) |
| `ssh -L/-R/-D` / `proxychains4` | تونل‌زنی امن SSH و پروکسی SOCKS | [روز ۴۸](../weeks/week-07-assessment-and-architecture/README.md#day-48) |

---

## ۸. وایرلس، فارنزیک، مهندسی معکوس، Blue Team و گزارش‌نویسی (هفته ۸)

| ابزار | کاربرد | روز آموزش |
|---|---|---|
| `iw` / `nmcli` / `kismet` / `aircrack-ng` | آشنایی با استاندارد 802.11، پایش وایرلس و تشخیص Rogue AP | [روز ۵۰](../weeks/week-08-wireless-forensics-defense-capstone/README.md#day-50) و [روز ۵۱](../weeks/week-08-wireless-forensics-defense-capstone/README.md#day-51) |
| `file` / `xxd` / `strings` / `binwalk` | فارنزیک فایل، تشخیص Magic Bytes و تحلیل فریم‌ور | [روز ۵۳](../weeks/week-08-wireless-forensics-defense-capstone/README.md#day-53) |
| `sleuthkit` / `autopsy` / `volatility3` | فارنزیک دیسک و حافظه RAM و پاسخ به رخداد | [روز ۵۴](../weeks/week-08-wireless-forensics-defense-capstone/README.md#day-54) |
| `readelf` / `objdump` / `strace` / `gdb` / `ghidra` | مقدمات تحلیل باینری و مهندسی معکوس ELF | [روز ۵۵](../weeks/week-08-wireless-forensics-defense-capstone/README.md#day-55) |
| `ufw` / `fail2ban` / `auditd` / `lynis` | فایروال، لاگ‌گیری امنیتی و ممیزی سخت‌سازی لینوکس | [روز ۵۶](../weeks/week-08-wireless-forensics-defense-capstone/README.md#day-56) |
| `obsidian` / `cherrytree` | مستندسازی ساختارمند و نگارش گزارش امنیتی | [روز ۵۷](../weeks/week-08-wireless-forensics-defense-capstone/README.md#day-57) |
