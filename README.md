# EasyAccess — Local Accessibility Website

A bilingual Arabic/English responsive website that runs entirely on your computer. No Vercel, hosting, API, cloud database, or backend is required.

## Pages
Home, Services, Accessibility Settings, About, Contact, Sign in, Create account.

## Run locally
1. Extract the project folder.
2. Open `index.html` in a modern browser (Chrome, Edge, or Firefox).
3. Create an account using the Register page.
4. Sign in with the same email and password. Use "Remember me" to keep the local sign-in between browser restarts.

No installation or build step is required.

## Local accounts and privacy
- Accounts are stored in this browser's localStorage on this device only.
- Passwords are not stored in plain text. They are hashed with PBKDF2-HMAC-SHA-256 (210,000 iterations) and a random per-account salt using the browser Web Crypto API.
- "Remember me" stores only the signed-in email session marker in localStorage. Without it, the session is held in sessionStorage.
- Accounts do not sync to another browser, computer, or browser profile. Clearing browser site data removes the local accounts.
- This is local-only client-side authentication, not server-grade identity security. Anyone with control of the browser profile or developer tools may alter local data. Do not use a password that protects another important account.
- A browser context without Web Crypto support cannot create or verify accounts. Use a current browser.

## Contact form
The contact form validates locally but cannot send email without an external email service or backend.

## Offline use
The site itself is static. Google Fonts are loaded from Google when internet access is available; system fallback fonts are used offline.

## Design fidelity
The current implementation follows the confirmed EasyAccess brand brief. Pixel-perfect comparison against the original Figma file is still pending.
