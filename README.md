# Personal Profile Card

A responsive, single-page personal profile card built for the AveFold Software Engineer practical assignment. The whole project is one file, `index.html`, with HTML, CSS and JavaScript included and no dependencies or build step.

Built with OpenAI Codex, which was used to generate the code, implement features, make improvements and troubleshoot issues.

## Assignment requirements

| Requirement | Implementation |
|---|---|
| Name, professional role and three technical skills | Name: **Waleed Arshad**. Role: **AI Application Engineer / Full Stack Developer**. Skills: **Node.js / Python**, **LangChain / LangGraph (RAG)**, **AI Agents & Automation** |
| Working light/dark mode toggle | Toggle button in the card header. Starts from the system preference, and the user's choice is saved in `localStorage` so it persists after a refresh |
| Clean, user-friendly interface on desktop and mobile | Fluid card layout with a mobile-first approach, `clamp()` sizing, and breakpoints for small screens. Tap targets are at least 44px |
| One additional functional feature | **Save Contact** (downloads a `.vcf` vCard) and **Copy Email** (copies the email address with a toast confirmation) |

## Features

- **Light/dark theme toggle**
  - Defaults to the operating system preference (`prefers-color-scheme`).
  - The saved choice is applied in a small script in `<head>`, before first paint, so there is no flash of the wrong theme on reload.
  - Storage access is wrapped in `try/catch`. If the browser blocks `localStorage`, the theme still switches and the user is told it won't be remembered.
  - Keyboard accessible, with `aria-pressed` and a title that update with the theme.
- **Save Contact**
  - Builds a vCard 3.0 file in JavaScript from the details on the card (name, role, email and a placeholder phone number).
  - Uses CRLF line endings, and downloads through a `Blob` and a temporary link. The object URL is revoked afterwards.
  - The file can be imported into a phone or desktop contacts app.
- **Copy Email**
  - Uses the asynchronous Clipboard API (`navigator.clipboard.writeText`).
  - Falls back to selecting the text and `document.execCommand('copy')` where the Clipboard API is unavailable.
  - Shows an "Email copied!" toast, or a friendly message with manual-copy instructions if copying fails. It never fails silently.
- **Responsive design**
  - Fluid width and type sizes. Skill chips and action buttons reflow into single columns on narrow screens.
  - Checked at 320px, 375px, 768px and 1440px widths.
- **Visual polish**
  - Illustrated banner whose colors change with the theme, initials avatar, soft gradient accents, subtle shadows, and hover/focus animations.
  - LinkedIn and GitHub links that open in a new tab with `rel="noopener noreferrer"`.
- **Accessibility**
  - Semantic HTML (`header`, `main`, `section`, `footer`, `nav`) and labelled landmarks.
  - Visible focus states and full keyboard operation.
  - The toast uses `role="status"` with `aria-live="polite"`, so screen readers announce it.
  - Colors come from CSS variables, with both themes checked for contrast.
  - Animations and transitions are disabled for users who prefer reduced motion (`prefers-reduced-motion`).

## Technologies

- HTML5
- CSS3 (custom properties, grid, flexbox, `clamp()`, media queries)
- Vanilla JavaScript (no frameworks or libraries)
- Browser APIs: `localStorage`, `matchMedia`, Clipboard API, `Blob` and `URL.createObjectURL`

## How to run

1. Download or clone this repository.
2. Open `index.html` in any modern browser by double-clicking it. No server or install is needed.

The Clipboard API works best on `https://` or `localhost`. On a plain `file://` page, the fallback copy method handles it.

## Project structure

```
.
├── index.html   # markup, styles and scripts for the profile card
└── README.md
```

## How it works

**Theme persistence.** A small inline script in `<head>` reads the saved value (`localStorage` key `waleed-theme`). If none is saved, it follows the system setting. It then adds or removes a `dark` class on `<html>`. All colors are CSS variables that change under `:root.dark`. Clicking the toggle flips the class and saves the new choice. Following the system setting continues until the user picks a theme.

**vCard generation.** On click, the script reads the name, role and email from the page, joins the standard vCard lines (`BEGIN:VCARD`, `VERSION:3.0`, `FN`, `N`, `TITLE`, `EMAIL`, `TEL`, `END:VCARD`) with `\r\n`, wraps them in a `Blob` of type `text/vcard`, and triggers a download.

**Copy Email.** The script tries the Clipboard API first, then the selection and `execCommand` fallback, and reports the result in one shared toast element.

## Manual test checklist

- [ ] Toggle switches between light and dark, and the choice survives a refresh.
- [ ] With no saved choice, the page follows the system theme.
- [ ] Copy Email shows "Email copied!" and the address pastes correctly.
- [ ] Save Contact downloads a `.vcf` file that imports with the correct name, title and email.
- [ ] No horizontal overflow at 320px, 375px, 768px or 1440px.
- [ ] Every control can be reached and used with the keyboard, with visible focus.
- [ ] No errors in the browser console.

## Possible future improvements

- Add a QR code that links to the contact card or portfolio.
- Support a user-chosen accent color, saved alongside the theme.
- Add a short project list or timeline section, with language and translation support.

## Notes

All contact details beyond the name, role and links are placeholders for demonstration.
