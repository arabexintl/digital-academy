# Arabex Digital Academy

Landing page for **Arabex Digital Academy** — *Digital skills for everyone*.
An initiative of Arabex International.

- Live URL (planned): https://arabexinternational.com/digital-academy/
- Single static page: `index.html` (no build step). Upload it into a `digital-academy/` folder on the main site, or serve it with GitHub Pages.

## Current stage
The page is a "coming soon" introduction: the academy's purpose, the topics it will teach, how it teaches, free guides, and a "Get updates" WhatsApp popup.
No course details, fees, sessions or dates are shown yet. Each class will be announced with its details when it is planned.

WhatsApp number setting: `var WA_NUMBER = '917994514263'` in `index.html`.

## Files
- `index.html` — the whole page (styles and scripts inline)
- `ml/index.html` — the same page in Malayalam. The two pages link to each other in the bar at the top. When text changes in `index.html`, change it here too, including the WhatsApp number setting
- `assets/og-image.png` — preview image when the link is shared on WhatsApp/Facebook
- `assets/apple-touch-icon.png` — icon when saved to a phone home screen

- `free/` — free guides section: `free/index.html` (Free resources page), 5 PDF guides, preview images and 2 phone-size share images

Upload everything (`index.html`, `ml/`, `assets/`, `free/`) together into `digital-academy/`.

## Free guides
| Guide | File | Leads to course |
|---|---|---|
| Is this a scam? 10 warning signs | `free/scam-checklist.pdf` (+ `-phone.png`) | Online safety & UPI |
| UPI safety: 5 golden rules | `free/upi-safety-card.pdf` (+ `-phone.png`) | Online safety & UPI |
| 20 AI prompts in Malayalam | `free/ai-prompts-malayalam.pdf` | AI for daily life |
| Put your shop on Google Maps | `free/google-maps-for-shops.pdf` | Digital tools for small business |
| Speed up your phone in 15 minutes | `free/phone-cleanup.pdf` | Smartphone & internet basics |

Each guide is bilingual (English + Malayalam) and ends with the class invitation and WhatsApp number.

## Brand
Navy #102451 · Orange #F47721 · Grey #526078 · Fonts: Poppins (headings), Inter (body), Noto Sans Malayalam.
