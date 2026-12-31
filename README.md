<div dir="rtl">

# نقشه راه ۶۰ روزه یادگیری روزانه کالی لینوکس و ابزارهای امنیتی

یک مسیر روزانه، ساختارمند و عملی در قالب ۶۰ روز (۸ هفته) برای یادگیری **کالی لینوکس (Kali Linux)**، شبکه، تحلیل ترافیک، ممیزی امنیت وب، رمزنگاری، فارنزیک دیجیتال و دفاع سایبری (Blue Team). این مخزن مشکل پراکندگی منابع آموزشی را با ارائه یک برنامه گام‌به‌گام، ردیاب پیشرفت و برگه‌های تقلب متمرکز حل می‌کند.

> **سلب مسئولیت قانونی و اخلاقی:** تمام آموزش‌ها، ابزارها و تمرین‌های این مخزن صرفاً برای یادگیری، محیط آزمایشگاهی ایزوله و تست نفوذ مجاز هستند. پیش از شروع، [اصول اخلاقی و قانونی](./docs/ETHICS_AND_LEGAL.md) را مطالعه کنید.

## محتوای پیاده‌سازی‌شده

- **نقشه راه ۸ هفته‌ای (۶۰ روز کامل)** در پوشه `weeks/` شامل درس‌نامه و تمرین‌های عملی
- **چک‌لیست و ردیاب پیشرفت ۶۰ روزه** در [`PROGRESS.md`](./PROGRESS.md)
- **راهنماهای پایه** در پوشه `docs/`:
  - [اصول اخلاقی، قانونی و ایمنی](./docs/ETHICS_AND_LEGAL.md)
  - [راهنمای راه‌اندازی آزمایشگاه امن (Home Lab)](./docs/LAB_SETUP.md)
  - [فهرست جامع ۸۵+ ابزار کالی لینوکس](./docs/KALI_TOOLS_INDEX.md)
- **۵ برگه تقلب (Cheat Sheets)** در پوشه `cheatsheets/`:
  - [لینوکس و بش](./cheatsheets/linux-and-bash.md)
  - [شبکه، DNS و Wireshark](./cheatsheets/networking-and-wireshark.md)
  - [کشف شبکه و Nmap](./cheatsheets/nmap-and-discovery.md)
  - [امنیت وب و OWASP Top 10](./cheatsheets/web-security-and-owasp.md)
  - [دفاع، سخت‌سازی و فارنزیک](./cheatsheets/blue-team-and-hardening.md)
- **قالب یادداشت روزانه** در [`notes/daily-log-template.md`](./notes/daily-log-template.md)

## دریافت و راه‌اندازی

### بدون نیاز به Git (کاربران عادی)
بسته فشرده آخرین نسخه را از بخش [GitHub Releases](https://github.com/VoidStudioos/kali-daily-learning/releases) دانلود و استخراج کنید.

### با Git

```bash
git clone https://github.com/VoidStudioos/kali-daily-learning.git
cd kali-daily-learning
```

## نحوه استفاده روزانه

1. ابتدا طبق [راهنمای راه‌اندازی آزمایشگاه](./docs/LAB_SETUP.md) محیط آزمایشگاهی ایزوله خود را آماده کنید.
2. روزانه ۴۵ تا ۹۰ دقیقه وارد درس همان هفته شوید و تمرین‌ها را در آزمایشگاه اجرا کنید.
3. پیشرفت خود را در [`PROGRESS.md`](./PROGRESS.md) ثبت کنید و یادداشت‌ها را با قالب [`notes/daily-log-template.md`](./notes/daily-log-template.md) ذخیره نمایید.

## نقشه راه ۸ هفته‌ای

| هفته | روزها | سرفصل اصلی | لینک درس |
|---|---|---|---|
| هفته ۱ | ۱ تا ۷ | مبانی کالی لینوکس، ترمینال و آزمایشگاه | [هفته ۱](./weeks/week-01-foundations-and-lab/README.md) |
| هفته ۲ | ۸ تا ۱۴ | مبانی شبکه، DNS، تحلیل ترافیک و OSINT | [هفته ۲](./weeks/week-02-networking-and-osint/README.md) |
| هفته ۳ | ۱۵ تا ۲۱ | کشف شبکه، اسکن مجاز و شمارش سرویس‌ها | [هفته ۳](./weeks/week-03-scanning-and-enumeration/README.md) |
| هفته ۴ | ۲۲ تا ۲۸ | مدیریت آسیب‌پذیری و پایه‌های امنیت وب | [هفته ۴](./weeks/week-04-vulnerability-and-web-basics/README.md) |
| هفته ۵ | ۲۹ تا ۳۵ | Burp Suite و مفاهیم OWASP Top 10 | [هفته ۵](./weeks/week-05-burp-and-owasp/README.md) |
| هفته ۶ | ۳۶ تا ۴۲ | رمزنگاری کاربردی، TLS و امنیت احراز هویت | [هفته ۶](./weeks/week-06-cryptography-and-passwords/README.md) |
| هفته ۷ | ۴۳ تا ۴۹ | فریم‌ورک‌های ارزیابی، سطح دسترسی و تونل‌زنی | [هفته ۷](./weeks/week-07-assessment-and-architecture/README.md) |
| هفته ۸ | ۵۰ تا ۶۰ | وایرلس، فارنزیک، مهندسی معکوس، دفاع و پروژه نهایی | [هفته ۸](./weeks/week-08-wireless-forensics-defense-capstone/README.md) |

## مشارکت

برای اصلاح خطاهای نگارشی، به‌روزرسانی ابزارها یا افزودن تمرین‌های جدید در چارچوب قانونی و آموزشی، Issue ثبت کنید یا Pull Request ارسال نمایید.

## مجوز

منتشرشده تحت مجوز [MIT](./LICENSE).

</div>
