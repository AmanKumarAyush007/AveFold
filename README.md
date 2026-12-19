# AveFold Personal Profile Card

A responsive profile card for John Cena, a software engineer. It includes a short introduction, a JC initials avatar, skills in JavaScript, Python, and SQL, and a contact link for `john.cena@gmail.com`.

## Features

- Responsive single-card layout with a teal gradient and wrapping skill badges.
- Light and dark themes that follow the system preference until the visitor chooses a theme. The choice persists through `localStorage` when available.
- Clickable email address and a **Copy Email** button. A status message confirms success for three seconds or explains how to copy manually if clipboard access fails.
- Keyboard-operable controls with visible focus indicators, reduced-motion support, and a status region for copy feedback.
- A matching JC favicon loaded from a relative path.

## Technologies

Semantic HTML, CSS, and vanilla JavaScript are contained in `index.html`. The favicon is stored in `favicon.ico`. The page requires no build step, packages, or external services.

## Run locally

Open `index.html` directly in a browser. Clipboard and storage behavior for local files varies by browser. For consistent testing, serve the project from localhost.

With Python 3 installed, open a terminal in the project folder and run:

```sh
python -m http.server 5500
```

Visit [the local page](http://localhost:5500/). For GitHub Pages, publish `index.html` and `favicon.ico` together in the configured publishing directory.

## Test in a browser

1. Open the page and verify the name, role, introduction, initials, three skill badges, and email address.
2. In a fresh browser profile or after clearing the site's stored data, check that the page starts in the system theme. Toggle the theme, refresh, and reopen the page in the same profile. Repeat for the other theme. If storage is blocked, confirm switching still works during the visit.
3. Click **Copy Email** and paste into a text field. Confirm the exact address and check that the confirmation clears after about three seconds. If clipboard access is blocked, check for either successful fallback copying or a message explaining how to copy manually.
4. In responsive design mode, check both themes at 320, 375, 768, 1024, and 1440 CSS pixels. Look for clipping, overlap, or horizontal scrolling. Also check the skill badges at a narrow width with enlarged text.
5. Use Tab and Shift+Tab to move between the theme toggle, email link, and copy button. Verify visible focus and use Enter or Space to activate the buttons. With a screen reader, check that copy feedback is announced without moving focus.
6. Open DevTools and reload. In Network, verify the favicon loads successfully from the same directory as the page and appears in the tab. In Console, check for errors after reloading, switching themes, and copying the email. Repeat on the published GitHub Pages URL if you deploy it.
