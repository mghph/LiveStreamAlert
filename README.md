<img width="929" height="492" alt="Screenshot 2026-12-09 215442" src="https://github.com/user-attachments/assets/628aa804-7bca-4c25-b99d-9b9bdf9971d0" />
# MgHpAlert

A live-stream notification system for **Twitch, Kick, YouTube, and Aparat**. Active channels are checked every minute, and notifications are sent to the user's Telegram bot and Discord channel. User information and banner images are stored in D1.

Each user creates their own Telegram bot using @BotFather and enters its token in the dashboard. The owner bot only reports system events to the administrator.

## Features

| Section | Description |
| --- | --- |
| Website | `index.html`, `styles.css`, and `app.js`; Persian RTL interface with scroll-triggered fade-in and fade-out effects. |
| Stream Sources | Each platform channel has its own independent entry and URL. Channel limits are enforced according to the subscription plan in both the interface and API. |
| Supported Platforms | Twitch, Kick, YouTube, and Aparat; Aparat live-stream detection and new video detection through RSS. |
| Notification Destinations | Each user's dedicated Telegram bot and Discord webhook; notifications are delivered to both simultaneously. |
| Notification Banner | Images are stored in D1. Files up to 1 MB retain their original format and dimensions. |
| Scheduled Monitoring | Cron runs every minute; each event is notified only once. |
| Stream Duration and Timing | Stream start times are recorded in alerts. Each stream session's end time and the total daily streaming duration are reported through Telegram and Discord. |
| Subscription Purchase | Users select a plan and contact the Telegram bot to activate their settings. The dashboard becomes accessible after administrator approval. |

## Subscription Plans

| Plan | Price | Maximum Stream Channels |
| --- | ---: | ---: |
| 1 Month | 1,725,000 Toman | 1 |
| 3 Months | 4,600,000 Toman | 2 |
| 6 Months | 8,625,000 Toman | 3 |

Prices in Toman have been increased by 15% compared to the previous pricing.

After logging in, users select a subscription plan on the website. Their order is registered with a pending administrator approval status.

Before displaying dashboard settings, the user profile shows a link to contact the Telegram bot. Once the subscription is approved, dashboard settings become accessible.

The administrator can approve an order or directly configure a user's subscription plan and expiration date. Previous plans remain in the records but cannot be approved.

## Installation and Deployment

```bash
npm install

# Database
npx wrangler d1 create streamalert
# Add the generated database_id to wrangler.toml.
npx wrangler d1 execute streamalert --remote --file=./schema.sql

# Secrets
npx wrangler secret put SESSION_SECRET
npx wrangler secret put ADMIN_PASSWORD
npx wrangler secret put OWNER_BOT_TOKEN

# Optional: Platform API credentials
npx wrangler secret put TWITCH_CLIENT_ID
npx wrangler secret put TWITCH_CLIENT_SECRET
npx wrangler secret put YOUTUBE_API_KEY

# Deploy
npx wrangler deploy
```

For existing databases, new tables and columns are automatically created on the first request.

The same migration also removes legacy Cloudflare OAuth connection tables from the main database. This does not delete independent Workers or D1 databases previously created in users' Cloudflare accounts. However, this website will no longer connect to them, and their data will no longer be accessible through the website.

Manage or delete these independent resources directly from the Cloudflare dashboard.

If you previously configured the `CF_TOKEN_ENCRYPTION_KEY` secret for OAuth connections, remove it after updating:

```bash
npx wrangler secret delete CF_TOKEN_ENCRYPTION_KEY
```

Banners are stored directly in D1 without using R2. To comply with D1's 2 MB per-row limit, the maximum original image size is 1 MB. The image format and dimensions are not modified.

Telegram's image retrieval limitations still apply. If Telegram cannot accept or retrieve an image, a text notification with a link button is sent instead.

After deployment, log in to the administrator dashboard using `ADMIN_USERNAME` (default: `admin`) and `ADMIN_PASSWORD`.

## Installing an Independent Instance in the User's Cloudflare Account

From the user dashboard, users can install an independent instance of MgHpAlert in their own Cloudflare account.

This feature creates a new Worker and a fresh D1 database, initializes the required tables, and configures a cron job to check live streams every minute. The original hosted instance remains unchanged.

Users must provide their Cloudflare Account ID and an API Token with the following permissions:

- **Workers Scripts: Edit**
- **D1: Edit**

The token is transmitted from the MgHpAlert server to Cloudflare solely for the installation process. It is not stored in the database or application logs.

After installation, users should revoke the API Token in Cloudflare.

The initial login username is `admin`. A randomly generated password is displayed in the dashboard only once. Make sure to save it immediately.

All data belonging to this instance remains in the dedicated D1 database associated with its Worker.

If `workers.dev` is not enabled for the Cloudflare account, the Worker and D1 database will still be created, but the Worker domain must be enabled or located through the **Workers & Pages** section of the Cloudflare dashboard.

Deleting a user's MgHpAlert account does not automatically delete the Worker or D1 database created in their Cloudflare account.

From the independent instance card, users can also replace the Worker code with the latest version deployed on the main website using a temporary API Token.

This update preserves:

- D1 database data
- Passwords
- Custom bindings
- The existing minute-based cron schedule

Users can also reset their installation. This operation deletes and recreates both the Worker and D1 database, permanently erasing all associated data. The newly generated login password is displayed only once.

Deleting the Worker and D1 database without reinstalling is also supported. This operation is irreversible.

## User-Owned Telegram Bot

1. Open Telegram and contact `@BotFather`.
2. Send `/newbot` and create a new bot.
3. Copy the bot token and enter it in the MgHpAlert dashboard.
4. The system automatically configures the bot's webhook.
5. Promote the bot to administrator in your Telegram channel or add it to a group, then configure the notification destination in the dashboard.
6. To connect your Telegram account and enable username mentions, open the account connection link in the dashboard and send `/start` to the bot.

Each bot token belongs exclusively to its respective user and is never returned in API responses.

## Discord Notifications

Each user can connect their own Discord channel through a webhook. There is no need to create a Discord bot or provide a bot token.

1. Open your Discord server settings and navigate to **Integrations → Webhooks**.
2. Create a webhook, select the destination channel, and copy its webhook URL.
3. Save the webhook URL in the MgHpAlert user dashboard and click the test notification button.

A webhook URL is a confidential credential, similar to a password. The API never returns it to the browser.

Users can replace or delete their webhook at any time.

Live notifications, individual stream session endings, and total daily streaming durations are sent to the configured destination for each channel.

All daily time calculations use the **Tehran time zone**.

## Notification Banner

- The original image is stored as Base64 directly in D1. Files up to 1 MB are accepted without changing their format or dimensions.
- The public image URL is served through `GET /api/banner/img/<userId>`.
- If Telegram cannot retrieve the image during delivery, a text notification with a link button is sent instead.
- Banner update quotas:
  - 1-month plan: 10 updates
  - 3-month plan: 30 updates
  - 6-month plan: 60 updates

The banner update quota resets whenever an order is approved.

## Supported Platforms

| Platform | Requirements | Monitoring Method |
| --- | --- | --- |
| Twitch | `TWITCH_CLIENT_ID` and `TWITCH_CLIENT_SECRET` | Helix Streams API |
| YouTube | `YOUTUBE_API_KEY` (optional) | Data API and channel RSS |
| Kick | — | Public Kick API |
| Aparat | — | Live status API and channel video RSS |

## Project Structure

```text
index.html        Website
styles.css        Styles and colors
app.js            Frontend application logic
src/index.js      Request entry point and cron handler
src/api.js        API endpoints
src/auth.js       Authentication
src/telegram.js   Telegram notifications and webhook handling
src/discord.js    Discord webhooks and notification formatting
src/owner.js      System event reporting to the administrator
src/banner.js     Banner storage and quota calculation
src/cloudflare.js Hosted D1 database access
src/db.js         D1 table creation and migrations
src/providers.js  Twitch, YouTube, Kick, and Aparat integration logic
src/poller.js     Periodic monitoring and notification delivery
src/plans.js      Subscription pricing and channel limits
schema.sql        D1 database schema, including live sessions and daily streaming duration totals
wrangler.toml     Connection and scheduling configuration
```

## Important Notes

- Cron runs every minute. The first monitoring cycle for each account establishes a baseline and does not generate notifications for previously published videos.
- The exact stream start time is retrieved from the platform whenever available. Otherwise, the system records the time when the stream is first detected.
- A stream session is considered ended after five minutes without detecting the live stream. This prevents temporary API interruptions from incorrectly marking a stream as finished.
- The recorded end time is the last moment the stream was successfully detected.
- Sessions that have not been monitored for an extended period, such as when a subscription expires, are silently closed.
- Session durations are aggregated per channel in D1. Calendar days follow the Tehran time zone, and streams crossing midnight are split between the two corresponding days.
- Each notification is sent only once. If delivery fails across all configured destinations, the system retries for several minutes.
- Users who have gone the longest without being checked are prioritized for monitoring.
- Old logs and monitoring keys are periodically cleaned up.
- Administrator bot reports include user registrations, legacy orders, bot connections, banner updates, and notification delivery results.
- Legacy orders remain in D1 and are visible in the administrator dashboard. Orders associated with discontinued plans cannot be approved, preventing accidental activation.
- `.assetsignore` excludes internal files such as `src/`, `wrangler.toml`, and `schema.sql` from public access.
- 
# MgHpAlert

سامانه‌ی اعلان لایو برای **توییچ، کیک، یوتیوب و آپارات**. وضعیت کانال‌های فعال هر دقیقه بررسی می‌شود و اعلان به تلگرام و کانال Discord کاربر فرستاده می‌شود. اطلاعات کاربران و تصویر بنر در D1 نگهداری می‌شود.

هر کاربر ربات تلگرام خودش را با @BotFather می‌سازد و توکن را در پنل وارد می‌کند. ربات مدیر فقط رویدادهای سامانه را به مدیر گزارش می‌دهد.

## امکانات

| بخش | توضیح |
| --- | --- |
| سایت | `index.html`، `styles.css` و `app.js`؛ رابط فارسی و راست‌چین با محوشدن بخش‌ها هنگام اسکرول |
| منابع استریم | هر کانال پلتفرم و لینک مستقل دارد؛ ظرفیت بر اساس پلن در رابط و API بررسی می‌شود |
| پلتفرم‌ها | Twitch، Kick، YouTube و Aparat؛ شناسایی لایو آپارات و ویدیوی تازه از RSS |
| مقصدهای اعلان | ربات اختصاصی تلگرام و وبهوک Discord هر کاربر؛ ارسال هم‌زمان به هر دو |
| بنر اعلان | تصویر در D1 ذخیره می‌شود؛ فایل تا ۱ مگابایت با فرمت و ابعاد اصلی می‌ماند |
| بررسی زمان‌بندی‌شده | کرون هر دقیقه؛ هر رویداد فقط یک‌بار اعلام می‌شود |
| مدت و زمان لایو | زمان شروع در الرت ثبت می‌شود؛ پایان هر نوبت و جمع کل لایو همان روز در تلگرام و Discord اعلام می‌شود |
| خرید اشتراک | کاربر پلن را انتخاب می‌کند و برای فعال‌شدن تنظیمات به ربات تلگرام پیام می‌دهد؛ پس از تأیید مدیر، پنل باز می‌شود |

## پلن‌ها

کاربر پس از ورود، پلن را از سایت انتخاب می‌کند و سفارش در وضعیت انتظار تأیید مدیر ثبت می‌شود. در پروفایل، پیش از نمایش تنظیمات، لینک پیام به ربات تلگرام نشان داده می‌شود؛ پس از تأیید اشتراک، تنظیمات پنل باز می‌شوند. مدیر می‌تواند سفارش را تأیید کند یا پلن و تاریخ انقضای کاربر را مستقیم تنظیم کند. پلن‌های قدیمی در سوابق باقی می‌مانند و قابل تأیید نیستند.

## راه‌اندازی

```bash
npm install

# پایگاه داده
npx wrangler d1 create streamalert
# database_id خروجی را در wrangler.toml قرار بده.
npx wrangler d1 execute streamalert --remote --file=./schema.sql

# سکرت‌ها
npx wrangler secret put SESSION_SECRET
npx wrangler secret put ADMIN_PASSWORD
npx wrangler secret put OWNER_BOT_TOKEN
# اختیاری برای اتصال API پلتفرم‌ها
npx wrangler secret put TWITCH_CLIENT_ID
npx wrangler secret put TWITCH_CLIENT_SECRET
npx wrangler secret put YOUTUBE_API_KEY

# دیپلوی
npx wrangler deploy
```

در دیتابیس‌های قبلی، جدول‌ها و ستون‌های جدید به‌صورت خودکار در اولین درخواست ساخته می‌شوند. همان مهاجرت، جدول‌های قدیمی اتصال OAuth کلادفلر را نیز از دیتابیس اصلی حذف می‌کند. این کار Workerها و D1های مستقلی را که قبلاً در حساب‌های کاربران ساخته شده‌اند پاک نمی‌کند؛ اما این سایت دیگر به آن‌ها وصل نمی‌شود و داده‌هایشان از سایت در دسترس نخواهد بود. منابع مستقل را در داشبورد Cloudflare مدیریت یا حذف کن. اگر قبلاً سکرت `CF_TOKEN_ENCRYPTION_KEY` را برای اتصال OAuth تنظیم کرده‌ای، پس از به‌روزرسانی آن را هم حذف کن: `npx wrangler secret delete CF_TOKEN_ENCRYPTION_KEY`. بنرها بدون R2، در همان D1 ذخیره می‌شوند. برای رعایت سقف ۲ مگابایتی هر ردیف D1، اندازه‌ی فایل اصلی حداکثر ۱ مگابایت است؛ فرمت و ابعاد تصویر تغییر نمی‌کند. محدودیت دریافت عکس در تلگرام همچنان برقرار است و اگر تلگرام قالبی را نپذیرد، اعلان متنی جایگزین می‌شود.

بعد از دیپلوی، با `ADMIN_USERNAME` (پیش‌فرض `admin`) و `ADMIN_PASSWORD` وارد پنل مدیر شو.

## نصب نسخهٔ مستقل در حساب Cloudflare کاربر

از پنل کاربری می‌توان یک نسخهٔ مستقل MgHpAlert را در حساب Cloudflare خود کاربر نصب کرد. این گزینه یک Worker و یک D1 تازه می‌سازد، جدول‌ها را آماده می‌کند و کرون بررسی لایو را هر دقیقه تنظیم می‌کند؛ نسخهٔ میزبانی‌شدهٔ اصلی تغییر نمی‌کند.

کاربر باید شناسهٔ حساب Cloudflare و یک API Token با دسترسی‌های **Workers Scripts: Edit** و **D1: Edit** وارد کند. توکن فقط برای همان نصب از سرور MgHpAlert به Cloudflare فرستاده می‌شود؛ در دیتابیس یا گزارش‌های برنامه ذخیره نمی‌شود. پس از نصب، کاربر باید توکن را در Cloudflare لغو کند. نام کاربری ورود اولیه `admin` است و رمز تصادفی فقط یک‌بار در پنل نمایش داده می‌شود؛ آن را همان موقع ذخیره کن.

اطلاعات این نسخه در D1 اختصاصی همان Worker می‌ماند. اگر `workers.dev` در حساب فعال نباشد، Worker و D1 ساخته می‌شوند اما باید دامنهٔ Worker را از بخش Workers & Pages حساب Cloudflare فعال یا پیدا کرد. حذف حساب کاربری MgHpAlert، Worker و D1 ساخته‌شده را از حساب Cloudflare حذف نمی‌کند. از کارت نسخهٔ مستقل می‌توان با API Token موقت، کد Worker را با نسخهٔ فعلی سایت جایگزین کرد؛ در این به‌روزرسانی داده‌های D1، رمزها، Bindingهای سفارشی و زمان‌بندی دقیقه‌ای نگه داشته می‌شوند. همچنین می‌توان نصب را بازنشانی کرد: Worker و D1 حذف و دوباره ساخته می‌شوند و همهٔ داده‌ها برای همیشه پاک می‌شوند؛ رمز ورود جدید فقط همان بار نمایش داده می‌شود. حذف Worker و D1 بدون نصب دوباره نیز در دسترس است و برگشت‌پذیر نیست.

## ربات اختصاصی کاربر

۱. در تلگرام به `@BotFather` پیام بده، `/newbot` را بزن و توکن بگیر.
۲. توکن را در پنل MgHpAlert وارد کن.
۳. سامانه وبهوک ربات را تنظیم می‌کند.
۴. ربات را در کانال ادمین کن یا به گروه اضافه کن و مقصد را در پنل ثبت کن.
۵. برای اتصال اکانت تلگرام و منشن نام کاربری، از پنل لینک اتصال را باز کن و `/start` بزن.

توکن ربات به حساب همان کاربر اختصاص دارد و در پاسخ‌های API برگردانده نمی‌شود.

## ارسال در Discord

هر کاربر می‌تواند وبهوک کانال خودش را به پنل وصل کند؛ نیازی به ساخت ربات Discord یا وارد کردن توکن ربات نیست:

1. در تنظیمات سرور Discord، بخش **Integrations → Webhooks** را باز کن.
2. وبهوک بساز، کانال مقصد را انتخاب کن و لینک وبهوک را کپی کن.
3. در پنل کاربری MgHpAlert لینک را ذخیره کن و دکمه‌ی ارسال تست را بزن.

لینک وبهوک مثل رمز محرمانه است؛ API آن را به مرورگر برنمی‌گرداند. کاربر می‌تواند وبهوک را جایگزین یا حذف کند. لایوها، پایان هر نوبت و جمع مدت لایو همان روز برای هر کانال به همان مقصد فرستاده می‌شوند؛ زمان روز بر اساس تهران است.

## بنر اعلان

- تصویر اصلی به‌صورت Base64 در D1 ذخیره می‌شود؛ فایل تا ۱ مگابایت پذیرفته می‌شود و فرمت و ابعادش تغییر نمی‌کند.
- آدرس عمومی تصویر از مسیر `GET /api/banner/img/<userId>` ارائه می‌شود.
- هنگام ارسال، اگر تلگرام نتواند تصویر را دریافت کند، پیام متنی با دکمه‌ی لینک فرستاده می‌شود.
- سهمیه‌ی تغییر بنر: ۱۰ بار برای یک‌ماهه، ۳۰ بار برای سه‌ماهه و ۶۰ بار برای شش‌ماهه. با تأیید سفارش، سهمیه ریست می‌شود.

## پلتفرم‌ها

| پلتفرم | نیازمندی | روش بررسی |
| --- | --- | --- |
| Twitch | `TWITCH_CLIENT_ID` و `TWITCH_CLIENT_SECRET` | Helix streams API |
| YouTube | `YOUTUBE_API_KEY` اختیاری | Data API و RSS کانال |
| Kick | — | API عمومی Kick |
| Aparat | — | API وضعیت لایو و RSS ویدیوهای کانال |

## ساختار پروژه

```text
index.html        سایت
styles.css        استایل‌ها و رنگ‌ها
app.js            منطق فرانت‌اند
src/index.js      ورودی درخواست‌ها و کرون
src/api.js        مسیرهای API
src/auth.js       احراز هویت
src/telegram.js   ارسال اعلان و وبهوک تلگرام
src/discord.js    وبهوک Discord و قالب اعلان
src/owner.js      گزارش رویدادها به مدیر
src/banner.js     ذخیره‌ی بنر و محاسبه‌ی سهمیه
src/cloudflare.js دسترسی به D1 میزبانی‌شده
src/db.js         ساخت و مهاجرت جداول D1
src/providers.js  منطق Twitch، YouTube، Kick و Aparat
src/poller.js     بررسی دوره‌ای و ارسال اعلان
src/plans.js      قیمت پلن‌ها و ظرفیت کانال‌ها
schema.sql        جداول D1، از جمله نشست‌های لایو و جمع روزانه‌ی مدت پخش
wrangler.toml     تنظیمات اتصال و زمان‌بندی
```

## نکته‌ها

- کرون هر دقیقه اجرا می‌شود؛ اولین بررسی هر حساب خط پایه است و ویدیوهای قدیمی را اعلام نمی‌کند.
- زمان شروع دقیق از پلتفرم گرفته می‌شود اگر موجود باشد؛ وگرنه زمان اولین شناسایی سامانه ثبت می‌شود. پایان هر نوبت پس از پنج دقیقه شناسایی‌نشدن لایو ثبت می‌شود تا قطعی کوتاه API باعث پایان اشتباه نشود، و زمان پایان همان آخرین لحظه‌ای است که لایو دیده شده. نوبتی که مدت‌ها بررسی نشده باشد (مثلاً در زمان پایان اشتراک) بی‌صدا بسته می‌شود. مدت نوبت‌ها برای همان کانال در D1 جمع می‌شود؛ روزها بر اساس وقت تهران هستند و پخشِ عبوری از نیمه‌شب بین دو روز تقسیم می‌شود.
- هر اعلان فقط یک‌بار فرستاده می‌شود؛ اگر ارسال به همه‌ی مقصدها ناموفق باشد، تا چند دقیقه دوباره تلاش می‌شود. کاربری که مدت بیشتری از بررسی‌اش گذشته باشد اول بررسی می‌شود، و لاگ‌ها و کلیدهای قدیمی هر بررسی پاک‌سازی می‌شوند.
- گزارش‌های ربات مدیر شامل ثبت‌نام، سفارش‌های قدیمی، اتصال ربات، تغییر بنر و نتیجه‌ی اعلان‌ها است.
- سفارش‌های قدیمی در D1 باقی می‌مانند و در پنل مدیر قابل مشاهده‌اند؛ سفارش‌های پلن‌های حذف‌شده برای جلوگیری از فعال‌سازی اشتباه قابل تأیید نیستند.
- `.assetsignore` فایل‌های داخلی مانند `src/`، `wrangler.toml` و `schema.sql` را از دسترس عمومی خارج می‌کند.
