# ConsultingWebsite

Static landing page for an independent consulting business. No build step.

- `public/index.html`, `public/styles.css`: the site
- `vercel.json`: serves `public/` and adds basic security headers

## Deploy on Vercel

Import this repo in Vercel and deploy. Leave the framework preset as **Other** and the build command empty. `vercel.json` already points the output directory at `public`.

## Before launch

Replace the bracketed placeholders in `public/index.html`: business name, testimonial and client details, and contact email, phone and location. Update the `mailto:` address in the footer too.

## Deployments are manual

`vercel.json` sets `git.deploymentEnabled.main` to `false`, so pushing to `main` does not trigger a Vercel deployment. Deploy to production yourself with `npx vercel --prod`, a deploy hook, or **Create Deployment** in the Vercel dashboard. To go back to automatic deploys, remove the `git` block from `vercel.json`.
