# تمپلیت OpenLiteSpeed + وردپرس برای Dokploy — نسخه Blueprint (اختصاص دامنه از تب Domains)

این نسخه از تمپلیت به شکل **Dokploy Template (Blueprint)** است: یک ریپازیتوری کوچک با `meta.json` و `template.toml` که در پنجره **Create Service → Template** داک‌پلوی ظاهر می‌شود و با یک کلیک سرویس Compose می‌سازد.

تفاوت با نسخه قبل (labels-based):

| | نسخه Labels (پوشه `ols-dokploy-template`) | این نسخه (Blueprint) |
| --- | --- | --- |
| روش paste کردن compose | دستی در Create Service → Docker Compose | خودکار از پنجره Template |
| مسیر‌دهی دامنه (Traefik) | برچسب‌های داخل خود compose | **تب Domains داک‌پلوی** (برچسب‌ها را خود داک‌پلوی موقع deploy تزریق می‌کند) |
| مقادیر پیش‌فرض (رمزها و…) | دستی در Environment | موقع ساخت خودکار تولید می‌شوند (`${password:32}` و…) |
| دامنه اولیه | همان `DOMAIN` | یک دامنه موقت sslip.io ساخته می‌شود که بعداً در تب Domains به دامنه واقعی تغییرش می‌دهید |

> مهم: در این نسخه **هیچ برچسب traefik داخل compose نیست و نباید اضافه کنید**. دامنه‌ها فقط از تب **Domains** مدیریت می‌شوند؛ داک‌پلوی موقع deploy برچسب‌ها را خودش به سرویس تزریق می‌کند.

---

## 1. ساختار ریپازیتوری

```
ols-dokploy-template-domains/
├── meta.json                            ← فهرست تمپلیت‌ها (برای پنجره Template داک‌پلوی)
├── README.md                            ← همین راهنما
└── blueprints/
    └── ols-wordpress/
        ├── template.toml                ← تعریف متغیرها، env و دامنه پیش‌فرض
        ├── docker-compose.yml           ← استک (بدون برچسب traefik)
        └── logo.svg                     ← آیکون تمپلیت
```

داک‌پلوی این فایل‌ها را از یک URL می‌خواند:

- `<base-url>/meta.json` → فهرست تمپلیت‌ها
- `<base-url>/blueprints/ols-wordpress/template.toml` → تنظیمات تمپلیت
- `<base-url>/blueprints/ols-wordpress/docker-compose.yml` → خود استک

پس فقط کافی است این پوشه را روی یک URL استاتیک (GitHub Pages، هر هاست استاتیک، یا حتی raw.githubusercontent) بگذارید.

---

## 2. میزبانی ریپازیتوری تمپلیت (یک‌بار)

### روش GitHub Pages (پیشنهادی)

1. یک ریپازیتوری جدید در GitHub بسازید (مثلاً `my-dokploy-templates`)، **public**.
2. محتوای این پوشه را در ریشه آن push کنید (طوری که `meta.json` در ریشه ریپازیتوری باشد).
3. در تنظیمات ریپازیتوری: **Settings → Pages → Source: Deploy from a branch → main / root → Save**.
4. چند دقیقه صبر کنید. URL نهایی چیزی مثل این می‌شود:
   ```
   https://<username>.github.io/my-dokploy-templates
   ```
5. تست: `<URL>/meta.json` باید JSON را نشان دهد.

### روش raw.githubusercontent (ساده‌تر، بدون Pages)

می‌توانید مستقیم از raw هم استفاده کنید؛ Base URL این شکلی می‌شود:

```
https://raw.githubusercontent.com/<username>/<repo>/main
```

(هر دو کار می‌کنند؛ Pages برای تیم بهتر است چون URL تمیزتری دارد.)

---

## 3. معرفی ریپازیتوری به Dokploy (یک‌بار)

1. در Dokploy وارد **Project → Environment** شوید.
2. **Create Service → Template** را بزنید.
3. در پنجره تمپلیت‌ها، روی آیکون **تنظیمات (چرخ‌دنده)** کلیک کنید.
4. در فیلد **Custom Templates URL** آدرس Base URL خودتان را بگذارید:
   - GitHub Pages: `https://<username>.github.io/my-dokploy-templates`
   - raw: `https://raw.githubusercontent.com/<username>/<repo>/main`
5. Apply بزنید. حالا **OpenLiteSpeed WordPress** در فهرست تمپلیت‌ها ظاهر می‌شود.

> نکته: این تنظیم در مرورگر (localStorage) ذخیره می‌شود. دفعات بعدی هم همین URL را می‌بیند.

---

## 4. ساخت سایت جدید از تمپلیت

### گام 1: ساخت سرویس

1. **Create Service → Template** → **OpenLiteSpeed WordPress** → **Create**.
2. داک‌پلوی سرویس Compose را می‌سازد، رمزهای دیتابیس و ادمین را خودکار تولید می‌کند و در Environment می‌گذارد، و یک دامنه موقت (`…sslip.io`) روی سرویس `litespeed` تعریف می‌کند.
3. **هنوز Deploy نزنید.**

### گام 2: تنظیم متغیرها (قبل از اولین deploy)

وارد سرویس شوید → تب **Environment**. این‌ها را ویرایش کنید:

```env
DOMAIN=studiodayan.com
WP_TITLE=عنوان سایت شما
WP_ADMIN_USER=admin
WP_ADMIN_PASSWORD=رمز-دلخواه-و-قوی
WP_ADMIN_EMAIL=you@example.com
```

- بقیه متغیرها (رمزهای دیتابیس، نسخه‌ها) را نیازی نیست دست بزنید؛ خودکار تولید شده‌اند.
- `DOMAIN` مقدار پیش‌فرضش همان دامنه موقت sslip است؛ **حتماً قبل از deploy به دامنه واقعی تغییرش دهید** تا وردپرس از اول با URL درست نصب شود. (اگر فراموش کردید، مهم نیست — بعد از تغییر `DOMAIN` و redeploy، آدرس وردپرس خودکار همگام می‌شود.)
- جدول کامل متغیرها در بخش ۶ همین فایل است.

### گام 3: اختصاص دامنه از تب Domains (قلب این روش)

1. در سرویس، تب **Domains** را باز کنید. یک رکورد دامنه موقت (`…sslip.io`) می‌بینید که تمپلیت ساخته است.
2. روی آن کلیک/ویرایش کنید و:
   - **Host**: دامنه واقعی شما، مثلاً `studiodayan.com` (بدون `www` و بدون `https://`)
   - **Service Name**: `litespeed`
   - **Container Port**: `80`
   - **HTTPS**: فعال
   - **Certificate Provider**: `Let's Encrypt`
3. ذخیره کنید.
4. اگر رکورد sslip را نمی‌خواهید، به‌جای ویرایش می‌توانید حذفش کنید و از دکمه **Add Domain** یکی جدید بسازید با همین مقادیر (Host دامنه واقعی، Service `litespeed`، Port `80`، HTTPS + Let's Encrypt).
5. برای phpMyAdmin هم در همین تب یک دامنه جدا اضافه کنید: Service `phpmyadmin`، Port `80`، مثلاً `db.studiodayan.com`.

### گام 4: DNS و Deploy

1. رکورد A دامنه (`studiodayan.com`) را به IP سرور Dokploy بدهید و صبر کنید resolve شود.
2. **Deploy** را بزنید.
3. داک‌پلوی موقع deploy، برچسب‌های Traefik را (بر اساس تب Domains) خودکار داخل compose تزریق می‌کند؛ گواهی Let's Encrypt گرفته می‌شود و وردپرس نصب می‌شود.
4. سایت: `https://studiodayan.com` — ادمین: `https://studiodayan.com/wp-admin` با `WP_ADMIN_USER` / `WP_ADMIN_PASSWORD`.

---

## 5. تغییر دامنه بعداً

1. تب **Environment**: مقدار `DOMAIN` را به دامنه جدید تغییر دهید.
2. تب **Domains**: رکورد دامنه را ویرایش کنید و Host را به دامنه جدید تغییر دهید (HTTPS + Let's Encrypt روشن بماند).
3. DNS دامنه جدید را به سرور بدهید.
4. **Redeploy** کنید.
5. آدرس وردپرس (`home`/`siteurl`) در همان بالاآمدن خودکار به دامنه جدید همگام می‌شود (اسکریپت init این کار را می‌کند).

---

## 6. جدول متغیرها

متغیرها بعد از ساخت سرویس در تب **Environment** قابل ویرایش‌اند. مقادیر «تولید خودکار» موقع ساخت توسط تمپلیت پر می‌شوند:

| متغیر | پیش‌فرض تمپلیت | توضیح |
| --- | --- | --- |
| `DOMAIN` | دامنه موقت sslip (تولید خودکار) | **حتماً به دامنه واقعی تغییر دهید**؛ برای URL وردپرس و vhost داخلی OLS |
| `MYSQL_ROOT_PASSWORD` | تولید خودکار | رمز root دیتابیس |
| `MYSQL_DATABASE` | `wordpress` | نام دیتابیس |
| `MYSQL_USER` | `wordpress` | کاربر دیتابیس |
| `MYSQL_PASSWORD` | تولید خودکار | رمز کاربر دیتابیس |
| `WP_ADMIN_USER` | `admin` | ادمین وردپرس |
| `WP_ADMIN_PASSWORD` | تولید خودکار | رمز ادمین وردپرس |
| `WP_ADMIN_EMAIL` | `admin@example.com` | **حتماً ایمیل واقعی بگذارید** |
| `WP_AUTO_INSTALL` | `true` | نصب خودکار وردپرس |
| `WP_LSCACHE` | `true` | نصب LiteSpeed Cache |
| `WP_LOCALE` | `fa_IR` | زبان (با پکیج زبان نصب می‌شود) |
| `WP_TITLE` | `سایت وردپرسی` | عنوان اولیه سایت |
| `TZ` | `Asia/Tehran` | timezone |
| `OLS_VERSION` / `PHP_VERSION` | `1.9.6` / `lsphp83` | نسخه OLS و PHP (lsphp81 تا lsphp85) |
| `MARIADB_VERSION` / `PHPMYADMIN_VERSION` / `REDIS_VERSION` | `13.0` / `5.2.3` / `alpine` | نسخه سرویس‌های جانبی |

---

## 7. نصب خودکار وردپرس چه می‌کند؟

مثل نسخه Labels است؛ خلاصه:

1. تا 120 ثانیه برای MariaDB صبر می‌کند.
2. برای `DOMAIN` یک vhost در OpenLiteSpeed می‌سازد (با alias `www`).
3. وردپرس را دانلود می‌کند: اول با `--locale=fa_IR` امتحان می‌کند و چون `fa_IR` بیلد کامل ندارد، خودکار به en_US برمی‌گردد.
4. `wp-config.php` را می‌سازد، وردپرس را نصب می‌کند، محدودیت‌های حافظه و `DISALLOW_FILE_EDIT` را تنظیم می‌کند.
5. **پکیج زبان `fa_IR` را با `wp language core install --activate` نصب و فعال می‌کند** (روش درست برای زبان‌های بدون بیلد کامل).
6. LiteSpeed Cache را نصب و فعال می‌کند، پیوندهای یکتا را می‌سازد.
7. یک must-use plugin برای درست دیدن HTTPS پشت Traefik اضافه می‌کند.
8. در هر بالاآمدن، `home`/`siteurl` وردپرس را با `https://DOMAIN` همگام نگه می‌دارد.

---

## 8. نکات مهم

- **برچسب traefik اضافه نکنید**: در این نسخه مدیریت دامنه فقط از تب Domains انجام می‌شود. برچسب دستی + دامنه UI همزمان = تداخل روتر.
- **phpMyAdmin**: دامنه‌اش را هم از تب Domains بدهید (Service `phpmyadmin`، Port `80`). بدون دامنه، فقط داخل شبکه داخلی است.
- **Redis**: داخلی است؛ در LiteSpeed Cache → Object → Redis با Host `redis` و Port `6379`.
- **www**: اگر `www` می‌خواهید، در تب Domains یک رکورد دوم با Host `www.studiodayan.com` روی همان سرویس `litespeed` و Port `80` بسازید.
- **Isolated Deployment** را فعال نکنید (نام سرویس‌ها عوض می‌شود و `DB_HOST=mysql` می‌شکند).
- **سایت‌های بیشتر**: برای هر سایت، دوباره Create Service → Template. هر سرویس volumeها و دیتابیس خودش را دارد؛ فقط `DOMAIN` و دامنه تب Domains را یکتا بگذارید.
- **هشدارهای بی‌ضرر**: پیام‌های `io_uring … falling back to libaio` (MariaDB)، `Memory overcommit` (Redis) و `AH00558` (phpMyAdmin) در لاگ‌ها خطا نیستند و اقدامی لازم ندارند.

---

## 9. رفع اشکال سریع

| نشانه | راه‌حل |
| --- | --- |
| `The requested locale (fa_IR) was not found` | در نسخه فعلی رفع شده (fallback به en_US + پکیج زبان). compose تمپلیت را به آخرین نسخه آپدیت کنید و redeploy کنید؛ نصب خودکار retry می‌شود. |
| سایت با دامنه موقت sslip باز می‌شود | `DOMAIN` را در Environment و Host رکورد دامنه را در تب Domains به دامنه واقعی تغییر دهید و redeploy کنید. |
| 502 Bad Gateway | دامنه‌ای که در تب Domains ساختید Service اش `litespeed` و Port اش `80` باشد؛ لاگ کانتینر litespeed را ببینید. |
| گواهی گرفته نمی‌شود | DNS را چک کنید؛ پورت 80 باز باشد؛ اگر پشت Cloudflare proxied هستید، برای HTTP-01 باید DNS-only باشد. |
| وردپرس انگلیسی ماند | `docker exec -it <container> wp language core install fa_IR --activate --allow-root` |

---

## 10. منابع

- ریپازیتوری اصل OpenLiteSpeed Docker: https://github.com/litespeedtech/ols-docker-env
- مستندات Dokploy (Docker Compose): https://docs.dokploy.com/docs/core/docker-compose
- مستندات Dokploy (Domains): https://docs.dokploy.com/docs/core/domains
- ریپازیتوری رسمی تمپلیت‌های داک‌پلوی (برای دیدن ساختار blueprint ها): https://github.com/Dokploy/templates
