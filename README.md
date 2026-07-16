# Shanvi Enterprises — Website

Four static pages: `index.html` (Home), `about.html`, `contact.html`, `terms.html`, sharing `style.css` and `script.js`. Photos are embedded directly in the HTML (as base64), so there's no separate `/images` folder to keep track of — each page is self-contained and you can upload the four `.html` files plus `style.css` and `script.js` as-is to any static host.

## Running it in VS Code

1. Unzip this folder and open it in VS Code (`File → Open Folder…`).
2. Install the **Live Server** extension (by Ritwick Dey) from the Extensions panel — it's the easiest way to preview a static site with working navigation between pages.
3. Right-click `index.html` in the file explorer → **Open with Live Server**. It opens in your browser at a `localhost` address and reloads automatically when you edit a file.

No build step, no `npm install` — these are plain HTML/CSS/JS files, so that's all you need. (Double-clicking `index.html` to open it straight from the file system also works, but a couple of things — like the contact form's JS — behave more reliably served over `localhost`, which is what Live Server gives you.)

## Before you go live

1. **Contact form has no backend yet.** Right now, submitting the form on `contact.html` just shows a confirmation message in the browser — it does not actually email you. To make it send real enquiries to your inbox, the fastest options (no server required) are:
   - [Formspree](https://formspree.io) — free tier, add `action="https://formspree.io/f/YOUR_ID"` and `method="POST"` to the `<form id="inquiry-form">` tag in `contact.html`.
   - [Web3Forms](https://web3forms.com) — similar, free access-key based.
   - If you'd rather Claude wire one of these up for you, just share the access key/endpoint.

2. **Business hours** on the Contact page are a placeholder (Mon–Sat, 9 AM–6 PM). Confirm the real hours and update `contact.html`.

3. **Registration numbers** (Udyam, ESIC, PTrC, PTEC, PAN) are shown in full on the About page, matching your original company profile. Worth a final check that you're comfortable with these being public — some businesses prefer "available on verification" instead of listing full numbers.

4. **Photos** were extracted from your uploaded PDF (which was itself a Canva/Word export, so image resolution is modest — fine for web, but double-check the stock photography license covers website use, not just the printed/PDF brochure.

5. **Domain & hosting.** Any static host works: Netlify, Vercel, GitHub Pages, or a standard Indian host like Hostinger. Point a domain (e.g. `shanvienterprises.in`) at it once ready.

## Structure
```
index.html   → Home
about.html   → About Us
contact.html → Contact Us
terms.html   → Terms & Conditions
style.css    → shared design system
script.js    → nav menu, scroll animation, tabs, form handling
```
