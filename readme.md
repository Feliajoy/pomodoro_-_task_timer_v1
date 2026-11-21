# Pomodoro & Task Timer

A sleek, privacy-first **Pomodoro & Task Timer** built with vanilla HTML, CSS (Tailwind CSS), and JavaScript in a single self-contained `index.html` file. Designed for distraction-free deep work, it combines a customizable focus countdown and synthesized Web Audio alerts with an integrated to-do checklist, editable session logs, and multi-user local profiles—requiring zero backend, accounts, or build steps.

---

## Features

### Focus Countdown & Audio Alerts
- **Customizable Intervals:** Configure durations for **Focus**, **Short Break**, **Long Break**, and **Long Break Interval** per profile.
- **Drift-Free Timing:** Uses timestamp deltas (`Date.now()`) and `visibilitychange` syncing to remain accurate even when browser tabs are throttled in the background.
- **Visual Progress:** Features an obsidian-and-purple dark UI with an animated circular SVG progress ring, cycle indicator dots, and live countdown updates in the browser tab title.
- **Web Audio API Synthesizer:** Plays built-in alerts (**Soft Chime**, **Zen Bell**, **Digital Pulse**, or **Muted**) with adjustable volume and a **Test Alert** preview—no external audio files required.
- **Optional Automation & Notifications:** Toggle auto-start breaks, auto-start focus sessions, and desktop browser notifications.

### Local-Only Multi-User Profiles
- **First-Visit Onboarding:** Prompts new visitors to create a profile with a display name, emoji avatar, optional focus tagline, and daily session goal.
- **Isolated Workspaces:** Switch between multiple local profiles on the same device. Each profile maintains its own separate timer settings, to-do checklist, daily goal progress, and session history.
- **100% Client-Side Privacy:** All data stays exclusively in your browser's `localStorage` with no external servers or tracking.

### Integrated To-Do Checklist & Session Logs
- **Task Linking:** Create tasks with priority levels (`High`, `Medium`, `Low`) and estimated Pomodoro counts (`1–8`). Click any task card to lock it in as your **Active Focus Task**—completed focus sessions automatically increment its Pomodoro counter.
- **Checklist Filters:** Filter tasks by `All`, `Active`, or `Completed`, and clear finished tasks in one click.
- **Editable Session Logs:** Automatically logs completed focus and break sessions with timestamps, duration, and linked tasks. Add inline reflection notes directly on any entry or export your log history as a **CSV** file.

### Desktop Backup & Restore
- **Export Backup (`.json`):** Download a complete snapshot of all profiles, settings, tasks, and session logs directly to your desktop.
- **Import Backup (`.json`):** Restore your entire workspace anytime—especially useful before clearing your browser cache or switching devices.

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Space` | Start / Pause the timer |
| `R` | Reset the current timer phase |
| `Esc` | Close the currently open modal |

*(Shortcuts automatically pause while typing inside input fields or modals.)*

---

## Tech Stack & Structure

- **HTML5 & Vanilla JavaScript (ES6+):** Zero frameworks, zero external runtime dependencies, and zero build tooling.
- **Tailwind CSS (CDN):** Utility-first responsive dark-mode layout with `Inter` (tabular countdown numerals) and `Plus Jakarta Sans` typography.
- **Web APIs:** `localStorage`, `Web Audio API`, `Notification API`, and `FileReader` / `Blob` downloads.

```text
.
├── index.html   # Complete self-contained web application
└── README.md    # Project documentation
```

---

## Running Locally

Because the app is completely static, no package installation or build step is needed:

1. Clone or download this repository.
2. Double-click `index.html` to open it directly in any modern browser—or serve it locally using any static server (e.g., VS Code Live Server or `npx serve .`).

---

## Deploying on Render (Static Site)

You can host this app for free over HTTPS on [Render](https://render.com/):

1. Push `index.html` (and this `README.md`) to a **GitHub** or **GitLab** repository.
2. Sign in to **Render** and select **New +** → **Static Site**.
3. Connect your repository.
4. Configure the deployment settings:
   - **Build Command:** *(leave blank)*
   - **Publish Directory:** `.`
5. Click **Create Static Site**. Render will automatically deploy your site and serve `index.html`.

---

## Data Storage & Privacy Note

All profiles, settings, tasks, and session logs are stored locally in your browser's `localStorage` under namespaced keys (`pomo_app_profiles_v1` and `pomo_profile_<id>_*`). Clearing your browser cache or site data will erase stored profiles unless you save a backup file to your computer via the in-app **Backup → Export Backup (.json)** option.