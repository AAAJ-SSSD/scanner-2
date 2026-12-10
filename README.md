# Staff scanner (camera works on phones)

Phones block the camera inside Google Apps Script pages, so the staff scanner runs as its own
small page. It talks to your Apps Script, so tickets, PIN and single-use checks are unchanged.

## 1. Update Apps Script
Replace `Code.gs` with the new one → Deploy → Manage deployments → Edit → New version → Deploy.
(The link stays the same.)

## 2. Put your link in the scanner
Open `index.html`, find this line near the top and paste your `/exec` link:

    const API_URL = 'PASTE_YOUR_EXEC_LINK_HERE';

## 3. Publish it free on GitHub Pages
1. github.com → **New repository** → name `jwa-scanner` → **Public** → Create.
   (Public is fine: the page holds no secrets. Every action needs the staff PIN.)
2. **Add file → Upload files** → drop `index.html`, `event_logo.jpg`, `school_logo.png` → Commit.
3. **Settings → Pages** → Source: **Deploy from a branch** → Branch **main** / **(root)** → Save.
4. After 1–2 minutes your scanner is at `https://YOUR-USERNAME.github.io/jwa-scanner/`
5. Optional: WordPress → Tools → Redirection → `/scan` → that link (302), so staff open **jwa.edu.sa/scan**.

## 4. On each staff phone
Open the link in **Safari (iPhone) or Chrome (Android)** → enter PIN and door name → **Allow** camera.
Tip: Share → **Add to Home Screen** so it opens like an app.

- **Scan → check → Admit.** Scanning only shows the guest; nothing is saved until staff tap **Admit**.
  Green = valid, orange = other night (ask the supervisor), red = already used / not a ticket (no Admit button).
- **Search booking**: find by booking ID (ORD-…) or ticket ID and admit each person, if a guest's phone is dead.
- **Nights**: checked-in count for both nights, adults and kids. The top card shows today's count.
