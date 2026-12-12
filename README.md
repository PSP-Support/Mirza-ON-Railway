
### 1. Create the Railway project

1. Create a Railway project and add a **MySQL** service.
2. Add this repository as a service (or upload the repository to your own GitHub repository and connect it). Railway detects the root `Dockerfile`.
3. In the web service, set `PORT=8080` and add the variables below. Use Railway reference variables for the MySQL service so credentials stay synchronized.
4. Under Networking, generate a public domain. Set `APP_URL` to that full `https://` URL.
5. Attach a Railway Volume to the web service at `/app/storage` so cache and runtime status files survive redeploys. The MySQL service stores the actual application records.

### 2. Required Variables

| Variable | Value |
|---|---|
| `TELEGRAM_BOT_TOKEN` | Token from BotFather |
| `TELEGRAM_ADMIN_ID` | Numeric Telegram ID of the primary administrator |
| `TELEGRAM_BOT_USERNAME` | Bot username without `@` |
| `PANEL_ADMIN_USERNAME` | Initial web-panel username (default `admin`; only used when the admin table is first created) |
| `PANEL_ADMIN_PASSWORD` | Strong initial web-panel password (required for first setup; only used when the admin table is first created) |
| `APP_URL` | Public Railway URL, e.g. `https://name.up.railway.app` |
| `DB_HOST` | `${{MySQL.MYSQLHOST}}` reference |
| `DB_PORT` | `${{MySQL.MYSQLPORT}}` reference |
| `DB_NAME` | `${{MySQL.MYSQLDATABASE}}` reference |
| `DB_USER` | `${{MySQL.MYSQLUSER}}` reference |
| `DB_PASSWORD` | `${{MySQL.MYSQLPASSWORD}}` reference |
| `PORT` | `8080` |
| `AUTO_SETUP` | `true` |
| `RAILWAY_PROXY_MODE` | `true` (required for Telegram webhook requests through Railway proxy) |

The configuration also recognizes Railway's `MYSQLHOST`, `MYSQLPORT`, `MYSQLDATABASE`, `MYSQLUSER`, `MYSQLPASSWORD`, and `MYSQL_URL`/`DATABASE_URL` variables. Do not publish your bot token or database password.

### 3. What happens at startup

- Waits for MySQL, applies the original Mirza schema and migrations via `table.php`, and registers the Telegram webhook against `APP_URL`.
- Starts Apache and the original `cronbot/run.php` dispatcher (every 60 seconds).
- `/healthz.php` is the Railway health-check endpoint.
- The original admin panel remains at `/panel/login.php`; the customer Mini App remains under `/app/`. On a brand-new database, the first web-panel login is the configured `PANEL_ADMIN_USERNAME` (default `admin`) and `PANEL_ADMIN_PASSWORD`. Changing these Railway variables later does not reset an already-created admin account; change the password from the panel settings instead.

### 4. Important limitations and setup still required

- Configure VPN panel credentials, products, payment gateway keys, report channels and other business settings from the Mirza admin interface after the first successful deployment. Those external services cannot be inferred from this source archive.
- Each VPN panel must be reachable from Railway over the network and must allow the required API/SSH access.
- Payment providers may require you to register callback URLs using your Railway public domain.
- Telegram webhook delivery is protected by Mirza's generated high-entropy webhook secret. On Railway the platform proxy prevents the original direct-IP check from seeing Telegram's address; the application therefore relies on the webhook secret check for that deployment path.
- For production, keep one web replica while the cron dispatcher runs in the same container; multiple replicas could duplicate scheduled work.
- This project is licensed under AGPL-3.0-or-later. If you modify and offer it as a network service, review the license obligations and preserve required notices/source availability.

### 5. Verify

After deployment, open `https://YOUR-DOMAIN/healthz.php`, then visit `https://YOUR-DOMAIN/panel/login.php`. Send `/start` to your Telegram bot. Check Railway deployment logs for `[Mirza]` startup messages and PHP errors.
