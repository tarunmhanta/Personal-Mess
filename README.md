# 🍱 DabbaHisab — Home Tiffin & Mess Manager

**DabbaHisab** is a lightweight, mobile-first, single-file web application designed for home-level tiffin and mess providers to track daily deliveries, payments, subscriptions, installments, and pending balances (*udhaar*) without any clutter.

---

## ✨ Key Features

- **Two Customer Modes:**
  - **Daily (*Rozana*) Customers:** Independent, thumb-friendly **Dabba Diya** and **Paise Mile** toggles for each date. Missed daily payments automatically roll into a running **Udhaar Due** balance with a **+ Settle Udhaar** option.
  - **Subscription Customers (Weekly / Monthly / Custom):** Tracks both **Dabbas Used** (e.g., `11 / 30`) and **Installment Payments** (e.g., `₹1,500 / ₹2,200`) with visual progress bars, **+ Add ₹** installment logging, and **Renew Plan** support (with automatic carry-forward of any unpaid dues).
- **Date Navigation:** Switch to *Yesterday* or any previous/upcoming date to mark forgotten deliveries or payments.
- **1-Tap WhatsApp Hisab:** Generate and send formatted balance & delivery summaries directly via WhatsApp.
- **Google Sheets Cloud Sync (Low-API-Call Engine):**
  - **0ms Local Cache (`localStorage`):** Every tap updates the UI immediately and works 100% offline.
  - **4-Second Debounced Batching:** Waits 4 seconds after your last tap (or flushes automatically when you minimize/leave the app) so rapid or accidental double-taps trigger only **1 single API call**.
  - **Readable Sheet View:** Automatically updates a human-readable `Customers_View` tab in your Google Sheet alongside the JSON database tab (`DabbaHisabDB`).
- **JSON Backup & Restore:** Download or restore full `.json` backups anytime.

---

## 🚀 Quick Deployment (GitHub Pages or Vercel)

Because the entire app lives in a single `index.html` file with zero build steps:

### Option A: GitHub Pages
1. Create a new GitHub repository and upload `index.html` (and this `README.md`).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch** → choose `main` and `/ (root)` → click **Save**.
4. Open your live `https://<username>.github.io/<repo-name>/` URL on your phone and tap **Add to Home Screen**.

### Option B: Vercel
1. Import your GitHub repository into [Vercel](https://vercel.com) (or drag-and-drop the folder via Vercel CLI).
2. Leave all build settings as default and click **Deploy**.

---

## 📊 Google Sheets Database Setup (1 Minute)

1. Open [Google Sheets](https://sheets.google.com) and create a new blank spreadsheet (e.g., `DabbaHisab DB`).
2. In the top menu, click **Extensions → Apps Script**.
3. Delete any existing code in `Code.gs` and paste the script below:

```javascript
function doGet(e) {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var sheet = ss.getSheetByName('DabbaHisabDB') || ss.insertSheet('DabbaHisabDB');
  var raw = sheet.getRange('A1').getValue();
  var payload = raw ? raw : JSON.stringify({ customers: [], updatedAt: null });
  return ContentService.createTextOutput(payload).setMimeType(ContentService.MimeType.JSON);
}

function doPost(e) {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var sheet = ss.getSheetByName('DabbaHisabDB') || ss.insertSheet('DabbaHisabDB');
  var body = e.postData && e.postData.contents ? e.postData.contents : '{}';
  var parsed = JSON.parse(body);
  sheet.getRange('A1').setValue(JSON.stringify(parsed));
  sheet.getRange('B1').setValue('Last Synced: ' + new Date().toLocaleString());
  updateReadableSummarySheet(ss, parsed.customers || []);
  return ContentService.createTextOutput(JSON.stringify({ ok: true, count: (parsed.customers || []).length }))
    .setMimeType(ContentService.MimeType.JSON);
}

function updateReadableSummarySheet(ss, customers) {
  var view = ss.getSheetByName('Customers_View') || ss.insertSheet('Customers_View');
  view.clearContents();
  view.appendRow(['Name', 'Type', 'Phone', 'Note', 'Dabbas Taken', 'Total Paid (Rs)', 'Pending Due (Rs)']);
  customers.forEach(function(c) {
    var deliveries = c.deliveries || {};
    var count = Object.keys(deliveries).filter(function(k) { return deliveries[k] && deliveries[k].delivered; }).length;
    var paid = (c.payments || []).reduce(function(s, p) { return s + Number(p.amount || 0); }, 0);
    var billed = c.type === 'daily'
      ? Object.keys(deliveries).reduce(function(s, k) { return s + (deliveries[k] && deliveries[k].delivered ? Number(deliveries[k].rate || c.rate || 0) : 0); }, 0)
      : Number((c.subPlan && c.subPlan.totalAmount) || 0);
    var due = Math.max(0, billed - paid);
    view.appendRow([c.name, c.type, c.phone || '', c.note || '', count, paid, due]);
  });
}
```

4. Click **Deploy → New deployment**.
5. Click the gear icon next to *Select type* and choose **Web app**.
6. Set **Execute as** to `Me` and **Who has access** to `Anyone`, then click **Deploy**.
7. Authorize permissions when prompted, copy the **Web app URL** (`https://script.google.com/macros/s/.../exec`), open **DabbaHisab → Sheet & Backup**, paste the URL, and tap **Save & Test**.

---

## 🛠️ Tech Stack

- **Frontend:** Vanilla HTML5, Tailwind CSS (CDN), Vanilla JavaScript (ES6+)
- **Local Storage:** Browser `localStorage` with `.json` export/import
- **Cloud Database:** Google Sheets + Google Apps Script Web App (`doGet` / `doPost` with `sendBeacon` background flush)
