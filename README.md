# ₹ Cashflow: personal expense tracker on Google Sheets

An offline-first PWA (vanilla JS, no framework, no server) that reads and writes your
`Daily Expense & Cashflow Tracker` Google Sheet directly from the browser.

```
cashflow/
├── index.html          app shell + bottom nav
├── styles.css          hand-written CSS (~9 KB), light + dark mode
├── manifest.json       PWA install metadata
├── sw.js               service worker: offline app shell
├── icons/              icon.svg, icon-192.png, icon-512.png
└── js/
    ├── app.js          UI: Quick-Add, Dashboard, Ledger, Setup
    ├── sheets-api.js   Google sign-in (GIS token flow) + Sheets REST v4 sync
    ├── store.js        localStorage cache + offline outbox queue
    ├── ledger.js       schema, split maths, balances, budgets (pure functions)
    ├── parser.js       quick-entry parser ("52 rapido sbi upi")
    └── charts.js       tiny SVG/CSS charts
```

The whole app is about 90 KB (icons included). It uses no npm, no build step, and no paid services.

---

## 1. Host it (free, 2 minutes)

Google sign-in and offline install both need an `https://` address (or `localhost`).

**Option A: GitHub Pages (recommended, works on your phone)**
1. Create a **public** repo on GitHub, for example `cashflow`. Upload the *contents* of this folder to the repo root.
   No secrets live in the code. Your Client ID and Sheet ID are typed into the app and stay on your device.
2. In the repo, go to **Settings → Pages → Build and deployment**. Set **Source: Deploy from a branch**, **Branch: `main` / root**, then Save.
3. After about a minute the app is live at `https://YOUR-USERNAME.github.io/cashflow/`.
   Your **origin** is `https://YOUR-USERNAME.github.io` (no path). You need it in step 2.

**Option B: on your computer only**
```bash
cd cashflow
python3 -m http.server 8080      # then open http://localhost:8080
```

## 2. Create the Google OAuth Client ID (about 3 minutes, ₹0)

1. Open <https://console.cloud.google.com/> and create a project (top bar → project picker → **New project**). Name it `Cashflow`.
2. Go to **APIs & Services → Library**, search for **Google Sheets API**, and click **Enable**.
3. Go to **Google Auth Platform** (also listed as **APIs & Services → OAuth consent screen**) and click **Get started**:
   - App name `Cashflow`, plus your email as the support email.
   - Audience: **External**.
   - Contact email: your email. Agree, then click **Create**.
4. Under **Audience → Test users**, click **Add users** and add your own Gmail address.
   Leave the app in **Testing**. You don't need verification, because you are the only user.
5. Under **Clients → Create client**:
   - Application type: **Web application**
   - **Authorized JavaScript origins**: add `https://YOUR-USERNAME.github.io` and/or `http://localhost:8080`
   - Leave the redirect URIs empty, then click **Create**.
6. Copy the **Client ID** (`1234567890-abc….apps.googleusercontent.com`).
   This is a public identifier, not a secret.

## 3. Connect your sheet

1. Open your `Daily Expense & Cashflow Tracker` sheet. Its URL looks like
   `https://docs.google.com/spreadsheets/d/`**`1AbC…xyz`**`/edit`. The bold part is the Sheet ID.
2. In the app, open **Setup**, paste the Client ID and the Sheet ID (pasting the whole URL also works), and tap **Connect Google & sync**.
3. Choose your Google account. Because the app is in Testing, Google warns *"Google hasn't verified this app"*. Click **Continue**, then allow access to Sheets.
4. On your phone, use Chrome's menu and choose **Add to Home screen / Install app**.

Permission used: `https://www.googleapis.com/auth/spreadsheets`. The `drive.file` scope is not requested,
because on its own it can only open files the app created or picked, so it can't open your existing sheet.

**Sign-in lasts 1 hour** (a browser-only Google limit, since there is no server to hold a refresh token). After that, the next
**Save** or a tap on the sync pill renews it with a quick popup. Entries are never lost: they wait in the offline queue.

## 4. What the app expects in your sheet

The tab names must match exactly: `Transactions`, `Settings`, `Recurring_Bills`. Any other tab (for example a
Dashboard tab) is ignored. To change the names, edit `TABS` at the top of `js/sheets-api.js`.

**Transactions:** the app finds the header row containing `Txn ID` (within the first 10 rows) and maps
the 20 columns **by header name**, so the column order can differ. Formula columns are detected and never overwritten:
- An `ARRAYFORMULA` column is left alone completely.
- A per-row formula column (for example `Month-Year = TEXT(B5,"yyyy-mm")`) is copied down to new rows with the formula.
- `Running Net Balance` and `Running Cash in Hand` are recalculated over the whole ledger and written back
  after every sync (unless they are formulas).

Rows written by the app use real dates and times, so your sheet formulas and pivots keep working. `Month-Year` is stored as text (`2026-12`).

**Settings:** works with either layout:
- Side-by-side columns with headers in one row: `Transaction Types | Accounts & Wallets | Payment Modes | Expense Categories | Monthly Budget (₹) | Income Categories | Split Statuses | Necessity Tags`
- Stacked sections in one column: a header, its items, a blank row, the next header.

`Monthly Budget (₹)` must sit beside `Expense Categories` on the same header row. When you add items from the app
(Setup → Add to Settings, or **＋ New category…** in the category dropdown), they are appended under the right header.

**Recurring_Bills:** a header row with columns like `Bill Name | Due Day | Expected Amount (₹) | Account | Auto-Debit | Category | Payment Mode`.
Columns are matched loosely by name. A bill shows as paid this month once a transaction whose description starts with the bill name exists.

## 5. Using it

**Quick-Add** (the home screen). Type a line in the ⚡ bar and press Enter to fill the form, then press Enter again to save:

| You type | Result |
|---|---|
| `52 rapido sbi upi` | Expense ₹52 · SBI · UPI · Transport · "Rapido" |
| `360 gas cash split 3` | ₹360 · Cash · Pending Split (Flat) ÷3 → my share ₹120, receivable ₹240 |
| `1200 dinner with sibam split 2 kotak` | Pending Recovery (Friend) · Sibam owes ₹600 |
| `500 lent for sibam cash` | Lent / Split Receivable · ₹500 receivable |
| `2000 atm sbi` | Self Transfer SBI → Cash in Hand |
| `50000 salary federal neft` | Income · Federal Bank · Salary |
| `99 netflix cc` · `40 tea lite` · `1.5k amazon kotak` | Credit Card / UPI Lite / ₹1,500 |

On desktop you can type digits straight into the amount field.

**Balance rules.** Money leaves `From Account` if it is one of your accounts and arrives in `To Account` if it is one of yours.
- Net Liquid Balance is the sum of all your accounts. A credit card shows as a negative (owed) balance.
- Total Bank & UPI is every account except Cash and Credit Card.
- Spending and budgets count **My Share** only, so split items don't inflate your spending.

**Dashboard.** Use **Settle / Received** to log a `Loan Repayment Received` credit and mark the original row
`Settled`. If you receive less than the full amount, the row becomes `Partially Settled` with the remainder.
Use **Mark Paid** on a bill to log it, optionally split with flatmates.

**Ledger.** Search and filter your transactions. Tap one to edit or delete it; the change is applied to that exact row in the sheet.
⬇ CSV / ⬇ JSON downloads a full backup.

**Sync.** The pill at the top shows the status (✓ synced / ⏳ pending / ⚡ offline / 🔑 connect). It syncs automatically
after saving, when you come back online, when you reopen the app, and every 5 minutes.

## 6. Updating the app
After changing any file, bump `VERSION` in `sw.js` (for example `cashflow-v2`) so installed copies pick up the update.

## Troubleshooting
- **`Error 400: origin_mismatch` / `invalid_client`**: the address in your browser must exactly match an Authorized JavaScript origin, with no trailing slash and no path.
- **`Error 403: access_denied`**: add your Gmail under Audience → **Test users**.
- **`Requested entity was not found`**: wrong Sheet ID, or the sheet belongs to a different Google account.
- **`Tab "Transactions" not found`**: rename the tab, or edit `TABS` in `js/sheets-api.js`.
- **The popup doesn't open**: tap the sync pill (browsers only allow popups straight after a tap).
