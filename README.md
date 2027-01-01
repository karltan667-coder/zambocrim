# Employee Records & Milestones

A lightweight, iPad-installable web app for tracking employee birthdays and 5-year service milestones across **Dipolog**, **Ipil**, **Liloy**, and **Dapitan** branches.

## Features
- Live tear-off calendar icon that expands to pick any date, synced automatically to your device clock
- Excel-like employee table sorted A–Z by **Surname**
- Add/edit employees with **Surname**, **Given Name**, **Middle Name**, **Branch**, **Birthdate**, and **Starting Date of Work**
- **1-month prior** alerts and playable alarm chime for upcoming birthdays and 5-year service milestones
- Selective **Import Excel** (`.xlsx`, `.xls`, `.csv`) that only reads needed columns and ignores unrelated ones
- **Export CSV** backup

## Deploy to GitHub Pages
1. Create a new repository on [GitHub](https://github.com/new) (e.g., `employee-milestones`).
2. Click **Add file → Upload files** and drag all files inside this ZIP (`index.html`, `manifest.json`, `icon.svg`, `sw.js`, `README.md`) into the repository.
3. Click **Commit changes**.
4. Go to **Settings → Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**, choose **`main`** and **`/ (root)`**, then click **Save**.
6. Wait about 1–2 minutes and open your live `https://<username>.github.io/<repo-name>/` link.

## Install on iPad
1. Open your GitHub Pages link in **Safari** on your iPad.
2. Tap the **Share** icon (square with upward arrow).
3. Tap **Add to Home Screen → Add**.

> **Note:** Employee records are stored locally in your browser's storage on each device. Use **Export CSV** regularly for backups.
