# ConsultingWebsite

Static landing page for an independent consulting business. No build step.

- `public/index.html`, `public/styles.css`: the site
- `vercel.json`: serves `public/` and adds basic security headers

## Deploy on Vercel

Import this repo in Vercel and deploy. Leave the framework preset as **Other** and the build command empty. `vercel.json` already points the output directory at `public`.

## Before launch

Replace the bracketed placeholders in `public/index.html`: business name, testimonial and client details, and contact email, phone and location. Update the `mailto:` address in the footer too.
