# AveFold Personal Profile Card

A responsive profile card for John Cena, a software engineer. It includes a short introduction, a JC initials avatar, skills in JavaScript, Python, and SQL, and a contact link for `john.cena@gmail.com`.

## Features

- Reference-inspired navy card with a centered initials avatar, teal accents, a two-column action grid, and a matching light theme.
- **Light**, **Dark**, and **System** theme choices. System mode follows device theme changes live. Choices are saved in browser storage when available.
- **Share Profile** uses the native share sheet when supported and falls back to copying the URL. If clipboard access fails, the URL is available in a manual-copy field.
- **Save Contact** downloads a [vCard 3.0](https://www.rfc-editor.org/rfc/rfc2426) with the displayed name, role, and email.
- Clickable email address, **Copy Email**, an availability badge, and configurable GitHub and LinkedIn links.
- Keyboard-operable controls with visible focus, reduced-motion support, and live success and error messages.
- A matching JC favicon loaded from a relative path.

## Technologies

Semantic HTML, CSS, and vanilla JavaScript are contained in `index.html`. The favicon is stored in `favicon.ico`. The page requires no build step, packages, or external services.

## Run locally

Open `index.html` to view the card directly. To test copying, sharing, and theme storage, serve the project over HTTP. With Python 3 installed, run this command from the project root:

```sh
python -m http.server 5500 --bind 127.0.0.1
```

Open `127.0.0.1:5500` in your browser. The local address is only for testing. Share Profile uses the current page address unless a public URL is configured.

## Configure the profile

- The card currently shows **Available**. Edit the availability badge in `index.html` when your status changes.
- Set `data-github-url` and `data-linkedin-url` on the opening `<main>` tag to your actual HTTPS profile URLs. Use a GitHub user profile and a LinkedIn `/in/` profile. Empty or malformed values leave the respective links hidden.
- Optionally set `data-public-url` to your published HTTPS URL. Otherwise sharing uses the current page address with query parameters and fragments removed. A page opened as a local file needs a configured public URL to share a link.
- The profile and email address are public when deployed. Publishing the card also makes those details available in the downloadable vCard.

## Deploy on Vercel

1. Commit and push the final project files, then import the repository into Vercel.
2. Choose **Other** as the Framework Preset. Use the repository root as the Root Directory, where `index.html` and `favicon.ico` are located.
3. Enable the Build Command override and leave it empty. Leave Output Directory at its default for this project, or set it to `.` if an existing override points elsewhere. The site needs no packages or environment variables. [Vercel static deployment settings](https://vercel.com/docs/builds/configure-a-build#skip-build-step)
4. Deploy and open the assigned HTTPS URL. Confirm the favicon appears, verify that Share Profile uses the intended public URL, and download the vCard.

## Actual testing results

| Check | Result |
| --- | --- |
| Production file review | The root contains `index.html`, `favicon.ico`, and this README. The page uses a relative favicon path and contains no hardcoded local server URLs. No credentials were found in the reviewed deployment files. |
| Final Chrome HTTPS smoke test | Passed at 320 px and 1440 px on a local static server. The favicon returned HTTP 200 and decoded at the root and under a subdirectory. Theme persistence, Copy Email, share-link fallback, and vCard download passed with no console errors. |
| Full Chrome browser QA | Passed at 320, 375, 390, 768, 1024, 1440, and 1920 CSS px. Verified live system theme changes, keyboard navigation, the accessibility tree and live regions, the email link target, and vCard contents. Native sharing success, cancellation, and errors were simulated. |

## Known limitations

- A live Vercel deployment, other browsers, physical device share sheets, spoken screen-reader announcements, email-client handoff, and contact-app import have not been verified.
- GitHub and LinkedIn links stay hidden until real profile URLs are configured.
- Clipboard and native sharing support depend on browser permissions and platform support. The page offers manual copying if automatic copying fails.

## Test in a browser

1. Open the page and verify the name, role, introduction, initials, three skill badges, and email address.
2. Select each theme and refresh to confirm it persists. While in System mode, switch the device theme and verify that the page follows it. Repeat in a fixed mode and verify that the page keeps its selected theme.
3. Copy the email and paste it into a text field. Test sharing with a native share sheet and with the copy-link fallback. If copying is blocked, verify that the link field is usable and the email address remains selectable.
4. Download the vCard and open it in your contacts app to check the name, role, and email. If social links are configured, verify each destination.
5. Check layouts at 320, 375, 390, 768, 1024, 1440, and 1920 CSS pixels. Use Tab and Shift+Tab to navigate, arrow keys to move between the theme choices, and Enter or Space to activate the action buttons. With a screen reader, verify that feedback is announced.
6. Check DevTools for console errors and confirm that the favicon loads. Repeat on the deployed HTTPS URL.
