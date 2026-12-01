# MAE 102 — Group Payment Tracker (50 DH)

A lightweight, mobile-first static web app for tracking the **50 DH per person** collection for **MAE 102 — Moniteur Auto-École, OFPPT Tanger (2026–2027)**. Built with zero dependencies so it runs directly on **GitHub Pages**.

## Project Files

- `index.html` — **Public Read-Only View** for classmates (summary cards, progress bar, search, `All / Paid / Unpaid` filters, auto-refresh).
- `admin.html` — **Admin Management View** protected by a PIN gate (`ADMIN_PIN`), interactive tap-to-toggle rows, live `+Collected` / `-Remaining` calculations, status delta banner, and **Clear All** reset.
- `README.md` — Setup guide for JSONBin.io cloud sync and GitHub Pages hosting.

---

## Mode 1: Local Fallback (Works Immediately)

If `BIN_ID` and `API_KEY` are left empty (`""`), both pages automatically use `localStorage`:
- Changes made in `admin.html` sync instantaneously to `index.html` in the same browser (including across tabs via the `storage` event).
- Great for single-device tracking or testing before setting up cloud sync.

---

## Mode 2: Free Live Cloud Sync via JSONBin.io

To make updates from your phone appear live on everyone else's phones:

1. Create a free account at **[jsonbin.io](https://jsonbin.io/)**.
2. Click **Create Bin** and paste this initial JSON:
   ```json
   {
     "paid": {}
   }
   ```
   - You can set the Bin to **Public** (so `index.html` can read it without exposing an API key) or **Private**.
3. Copy your **Bin ID** from the Bin URL / header (e.g. `674d...`).
4. Go to **API Keys** in your JSONBin.io dashboard and copy your **X-Master-Key** (or create a read+write **Access Key**).
5. Open `index.html` and `admin.html` and update `CONFIG` at the top of `<script>`:
   - In **`index.html`**:
     ```js
     const CONFIG = {
       BIN_ID: "YOUR_BIN_ID_HERE",
       API_KEY: "", // Leave empty if the Bin is Public; paste Master/Access Key if Private
       FEE: 50,
       POLL_INTERVAL_MS: 8000,
       STORAGE_KEY: "mae102_payments_v1"
     };
     ```
   - In **`admin.html`**:
     ```js
     const CONFIG = {
       BIN_ID: "YOUR_BIN_ID_HERE",
       API_KEY: "YOUR_X_MASTER_KEY_HERE",
       FEE: 50,
       ADMIN_PIN: "1234", // Change this to your own PIN
       STORAGE_KEY: "mae102_payments_v1",
       SESSION_KEY: "mae102_admin_unlocked"
     };
     ```

> **Note on static site keys:** Because GitHub Pages serves static HTML/JS, `ADMIN_PIN` and `API_KEY` in `admin.html` live in client-side code. Use a dedicated JSONBin.io account/bin only for this class collection and change `ADMIN_PIN` from `"1234"`.

---

## Editing the Student List

The 21 students from `Groupe : MAE102 2026-2027` are stored in the `STUDENTS` array in both `index.html` and `admin.html`. Because payments are stored by student name, you can add or reorder names in `STUDENTS` without breaking existing payment records.

---

## Deploy to GitHub Pages

1. Open a terminal inside the `mae102-payment-tracker` folder:
   ```bash
   git init
   git add index.html admin.html README.md
   git commit -m "Add MAE 102 payment tracker"
   git branch -M main
   git remote add origin https://github.com/<YOUR_USERNAME>/<YOUR_REPO_NAME>.git
   git push -u origin main
   ```
2. On GitHub, open your repository **Settings → Pages**.
3. Under **Build and deployment**:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` / `/ (root)`
   - Click **Save**.
4. Wait ~1 minute, then share your public URL:
   - **Classmates (Read-Only):** `https://<YOUR_USERNAME>.github.io/<YOUR_REPO_NAME>/`
   - **Admin Page (You):** `https://<YOUR_USERNAME>.github.io/<YOUR_REPO_NAME>/admin.html`
