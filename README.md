# aihubconsulting.ai

Website for AI HUB LLC: AI products, AI & IT consulting, PMO services & training, and the AI Creative Studio.

## Structure

The site is plain, static HTML in `site/`, with no build step:

| Page | File |
|---|---|
| Home (division mosaic, founder, stats) | `site/index.html` |
| AI Products | `site/products.html` |
| AI & IT Consulting Services | `site/consulting.html` |
| PMO Services & Training | `site/pmo.html` |
| AI Creative Studio | `site/studio.html` |
| Contact (form + booking) | `site/contact.html` |

Images and the capability statement are in `site/assets/`. `site/CNAME` keeps the custom domain.

## Deploying

Every push to `master` publishes `site/` to GitHub Pages through `.github/workflows/deploy.yml`.

## Contact form

The form posts to FormSubmit (formsubmit.co), which emails each inquiry to feria@aihubagents.com with a copy to feria.ai.hub@gmail.com. It includes a honeypot field and a captcha against spam, sends the visitor an automatic confirmation, and returns them to `contact.html?sent=1`, which shows a thank-you message. The first submission triggers a one-time activation email from FormSubmit that must be confirmed.

## To do

- Replace the `mailto:` booking links on the Contact page with the Google Calendar booking link(s).
- Add certification logos once usage rules are verified.
