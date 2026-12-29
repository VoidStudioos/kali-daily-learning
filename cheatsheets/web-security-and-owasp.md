# 🕸️ برگه تقلب امنیت وب و OWASP (Web Security & HTTP)

---

## ۱. بررسی درخواست‌ها و هدرهای HTTP با `curl`

```bash
# مشاهده فقط هدرهای پاسخ سرور
curl -I http://127.0.0.1:8080

# نمایش کامل مراحل اتصال، درخواست و پاسخ (Verbose)
curl -v http://127.0.0.1:8080

# دنبال کردن ریدایرکت‌ها
curl -L http://127.0.0.1:8080

# ارسال درخواست POST با داده JSON
curl -X POST http://127.0.0.1:3000/api/test \
  -H "Content-Type: application/json" \
  -d '{"key":"value"}'

# ذخیره و ارسال کوکی‌ها
curl -c cookies.txt -b cookies.txt http://127.0.0.1:8080
```

---

## ۲. کدهای وضعیت HTTP مهم در تحلیل امنیت

| بازه | معنا | نمونه‌های کلیدی |
|---|---|---|
| `2xx` | موفقیت | `200 OK`, `201 Created`, `204 No Content` |
| `3xx` | تغییر مسیر | `301 Moved Permanently`, `302 Found`, `304 Not Modified` |
| `4xx` | خطای کلاینت | `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `429 Too Many Requests` |
| `5xx` | خطای سرور | `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable` |

---

## ۳. هدرهای امنیتی مهم HTTP (Security Headers)

در ممیزی امنیتی وب، وجود و تنظیم صحیح این هدرها بررسی می‌شود:

| هدر | هدف امنیتی |
|---|---|
| `Strict-Transport-Security` (HSTS) | اجبار مرورگر به استفاده از HTTPS |
| `Content-Security-Policy` (CSP) | محدود کردن منابع مجاز اسکریپت و کاهش ریسک XSS |
| `X-Content-Type-Options: nosniff` | جلوگیری از حدس نوع محتوا (MIME Sniffing) |
| `X-Frame-Options` / `frame-ancestors` | جلوگیری از Clickjacking |
| `Referrer-Policy` | کنترل اطلاعات ارسالی در هدر Referer |
| `Set-Cookie` (`HttpOnly`, `Secure`, `SameSite`) | محافظت از کوکی نشست در برابر دسترسی اسکریپت و CSRF |

---

## ۴. خلاصه OWASP Top 10 (مفاهیم کلیدی و راهکار دفاعی)

| رده | توضیح کوتاه | دفاع اصلی |
|---|---|---|
| **Broken Access Control** | دسترسی کاربر به منابعی خارج از سطح مجوز خود (مثل IDOR) | بررسی مجوز در سمت سرور برای هر درخواست (Deny by Default) |
| **Cryptographic Failures** | افشای داده حساس به دلیل رمزنگاری ضعیف یا عدم استفاده از TLS | استفاده از TLS 1.3، الگوریتم‌های استاندارد (AES-GCM, Argon2id) |
| **Injection (SQLi, Command, ...)** | ورود داده نامعتبر به مفسر پایگاه‌داده یا سیستم | استفاده از Parameterized Queries / Prepared Statements و اعتبارسنجی ورودی |
| **Insecure Design** | نقص در معماری و طراحی امنیتی نرم‌افزار | Threat Modeling و طراحی دفاعی از ابتدا |
| **Security Misconfiguration** | تنظیمات پیش‌فرض ناامن، پیام‌های خطای پرجزئیات، پورت‌های باز | سخت‌سازی سرور، حذف فایل‌ها و حساب‌های پیش‌فرض، غیرفعال کردن Debug در Production |
| **Vulnerable Components** | استفاده از کتابخانه‌ها و فریم‌ورک‌های قدیمی و آسیب‌پذیر | مدیریت وابستگی‌ها (SBOM)، به‌روزرسانی منظم و اسکن SCA |
| **Auth & Identification Failures** | ضعف در احراز هویت، مدیریت نشست یا رمزهای ضعیف | MFA، سیاست رمز قوی، Rate Limiting و چرخش شناسه نشست |
| **SSRF** | وادار کردن سرور به ارسال درخواست به منابع داخلی | لیست مجاز دامنه‌ها (Allowlist)، مسدود کردن IPهای داخلی و Metadata |

---

## ۵. ابزارهای بررسی وب در محیط آزمایشگاه مجاز

```bash
# شناسایی فناوری‌های وب‌سایت آزمایشگاهی
whatweb http://127.0.0.1:8080

# بررسی پیکربندی وب‌سرور آزمایشگاهی با Nikto
nikto -h http://127.0.0.1:8080

# استفاده از پروکسی Burp Suite (تنظیم پیش‌فرض)
# Proxy Listener: 127.0.0.1:8080
# ابزارهای کلیدی: Proxy (Intercept & HTTP History), Repeater, Decoder, Comparer
```
