# TermBurn — UK Student Budget & Runway Dashboard

A single-file, zero-dependency **HTML5** budget and cash-runway dashboard built for UK university students.

Most budgeting apps assume a steady monthly paycheck. UK students live on term-drop funding (such as Student Finance England instalments or SAAS monthly payments), big rent cliffs, and tight safety buffers. **TermBurn** turns those numbers into a clean, responsive Bento dashboard showing how much you can safely spend **daily, weekly, and monthly**—all inside your browser with zero backend and zero exposed API keys.

---

## Key Features

- **5-Page Bento Grid Dashboard**
  - **Overview:** Money Left Right Now, segmented Budget Health gauge (`SAFE` / `TIGHT` / `DEFICIT`), Daily / Weekly / Monthly allowances, interactive Balance Runway chart, Top Spend donut, and Recent Activity.
  - **Stats:** Daily, Weekly, and Monthly bar charts vs. your allowance threshold, Variable vs. Include Fixed toggle, interactive Category Split donut, and Weekday vs. Weekend habit snapshot.
  - **Activity:** Searchable, filterable, date-grouped ledger with one-tap Edit/Delete and a 5-second Undo toast.
  - **Plan:** Edit your Term Start/End dates, Bank Balance, Safety Buffer, Scheduled Income Drops, Fixed Committed Bills, Category Targets, and test scenarios in the **What-If Simulator**.
  - **Settings:** Quick presets (England · SFE Demo, Scotland · SAAS Demo, Start Blank), Light Bento / Dark Mode toggle, Currency selector (`GBP` / `EUR` / `USD`), Privacy Blur toggle, and Data Vault.
- **Exact Baseline Allowance Math:** Uses UTC-noon integer date math (no DST off-by-one bugs) and calculates baseline limits from the start of the day/week/month so your limit doesn't shrink awkwardly every time you buy a coffee.
- **One-Click Share to AI (`Share to AI ▾`):** Generate structured **Daily**, **Weekly**, **Monthly**, **Term Runway**, or **Full Data** Markdown reports (with optional `£ → %` anonymisation and a live URL-length safety meter) for **ChatGPT**, **Claude**, **Gemini**, **Grok**, **Cursor**, **Perplexity**, clipboard copy, or `.md` download.
- **100% Client-Side & Private:** All data stays in your browser (`localStorage` key `termburn_v3`). Export/Import JSON backups or CSV ledgers anytime.
- **Responsive Navigation:** Clean top menu bar on desktop (`>= 900px`) and a slide-over burger menu drawer on mobile.

---

## Quick Start (Run Locally)

1. Download **`termburn.html`** (or rename it to **`index.html`**).
2. Double-click the file to open it in any modern browser (Chrome, Edge, Safari, Firefox).
3. No build step, no `npm install`, no server, and no API keys required.

---

## Deploy with GitHub Pages

1. Create a new public repository on GitHub (e.g. `termburn`).
2. Rename `termburn.html` to **`index.html`** and upload it to the **root** of the repository along with this `README.md`.
3. In your repository, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
5. Select **`main`** and **`/ (root)`**, then click **Save**.
6. Wait 1–3 minutes for deployment to finish, then visit your live site link shown at the top of the **Pages** settings screen (`https://<your-username>.github.io/termburn/`).

---

## Data & Privacy

- **Local-First Storage:** Transactions, budgets, and preferences are stored only in your browser's `localStorage`. Nothing is sent to an external server unless you explicitly click a **Share to AI** provider.
- **Privacy Blur (`£`):** Toggle the eye icon (or enable it by default in **Settings**) to blur monetary figures while screen-sharing or recording demos.
- **Illustrative Presets:** The built-in *England · SFE* and *Scotland · SAAS* presets use sample placeholder figures so you can explore the charts immediately. Replace them with your own numbers on the **Plan** page or choose **Settings → Start Blank**.
- **Optional Firebase Config:** **Settings → Storage & Optional Sync** lets power users save a personal Firebase web config JSON locally if they want to extend the app with cloud sync.

---

## Contributing

Contributions, bug reports, and UI improvements are welcome! Since the entire app lives in a single self-contained HTML file (`index.html`), feel free to fork the repository, make your changes, and open a Pull Request.

---

## License

This project is open source and available under the **MIT License**.