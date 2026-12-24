# تمپلیت OpenLiteSpeed + وردپرس — نسخه «دیتابیس و ردیس خارجی»

این نسخه برای زمانی است که **MySQL/MariaDB و Redis را بیرون از این استک** دارید (یک سرور دیتابیس مرکزی، یک سرویس مدیریت‌شده، یا یک کانتینر که جای دیگری اجرا می‌شود). در این نسخه:

- کانتینر **MariaDB** نصب نمی‌شود.
- کانتینر **Redis** نصب نمی‌شود.
- کانتینر **phpMyAdmin** نصب نمی‌شود.
- فقط **OpenLiteSpeed + PHP + وردپرس** بالا می‌آید و به دیتابیس و ردیس بیرونی وصل می‌شود.

دامنه، مثل نسخه Blueprint قبلی، **از تب Domains در داک‌پلوی** اختصاص داده می‌شود؛ هیچ برچسب `traefik` داخل compose نیست.

---

## 1. تفاوت با نسخه کامل

| | نسخه کامل | این نسخه |
| --- | --- | --- |
| MariaDB | کانتینر داخلی | **خارجی** (از پیش موجود) |
| Redis | کانتینر داخلی | **خارجی** (اختیاری) |
| phpMyAdmin | کانتینر داخلی | **ندارد** |
| وردپرس | نصب خودکار | نصب خودکار (به دیتابیس خارجی) |
| حجم / سادگی | بیشتر | کمتر؛ فقط یک کانتینر |
| مناسب برای | سایت مستقل با دیتابیس خودش | چند سایت روی یک دیتابیس مرکزی، دیتابیس مدیریت‌شده، یا زیرساخت موجود |

---

## 2. معماری

```
                     ┌──────────────────────────────┐
   کاربر ── HTTPS ──▶│  Traefik (Dokploy)           │
                     │  domain: example.com         │
                     └──────────────┬───────────────┘
                                    │ HTTP (port 80)
                     ┌──────────────▼───────────────┐
                     │  litespeed (OpenLiteSpeed)   │
                     │  PHP 8.3 + WordPress         │
                     │  docroot: /var/www/.../html  │
                     └───────┬──────────────┬───────┘
                             │              │
              TCP 3306       │              │  TCP 6379 (اختیاری)
              ┌──────────────▼───┐   ┌──────▼──────────┐
              │ MySQL / MariaDB  │   │ Redis           │
              │ (سرور بیرونی)     │   │ (سرور بیرونی)   │
              └──────────────────┘   └─────────────────┘
```

TLS روی Traefik تمام می‌شود؛ OpenLiteSpeed ترافیک معمولی HTTP را از Traefik می‌گیرد و یک must-use plugin کوچک به وردپرس می‌گوید که درخواست‌ها HTTPS بوده‌اند.

---

## 3. پیش‌نیازها

### 3.1. دیتابیس

یک دیتابیس و یک کاربر روی MySQL/MariaDB خارجی بسازید (نمونه):

```sql
CREATE DATABASE wordpress CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_520_ci;
CREATE USER 'wordpress'@'%' IDENTIFIED BY 'رمز-قوی-و-بلند';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wordpress'@'%';
FLUSH PRIVILEGES;
```

- به‌جای `%` بهتر است IP سرور Dokploy را بگذارید (مثلاً `'wordpress'@'203.0.113.10'`) تا دیتابیس به همه باز نباشد.
- دیتابیس باید از **شبکه‌ای که کانتینر OpenLiteSpeed در آن است** قابل دسترس باشد:
  - اگر دیتابیس روی همان سرور است: `DB_HOST` را IP سرور بگذارید، نه `127.0.0.1` (چون `127.0.0.1` داخل کانتینر به خود کانتینر اشاره می‌کند).
  - `bind-address` دیتابیس و فایروال باید اتصال از سرور Dokploy را روی پورت `3306` بپذیرند.
  - اگر دیتابیس یک کانتینر در پروژه دیگری از Dokploy است، باید شبکه Docker مشترک بسازید یا از IP میزبان استفاده کنید؛ در غیر این صورت از داخل این کانتینر قابل دسترس نیست.
- MySQL 8 با `caching_sha2_password` هم پشتیبانی می‌شود (بررسی اتصال با PHP `mysqli` انجام می‌شود، نه با کلاینت `mysql`).

### 3.2. ردیس (اختیاری)

- اگر `REDIS_HOST` را خالی بگذارید، وردپرس بدون object cache نصب می‌شود و هیچ تلاشی برای اتصال به Redis انجام نمی‌شود.
- اگر Redis رمز دارد، `REDIS_PASSWORD` را تنظیم کنید. اگر Redis فقط از شبکه داخلی قابل دسترس است، مطمئن شوید کانتینر OpenLiteSpeed به آن شبکه دسترسی دارد.
- اتصال TLS به Redis در این تمپلیت تنظیم نمی‌شود؛ در صورت نیاز به `rediss://` باید تنظیمات اضافه انجام شود.

### 3.3. دامنه

- رکورد A دامنه (مثلاً `example.com`) را به IP سرور Dokploy بدهید.
- دامنه را در تب **Domains** سرویس Compose اضافه می‌کنید (مراحل پایین). هیچ برچسبی به compose اضافه نکنید.

---

## 4. روش اول: استقرار با Docker Compose

### گام 1: ساخت سرویس

1. در Dokploy وارد **Project → Environment** شوید.
2. **Create Service → Docker Compose** را بزنید.
3. محتوای `docker-compose.yml` همین پوشه را paste کنید.
4. **Deploy نزنید**؛ اول متغیرها را تنظیم کنید.

### گام 2: تنظیم متغیرها (Environment)

تب **Environment** را باز کنید و این مقادیر را وارد کنید:

| متغیر | الزامی | نمونه | توضیح |
| --- | --- | --- | --- |
| `DOMAIN` | بله | `example.com` | دامنه سایت؛ همان Hostی که در تب Domains می‌دهید |
| `DB_HOST` | بله | `10.0.0.10` | میزبان MySQL/MariaDB خارجی |
| `DB_PORT` | خیر | `3306` | پورت دیتابیس |
| `DB_NAME` | بله | `wordpress` | نام دیتابیس (باید از قبل وجود داشته باشد) |
| `DB_USER` | بله | `wordpress` | کاربر دیتابیس |
| `DB_PASSWORD` | بله | رمز قوی | رمز کاربر دیتابیس |
| `REDIS_HOST` | خیر | `10.0.0.20` | میزبان Redis؛ خالی = بدون Redis |
| `REDIS_PORT` | خیر | `6379` | پورت Redis |
| `REDIS_PASSWORD` | خیر | خالی | رمز Redis در صورت وجود |
| `REDIS_DB` | خیر | `0` | شماره دیتابیس Redis |
| `WP_ADMIN_USER` | بله* | `admin` | نام کاربری ادمین وردپرس |
| `WP_ADMIN_PASSWORD` | بله* | رمز قوی | رمز ادمین وردپرس |
| `WP_ADMIN_EMAIL` | بله* | `you@example.com` | ایمیل ادمین |
| `WP_AUTO_INSTALL` | خیر | `true` | نصب خودکار وردپرس |
| `WP_LSCACHE` | خیر | `true` | نصب افزونه LiteSpeed Cache |
| `WP_LOCALE` | خیر | `fa_IR` | زبان وردپرس (پکیج زبان نصب می‌شود) |
| `WP_TITLE` | خیر | `سایت وردپرسی` | عنوان اولیه سایت |
| `TZ` | خیر | `Asia/Tehran` | timezone کانتینر |
| `OLS_VERSION` | خیر | `1.9.6` | نسخه OpenLiteSpeed |
| `PHP_VERSION` | خیر | `lsphp83` | نسخه PHP (`lsphp81` تا `lsphp85`) |

\* فقط وقتی `WP_AUTO_INSTALL=true` لازم است. اگر خالی بمانند، نصب وردپرس انجام نمی‌شود ولی کانتینر سالم بالا می‌آید.

> مقدار `MYSQL_ROOT_PASSWORD` در این نسخه وجود ندارد؛ چون دیتابیس مدیریت نمی‌شود.

### گام 3: اختصاص دامنه از تب Domains

1. در سرویس، تب **Domains** را باز کنید.
2. **Add Domain** را بزنید و:
   - **Host**: `example.com` (بدون `www` و بدون `https://`)
   - **Service Name**: `litespeed`
   - **Container Port**: `80`
   - **HTTPS**: فعال
   - **Certificate Provider**: `Let's Encrypt`
3. ذخیره کنید.
4. برای `www` یک رکورد دوم با Host `www.example.com` روی همان سرویس و پورت `80` بسازید.
5. برای دیتابیس و Redis دامنه‌ای لازم نیست؛ آن‌ها از بیرون این استک هستند.

### گام 4: DNS و Deploy

1. رکورد A دامنه را به IP سرور Dokploy بدهید و صبر کنید resolve شود.
2. **Deploy** را بزنید.
3. داک‌پلوی برچسب‌های Traefik را بر اساس تب Domains تزریق می‌کند؛ گواهی Let's Encrypt گرفته می‌شود و وردپرس نصب می‌شود.
4. سایت: `https://example.com` — ادمین: `https://example.com/wp-admin`.

---

## 5. روش دوم: استقرار با Blueprint (Template)

فرم Blueprint این تمپلیت در پکیج جداگانه `ols-dokploy-blueprints.zip` قرار دارد (پوشه `blueprints/ols-wordpress-external-db`). مراحل:

1. پوشه `ols-dokploy-blueprints` را روی یک هاست استاتیک بگذارید (GitHub Pages یا `raw.githubusercontent.com`).
2. در Dokploy: **Create Service → Template → آیکون تنظیمات (چرخ‌دنده) → Custom Templates URL** و Base URL را وارد کنید.
3. **OpenLiteSpeed WordPress (External DB)** را انتخاب و **Create** کنید.
4. قبل از Deploy، در تب **Environment** مقادیر `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` (و در صورت نیاز Redis) را پر کنید. مقادیر خالی باعث خطای واضحی هنگام Deploy می‌شوند.
5. در تب **Domains** رکورد دامنه را به دامنه واقعی تغییر دهید (Service `litespeed`، Port `80`، HTTPS + Let's Encrypt).
6. Deploy.

جزئیات میزبانی و ساختار ریپازیتوری در README همان پکیج آمده است.

---

## 6. نصب خودکار چه می‌کند؟

اسکریپت داخل کانتینر در هر بالاآمدن اجرا می‌شود و idempotent است:

1. **اتصال به دیتابیس**: تا ۱۲۰ ثانیه با PHP `mysqli` منتظر می‌ماند تا دیتابیس خارجی جواب دهد.
2. **ساخت vhost**: برای `DOMAIN` یک member در `httpd_config.conf` اضافه می‌کند و یک symlink به docroot می‌سازد؛ سپس OpenLiteSpeed را restart می‌کند.
3. **نصب وردپرس**: اگر `wp-config.php` وجود ندارد و دیتابیس در دسترس است:
   - `wp core download` را اول با `WP_LOCALE` امتحان می‌کند؛ برای زبان‌هایی مثل `fa_IR` که بیلد کامل ندارند، خودکار به `en_US` برمی‌گردد.
   - `wp-config.php` را با `DB_HOST:DB_PORT` می‌سازد.
   - `wp core install` را با `https://DOMAIN` اجرا می‌کند.
   - پکیج زبان `WP_LOCALE` را با `wp language core install --activate` نصب می‌کند.
   - LiteSpeed Cache را نصب و فعال می‌کند.
   - پیوندهای یکتا را روی `/index.php/%postname%/` می‌گذارد.
   - یک must-use plugin برای تشخیص HTTPS پشت Traefik می‌سازد.
   - مالکیت فایل‌ها را `1000:1000` می‌کند.
4. **اتصال Redis**: اگر `REDIS_HOST` خالی نباشد، ثابت‌های `WP_REDIS_*` را در `wp-config.php` می‌نویسد، افزونه `redis-cache` را نصب و فعال می‌کند و drop-in آن را با `wp redis enable` فعال می‌کند.
5. **همگام‌سازی URL**: در هر بالاآمدن، اگر `home`/`siteurl` وردپرس با `https://DOMAIN` فرق کند، آن را اصلاح می‌کند.

> اگر دیتابیس در دسترس نباشد، کانتینر بالا می‌ماند ولی وردپرس نصب نمی‌شود؛ بعد از رفع مشکل دیتابیس، کافی است یک‌بار دیگر Deploy/Restart کنید.

---

## 7. بررسی اتصال Redis

پس از نصب:

```bash
# نام کانتینر را پیدا کنید
docker ps --format 'table {{.Names}}\t{{.Image}}'

# وضعیت Redis را ببینید
docker exec -it <container> wp redis status --allow-root
```

اگر خروجی `Status: Connected` نشان داد، object cache فعال است. در غیر این صورت:

- `REDIS_HOST` و `REDIS_PORT` را در Environment چک کنید.
- مطمئن شوید Redis از شبکه کانتینر قابل دسترس است (نه فقط از روی هاست).
- اگر Redis رمز دارد، `REDIS_PASSWORD` را تنظیم و redeploy کنید.
- لاگ کانتینر را ببینید: `docker logs <container>`.

> افزونه Redis Object Cache برای اتصال از Predis استفاده می‌کند، بنابراین به افزونه PHP `redis` نیاز ندارد.

---

## 8. تغییر دامنه بعداً

1. تب **Environment**: مقدار `DOMAIN` را به دامنه جدید تغییر دهید.
2. تب **Domains**: رکورد دامنه را ویرایش کنید و Host را به دامنه جدید تغییر دهید (HTTPS + Let's Encrypt روشن بماند).
3. DNS دامنه جدید را به سرور بدهید.
4. **Redeploy** کنید.
5. آدرس `home`/`siteurl` وردپرس در همان بالاآمدن خودکار به دامنه جدید همگام می‌شود.

---

## 9. نکات امنیتی

- **برچسب traefik اضافه نکنید**: مدیریت دامنه فقط از تب Domains انجام می‌شود؛ برچسب دستی + دامنه UI همزمان باعث تداخل روتر می‌شود.
- **رمز دیتابیس**: یک رمز بلند و تصادفی استفاده کنید و آن را در جای امن نگه دارید.
- **دسترسی دیتابیس**: به‌جای `'user'@'%'` IP سرور Dokploy را محدود کنید.
- **phpMyAdmin**: در این نسخه وجود ندارد. برای مدیریت دیتابیس از ابزار خود سرویس دیتابیس استفاده کنید یا یک Adminer/phpMyAdmin جداگانه با دسترسی محدود بالا بیاورید.
- **WebAdmin**: پورت `7080`OpenLiteSpeed به بیرون باز نمی‌شود؛ در صورت نیاز از تانل SSH استفاده کنید.
- **پشتیبان‌گیری**: پشتیبان‌گیری از دیتابیس خارجی بر عهده سرویس دیتابیس است؛ volumeهای OpenLiteSpeed فقط تنظیمات و فایل‌های سایت را نگه می‌دارند.

---

## 10. رفع اشکال

| نشانه | راه‌حل |
| --- | --- |
| `external database is not reachable after 120s` | `DB_HOST`/`DB_PORT` را چک کنید؛ فایروال و `bind-address` دیتابیس؛ اینکه دیتابیس از شبکه کانتینر قابل دسترس باشد. |
| `Access denied for user 'wordpress'@...` | رمز یا host مجوز کاربر را در دیتابیس اصلاح کنید؛ `GRANT` را با host درست اجرا کنید. |
| `Error establishing a database connection` | مقادیر `DB_*` با دیتابیس واقعی مطابقت ندارد؛ `wp-config.php` را در کانتینر بررسی کنید. |
| `wp core download failed` | دسترسی اینترنت/DNS کانتینر را چک کنید؛ یک‌بار دیگر Deploy کنید. |
| `The requested locale (fa_IR) was not found` | در نسخه فعلی رفع شده (fallback به en_US + پکیج زبان)؛ اگر لاگ قدیمی است redeploy کنید. |
| وردپرس انگلیسی ماند | `docker exec -it <container> wp language core install fa_IR --activate --allow-root` |
| `wp redis status` خطا می‌دهد | `REDIS_HOST`/`REDIS_PORT`/`REDIS_PASSWORD` و دسترسی شبکه Redis را چک کنید. |
| 502 Bad Gateway | دامنه‌ای که در تب Domains ساختید Service `litespeed` و Port `80` باشد؛ لاگ کانتینر را ببینید. |
| گواهی گرفته نمی‌شود | DNS را چک کنید؛ پورت 80 باز باشد؛ اگر پشت Cloudflare proxied هستید، برای HTTP-01 باید DNS-only باشد. |
| سایت با دامنه قبلی باز می‌شود | `DOMAIN` و Host تب Domains را به‌روز کنید و redeploy کنید؛ اسکریپت init آدرس وردپرس را همگام می‌کند. |

---

## 11. منابع

- ریپازیتوری اصل OpenLiteSpeed Docker: https://github.com/litespeedtech/ols-docker-env
- مستندات Dokploy (Docker Compose): https://docs.dokploy.com/docs/core/docker-compose
- مستندات Dokploy (Domains): https://docs.dokploy.com/docs/core/domains
- افزونه Redis Object Cache: https://wordpress.org/plugins/redis-cache/
