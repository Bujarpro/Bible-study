# 📖 Bible Study Notes

A local, offline-first, and installable web app (PWA) for taking notes on Bible chapters, tracking your progress, and maintaining a **daily study streak**.

---

## ✨ Key Features

* **All 66 books and chapters** with quick navigation, per-book completion counters (e.g. `Genesis · 3/50`), and a global progress bar.
* **Structured notes per chapter:** key verse, personal notes, takeaway/summary, and **quick tags** (`Prophecy`, `Person`, `Question`, `Doctrine`, `Promise`, plus custom tags).
* **Daily streak:** tracks consecutive days with saved notes and stores your personal best (calculated using your local time zone).
* **Search & filters:** search by book, verse, tag, or inside your notes; filter by chapters with notes or by the active tag.
* **Auto-save & JSON Backup:** all data is stored locally in your browser (`localStorage`), with **Export JSON** and **Import JSON** buttons (merge or replace, including your streak).
* **Export & Print:** copy a chapter as Markdown, download a `.md` file, or print in a clean layout.
* **PWA (Progressive Web App) support:** installable on desktop, Android, and iPhone with offline caching (`manifest.json` and `sw.js`).

---

## 🚀 How to Use / Install

Open the GitHub Pages link for this repository (once live):
`https://bujarpro.github.io/Bible-study/`

* **Desktop (Chrome / Edge):** click **Install app** in the top bar or use the install icon in the address bar (`⋮` → *Install page as app*).
* **Android (Chrome):** tap `⋮` → *Install app* or *Add to Home screen*.
* **iPhone / iPad (Safari):** tap *Share* → *Add to Home Screen*.

> **Tip:** because your data stays stored locally in your browser, use **Export JSON** regularly to keep a backup of your notes and streak.

---

## 📁 Repository Structure

* `index.html` — The entire application (UI, logic, local storage, and streak tracking).
* `manifest.json` — PWA configuration (name, icons, and colors).
* `sw.js` — Service Worker for offline caching.

---

## ⚖️ Notes & Disclaimer

This project is a **free, personal tool** created for Bible study and note organization. All data stays strictly on the user's device and is never sent to external servers.

The author assumes no responsibility or liability for the use of this application, any potential data loss, or any content entered by users. Users are expected to comply with applicable laws and copyright regulations (e.g., avoiding the unauthorized distribution of copyrighted Bible translations).
