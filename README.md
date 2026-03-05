# ADAPTIS Enterprise – by NTT DATA

Marketing website for **ADAPTIS Enterprise**, a suite of payment and receivables solutions by NTT DATA Payment Services.

Hosted at: [adaptisreceivables.com](https://adaptisreceivables.com)  
Deployed via: [Netlify](https://netlify.com)

---

## Pages

| File | Description |
|------|-------------|
| `index.html` | Main landing page — introduces the ADAPTIS Enterprise product suite |
| `adaptis-receivables.html` | Product page for ADAPTIS Receivables |

---

## How to deploy

1. Log in to [Netlify](https://netlify.com)
2. Go to **Sites → Add new site → Import from Git**
3. Connect your GitHub account and select this repository
4. Leave build settings blank (no build command needed — these are plain HTML files)
5. Click **Deploy site**
6. To connect your custom domain, go to **Site settings → Domain management → Add custom domain** and enter `adaptisreceivables.com`

---

## Form submissions

The contact form on `adaptis-receivables.html` is powered by [Formspree](https://formspree.io).  
Submissions are sent to the configured endpoint and can be forwarded to Google Sheets via the Formspree Integrations panel.

---

## Design system

| Token | Value | Usage |
|-------|-------|-------|
| Smart Navy | `#070f26` | Page background |
| Future Blue 50 | `#19a3fc` | Accents, CTAs (dark backgrounds) |
| Future Blue | `#0072bc` | Primary blue (light backgrounds) |
| White | `#ffffff` | Body text, headings |
| Muted | `#8a9bbf` | Secondary text |

**Fonts:** Noto Serif (headings) · Noto Sans (body)

---

## Replacing placeholders

- **Video:** Replace `your-video.mp4` in both HTML files with your actual video filename and upload the file alongside the HTML
- **Images:** Swap the emoji placeholder divs (`<div class="step-img">` etc.) with `<img>` tags pointing to your image files

---

## License

© 2026 NTT DATA Payment Services. All rights reserved.
