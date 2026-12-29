# 🐉 نقشه راه جامع ۶۰ روزه یادگیری روزانه کالی لینوکس و ابزارهای امنیتی

[![Curriculum](https://img.shields.io/badge/Curriculum-60%20Days%20%2F%208%20Weeks-blue?style=for-the-badge)](./PROGRESS.md)
[![Tools](https://img.shields.io/badge/Tools%20Index-85%2B%20Kali%20Tools-green?style=for-the-badge)](./docs/KALI_TOOLS_INDEX.md)
[![Focus](https://img.shields.io/badge/Focus-Ethical%20Hacking%20%26%20Defense-orange?style=for-the-badge)](./docs/ETHICS_AND_LEGAL.md)
[![License](https://img.shields.io/badge/License-MIT-lightgrey?style=for-the-badge)](./LICENSE)

یک مسیر **روزانه، ساختارمند، عملی و کامل (۶۰ روز در قالب ۸ هفته)** برای یادگیری **کالی لینوکس (Kali Linux)**، شبکه، تحلیل ترافیک، ممیزی امنیت وب، رمزنگاری، فارنزیک دیجیتال و دفاع سایبری (Blue Team).

> ⚠️ **سلب مسئولیت قانونی و اخلاقی:** تمام آموزش‌ها، ابزارها و تمرین‌های این مخزن **صرفاً برای یادگیری، محیط آزمایشگاهی ایزوله و تست نفوذ مجاز** هستند. لطفاً پیش از شروع، فایل [اصول اخلاقی و قانونی](./docs/ETHICS_AND_LEGAL.md) را مطالعه کنید.

---

## 🧭 نحوه استفاده روزانه از این مخزن

1. **ابتدا آزمایشگاه امن خود را بسازید:** طبق [راهنمای راه‌اندازی آزمایشگاه (Home Lab)](./docs/LAB_SETUP.md) ماشین مجازی کالی و محیط ایزوله را آماده کنید.
2. **هر روز ۴۵ تا ۹۰ دقیقه وقت بگذارید:**
   - وارد درس همان روز شوید.
   - مفاهیم کلیدی و دستورات را بخوانید و در آزمایشگاه محلی تمرین کنید.
   - نکته دفاعی (Blue Team) هر روز را جدی بگیرید تا هم دید تهاجمی و هم دید دفاعی بسازید.
3. **پیشرفت خود را ثبت کنید:** پس از پایان هر روز، تیک آن روز را در [ردیاب پیشرفت ۶۰ روزه (`PROGRESS.md`)](./PROGRESS.md) بزنید و یادداشت‌های خود را با کمک [قالب یادداشت روزانه](./notes/daily-log-template.md) در پوشه `notes/` ذخیره و کامیت کنید.

---

## 🗺️ نقشه راه ۸ هفته‌ای (۶۰ روز کامل)

| هفته | روزها | سرفصل اصلی | ابزارها و مهارت‌های محوری | لینک درس |
|---|---|---|---|---|
| **هفته ۱** | روز ۱ تا ۷ | مبانی کالی لینوکس، ترمینال و آزمایشگاه | `bash`, `zsh`, `grep`, `awk`, `sed`, `find`, `chmod`, `tmux`, Docker Lab | [مشاهده هفته ۱](./weeks/week-01-foundations-and-lab/README.md) |
| **هفته ۲** | روز ۸ تا ۱۴ | مبانی شبکه، DNS، تحلیل ترافیک و OSINT | `ip`, `ss`, `dig`, `tcpdump`, `Wireshark`, `tshark`, `whois`, `exiftool` | [مشاهده هفته ۲](./weeks/week-02-networking-and-osint/README.md) |
| **هفته ۳** | روز ۱۵ تا ۲۱ | کشف شبکه، اسکن مجاز و شمارش سرویس‌ها | `arp-scan`, `nmap` (+ NSE), `smbclient`, `snmpwalk`, `ldapsearch`, `netcat` | [مشاهده هفته ۳](./weeks/week-03-scanning-and-enumeration/README.md) |
| **هفته ۴** | روز ۲۲ تا ۲۸ | مدیریت آسیب‌پذیری و پایه‌های امنیت وب | CVE/CVSS/CWE, `searchsploit`, `nikto`, `nuclei`, `curl`, `whatweb`, `gobuster`, `wpscan` | [مشاهده هفته ۴](./weeks/week-04-vulnerability-and-web-basics/README.md) |
| **هفته ۵** | روز ۲۹ تا ۳۵ | Burp Suite و مفاهیم OWASP Top 10 | `Burp Suite`, `OWASP ZAP`, SQLi, XSS, CSRF, IDOR, JWT, SSRF, Path Traversal | [مشاهده هفته ۵](./weeks/week-05-burp-and-owasp/README.md) |
| **هفته ۶** | روز ۳۶ تا ۴۲ | رمزنگاری کاربردی، TLS و امنیت احراز هویت | `openssl`, SHA-256/Argon2, `/etc/shadow`, `hashid`, `john`/`hashcat` (آشنایی), SSH Keys | [مشاهده هفته ۶](./weeks/week-06-cryptography-and-passwords/README.md) |
| **هفته ۷** | روز ۴۳ تا ۴۹ | فریم‌ورک‌های ارزیابی، سطح دسترسی و تونل‌زنی | `Metasploit` (`msfdb`), MITRE ATT&CK, PTES, SUID/Sudo Audit, Active Directory, `ssh -L/-D` | [مشاهده هفته ۷](./weeks/week-07-assessment-and-architecture/README.md) |
| **هفته ۸** | روز ۵۰ تا ۶۰ | وایرلس، فارنزیک، مهندسی معکوس، دفاع و پروژه نهایی | WPA3, `Kismet`, `binwalk`, `Autopsy`, `Volatility 3`, `Ghidra`, `Lynis`, `UFW`, Reporting | [مشاهده هفته ۸](./weeks/week-08-wireless-forensics-defense-capstone/README.md) |

---

## 📚 منابع و برگه‌های تقلب (Guides & Cheat Sheets)

### راهنماهای پایه
- 🛡️ [اصول اخلاقی، قانونی و ایمنی (`docs/ETHICS_AND_LEGAL.md`)](./docs/ETHICS_AND_LEGAL.md)
- 🧪 [راهنمای کامل راه‌اندازی آزمایشگاه امن (`docs/LAB_SETUP.md`)](./docs/LAB_SETUP.md)
- 🧰 [فهرست جامع ۸۵+ ابزار کالی لینوکس (`docs/KALI_TOOLS_INDEX.md`)](./docs/KALI_TOOLS_INDEX.md)
- ✅ [چک‌لیست و ردیاب پیشرفت ۶۰ روزه (`PROGRESS.md`)](./PROGRESS.md)
- 📝 [قالب ثبت یادداشت روزانه (`notes/daily-log-template.md`)](./notes/daily-log-template.md)

### برگه‌های تقلب سریع (Cheat Sheets)
- 🐧 [لینوکس و بش (`cheatsheets/linux-and-bash.md`)](./cheatsheets/linux-and-bash.md)
- 🌐 [شبکه، DNS و Wireshark (`cheatsheets/networking-and-wireshark.md`)](./cheatsheets/networking-and-wireshark.md)
- 🔎 [کشف شبکه و Nmap (`cheatsheets/nmap-and-discovery.md`)](./cheatsheets/nmap-and-discovery.md)
- 🕸️ [امنیت وب و OWASP Top 10 (`cheatsheets/web-security-and-owasp.md`)](./cheatsheets/web-security-and-owasp.md)
- 🛡️ [دفاع، سخت‌سازی و فارنزیک (`cheatsheets/blue-team-and-hardening.md`)](./cheatsheets/blue-team-and-hardening.md)

---

## 📂 ساختار مخزن

```text
.
├── README.md                                        # صفحه اصلی و نقشه راه
├── PROGRESS.md                                      # چک‌لیست تعاملی ۶۰ روزه
├── docs/
│   ├── ETHICS_AND_LEGAL.md                          # اصول قانونی و اخلاقی
│   ├── LAB_SETUP.md                                 # راهنمای ساخت آزمایشگاه مجازی
│   └── KALI_TOOLS_INDEX.md                          # فهرست جامع ابزارهای کالی
├── cheatsheets/
│   ├── linux-and-bash.md
│   ├── networking-and-wireshark.md
│   ├── nmap-and-discovery.md
│   ├── web-security-and-owasp.md
│   └── blue-team-and-hardening.md
├── weeks/
│   ├── week-01-foundations-and-lab/README.md        # روز ۱ تا ۷
│   ├── week-02-networking-and-osint/README.md       # روز ۸ تا ۱۴
│   ├── week-03-scanning-and-enumeration/README.md   # روز ۱۵ تا ۲۱
│   ├── week-04-vulnerability-and-web-basics/README.md # روز ۲۲ تا ۲۸
│   ├── week-05-burp-and-owasp/README.md             # روز ۲۹ تا ۳۵
│   ├── week-06-cryptography-and-passwords/README.md # روز ۳۶ تا ۴۲
│   ├── week-07-assessment-and-architecture/README.md # روز ۴۳ تا ۴۹
│   └── week-08-wireless-forensics-defense-capstone/README.md # روز ۵۰ تا ۶۰
└── notes/
    └── daily-log-template.md                        # قالب یادداشت و گزارش تمرین‌ها
```

---

## 🌟 پلتفرم‌های قانونی پیشنهادی برای تمرین موازی

- [OverTheWire (Bandit)](https://overthewire.org/wargames/bandit/) — بهترین شروع عملی برای تسلط بر لینوکس
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — بهترین آموزش رایگان امنیت وب و Burp Suite
- [TryHackMe](https://tryhackme.com) — مسیرهای تعاملی و گام‌به‌گام امنیت سایبری
- [PicoCTF](https://picoctf.org) — چالش‌های آموزشی فارنزیک، رمزنگاری، وب و مهندسی معکوس
- [Hack The Box Academy](https://academy.hackthebox.com) — آزمایشگاه‌های تخصصی سطح متوسط تا پیشرفته
