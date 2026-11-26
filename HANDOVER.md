# Handover: Illam (homemaker app) and the Ramsho hub

Written for the next engineer or AI assistant. Read this first, then `CLAUDE.md`.
Last updated at commit `82ad2aa` (November 2026). **No secrets are in this file.** Their names are listed under "Configuration". Note: this repository is public, so never add real values here.

## 1. What this is
**Illam** is a household web app (PWA, no service worker) for homemakers, built by Ganesh Ramanan (GitHub `ganeshramanan`) with a salesperson friend. They may sell it. The brand name is not final; the friend chooses from Maligai Mate, Veettu Kanakku, Amma's List, Pantry Pal, Illam, Kitchen Kanakku. Change it with the `BRAND_NAME` environment variable or `shared/brand.config.js`.

- Repo: `https://github.com/ganeshramanan/homemaker-app`, branch `main`
- Live: `https://homemaker-app.onrender.com` (Render, free plan, sleeps when idle, first request is slow)
- Database: Neon Postgres, free plan (about 0.5 GB)
- A second small repo, `ganeshramanan/ramsho-hub` (live at `ramsho-hub.onrender.com`), is a static page that links all of Ganesh's products. It is separate and rarely changes.

Sections ("modules"), each switchable per user: **Groceries** (`provisions`), **Budget**, **Calendar**, **Diary**, **Weight**. The UI has English and Tamil (the Tamil was written by the AI and has never been reviewed by a Tamil reader).

## 2. How the owner wants you to work
- **He tests directly on Render, not locally.** Do not spend time on local servers or databases. Run `npm run build` to check the app compiles, commit, and push.
- **Push without asking** for this repo (he said so). Always `git add`, commit with a clear message, `git push` to `main`. Render redeploys in about a minute and runs migrations automatically.
- **Ask first only for the MotoBill production project** (a different repo with a live customer, Nambi sir at VT Motors). Never touch it from here.
- **No service worker and no extra caching.** There were past caching problems. The server sends `Cache-Control: no-store` for everything except `/assets/`.
- Keep UI mobile first, clean and simple. No emoji icons (use `lucide-react`). Replies to him should be short and structured, with tables where useful, and honest about what was and was not tested.
- Never put real passwords or keys in code, docs or chat. He has pasted secrets into chat before; remind him to rotate them.

## 3. Architecture
Node 22, Express 5 (ESM), Prisma 6, React 19 with Vite 8 and Tailwind 4. One service serves the API and the built frontend.

```
client/src/App.jsx          the whole UI in one large file (~2,400 lines)
client/src/calendar-utils.js  date helpers, also imported by the server
client/src/budget-groups.js   category to group rules, also imported by the server
client/src/theme.js         light/dark
server/index.js             app wiring, manifest, icons, static files
server/auth.js              sign-up with admin approval, demo user, sessions, admin routes, ALL_MODULES
server/provisions.js        list, stock, history, catalogue, parser
server/budget.js            income/expense entries, categories, groups, summary
server/calendar.js          events (repeat yearly/monthly)
server/diary.js             entries, mood, search, photos
server/weight.js            family members, readings, monthly reminder setting
server/reminders.js         email reminders: settings, daily job, Resend/SMTP sending
prisma/schema.prisma        data model; prisma/migrations/0001..0011 (+ 0008 photos, 0009 reminders, 0010 weight)
.github/workflows/reminders.yml   daily job (07:30 IST) that calls the app
```

Data is per user. Every query is scoped by `req.user.id`. The admin can switch sections on or off per user but has **no route that reads diary text, photos or weight data**. Keep it that way.

### Adding a new section (the established pattern)
1. Add the id to `ALL_MODULES` in `server/auth.js` and `SHIPPED_MODULES` plus `MODULE_LUCIDE` and `moduleLabel` in `App.jsx`.
2. New `server/<name>.js` router with `requireModule("<name>")`, registered in `server/index.js`.
3. New Prisma models and a **hand-written migration** in `prisma/migrations/00NN_name/`. Include an `UPDATE "User" SET modules = modules || ',name'` step if existing users should get it automatically (see `0010_weight`). Never edit an old migration.
4. A tab in `Main` (`tabs.push(...)`) and a component in `App.jsx`.

## 4. Behaviour worth knowing
- **Budget:** categories belong to groups (`saving`, `insurance`, `regular`, `lifestyle`) via `client/src/budget-groups.js`, with per-user overrides in `User.categoryGroups`. **Savings and investments are not expenses.** `/api/budget/summary` and the Budget screen both apply this, so they agree: balance = income - expenses - savings. Deleting a category moves its entries to "Other"; built-in categories are hidden per user (`User.hiddenCats`) with a "Restore default categories" link. Chart 1 shows every entry; chart 2 shows groups as a share of income, with "left over" counted under Savings & investment.
- **Stock and list:** names are tap-to-rename, units are changeable on Stock rows, Select mode deletes many at once (server routes `bulk-delete` only touch the caller's rows).
- **Diary photos:** stored as JPEG bytes in Postgres (`DiaryPhoto`), shrunk on the phone to 1280 px, max 6 a day, 900 KB each, **25 MB per person**. Served only through an owner-checked route.
- **Weight:** kg only. BMI only for adults (18+) with a height. Monthly reminder day stored in `User.weightReminderDay`.
- **Email reminders:** each user chooses up to 5 addresses and days before events (0, 1, 2, 3, 7, 14). The daily GitHub Action calls `POST /api/internal/send-reminders` with the `x-cron-key` header. `ReminderSent` prevents double sends. Sending uses **Resend** over HTTPS when `RESEND_API_KEY` is set, otherwise SMTP (SMTP does not work on Render's free plan because outbound mail ports are blocked).
- **Parser** (`server/parser.js`) understands English, Tanglish and Tamil shopping text.

## 5. Configuration (names only)
Render environment variables: `DATABASE_URL` (Neon pooled), `DIRECT_URL` (Neon direct, used by migrations), `BRAND_NAME`, `ADMIN_PHONE`, `ADMIN_PASSWORD` (creates the first admin at startup), `CRON_KEY` (shared secret for the daily job), `RESEND_API_KEY`, `MAIL_FROM` (see below), optional `SMTP_USER` and `SMTP_PASS`, optional `APP_URL` (used for the link in weight reminder emails).

GitHub Actions secrets on the repo: `APP_URL` and `CRON_KEY` (must equal Render's `CRON_KEY`).

## 6. Known issues and open items
**Needs the owner:**
- **`MAIL_FROM`** should be an address on a domain verified in Resend (for example on a domain he owns). Without it Resend only delivers to the account owner's own address. The Resend key in use is limited to the `grambi.in` domain.
- **Rotate secrets:** the Neon database password and the Render `CRON_KEY` were shown in chat and should be rotated. He also keeps a notes file on his Mac that held a MotoBill database password in plain text.
- **Neon free plan** has short backups. Schedule exports or upgrade before real customers.
- **Brand name** decision pending with the friend.
- **Tamil text** needs a native review.
- **Render free plan sleeps**; the first load after idle takes up to a minute. A paid plan fixes it.

**Not verified in production (never exercised by the owner when last checked):**
- Diary photos (upload, view, delete).
- The Weight section end to end, including the monthly reminder.
- The GitHub daily job (run it once from the Actions tab with "Dry run" ticked).
- Email to more than one address (blocked until `MAIL_FROM` uses a verified domain).

**Ideas the owner has raised but not requested to build yet:** a built-in diary microphone (needs an OpenAI key; he currently records in ChatGPT and pastes the text), quantity chips instead of fixed +/- steps on the grocery list, per-address emails so one bad address does not block the others, a "Today" shortcut on the Home dashboard for upcoming events.

## 7. Testing notes
There is no automated test suite in the repo. Earlier sessions used throw-away scripts: server-side checks against a temporary Postgres, and React render checks. If you add tests, put them in the repo. Local Postgres via `embedded-postgres` fails in a sandbox because it needs shared memory; `@electric-sql/pglite` with `@electric-sql/pglite-socket` worked as a local test database. The owner prefers to test on Render, so do not block on this.

## 8. Business context (for prioritising)
Ganesh also runs Grambi (business tools, `grambi.in`), MotoBill (garage billing, live with one customer, `motobill.in`), TileBill, Cartbi (shop cart), Gritbi (student site) and a WhatsApp chatbot demo for a laundry (Salavai). He has little revenue so far and asked for advice on building software that solves real problems. The advice given was: charge the first customers, pick one product and one customer type, follow up the leads who said no, and sell before building. Illam is a side project to impress his friend and may become a business.

## 9. First steps for a new session
1. Read this file and `CLAUDE.md`, then `git log --oneline | head -30`.
2. Run `npm install` and `npm run build` to confirm the app compiles.
3. Ask the owner what to work on, or start with the unverified items in section 6.
4. Keep commits small and push to `main` after each finished change.
