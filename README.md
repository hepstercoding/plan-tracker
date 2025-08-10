
# 3‑Month Training Plan Tracker (Mobile Web App)

A single‑file, offline‑capable tracker for a 12‑week training plan (core for climbing, running, flexibility).
- Works on iPhone/iPad and desktop.
- Saves progress locally in your browser (localStorage).
- Add to Home Screen on iOS for an app‑like feel.

## Quick start (GitHub Pages)
1. Create a new repository named, for example, **plan-tracker**.
2. Upload these files: `index.html` and `.nojekyll` (drag & drop into the repo).
3. Go to **Settings ▸ Pages** and set:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` (or `master`) and **Folder**: `/ (root)`
4. Click **Save**. Wait ~1 minute.
5. Your app will be live at `https://<your-username>.github.io/<repo-name>/`

## Using the app
- Set your **start date** to generate the 12‑week plan.
- Use **Today** to mark sessions **planned/done/skipped** and add notes.
- Progress is saved on the device (won't sync across devices).

## Customize
- Open `index.html` and edit the exercise lists or weekly pattern:
  - `CORE`, `FLEX`, `RUN` objects hold the exercise text by month.
  - `WEEK_PATTERN` defines the weekly rotation.
