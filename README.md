# Zuman Intelligence website

Company website for zumanintelligence.com. Plain HTML and CSS, no build step.

## Pages
- `index.html`: Home
- `products.html`: Products (Vyabix plus upcoming agents)
- `vyabix/index.html`: Vyabix product website (self-contained page, its own styles and scripts; WhatsApp number is set in `WA_NUMBER` near the bottom)
- `pocketmoney.html`: Pocketmoney, an upcoming pocket money app for young people (linked from the homepage, next to Vyabix)
- `e-construct.html`: E-Construct, an upcoming service to order steel and cement online with escrow-style payment (linked from the homepage, next to Pocketmoney)
- `dentallog.html`: DentalLog, an upcoming voice logger for dental clinics that files treatment records, books follow-ups and sends WhatsApp reminders (linked from the homepage, next to E-Construct)
- `about.html`: About, story and principles
- `contact.html`: Contact form (Netlify Forms, emails siva@zumanintelligence.com)
- Company phone: +91 95970 05557 (contact page, home "Investors and partners" section, and every page footer)
- `thanks.html`: Shown after the form is submitted

## Workflow
- `main` = live site (production)
- `staging` = test site
- All changes go on a `feature/...` branch, then a pull request into `staging`. After testing, `staging` is merged into `main` with the owner's approval.

## Brand
- Black background, amber-gold accent (`#e8a93a`)
- Logo goes in `assets/` (replace the "Z" placeholder in each page header)
