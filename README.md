# EasyAccess — Accessibility Assistant

A responsive bilingual (English / Arabic) accessibility-focused website prototype built with React, TypeScript, and Vite.

## Pages
- Home
- Services
- Accessibility settings
- About us
- Contact
- Sign in
- Create account

## Accessibility and interaction
- Native, keyboard-operable form fields with browser text editing, paste, selection, and Tab navigation.
- Visible focus states, skip link, semantic landmarks, labels, and validation feedback.
- English LTR and Arabic RTL language switching.
- User-adjustable text size, contrast, text spacing, reduced motion, larger pointer, and reading guide.
- Responsive layouts for desktop, tablet, and mobile.
- Password visibility toggles and client-side form validation.

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

## Prototype limitations
This is a front-end prototype. Sign-in, account creation, password recovery, and contact submission are validated in the browser only; no authentication provider, database, email delivery, or production backend is connected. The contact address uses the reserved `.example` domain and is a placeholder.

Accessibility preferences and language are saved locally in the browser. Passwords and form values are not persisted.
