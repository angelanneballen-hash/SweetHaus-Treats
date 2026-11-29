# SweetHaus Treats

A responsive, static website for SweetHaus Treats. It includes a menu, brand story, FAQs, and a custom-order inquiry form configured for Netlify Forms.

## Publish on Netlify

The site is ready to deploy from the repository root (`netlify.toml` sets the publish directory to `.` and there is no build step).

- If this repository is already linked to the Netlify site at `https://sweethaus.netlify.app/`, pushing to `main` should trigger a deploy. Check the site's **Deploys** page and confirm the production deploy succeeds.
- Otherwise, in Netlify choose **Add a new site → Import an existing project**, connect `angelanneballen-hash/SweetHaus-Treats`, and use the `main` branch. Leave the build command empty and set the publish directory to `.`. Netlify will provide a site URL; assign `sweethaus.netlify.app` in **Domain management** if that subdomain is available to your account.

## Order inquiries

The form uses Netlify Forms and submits to `thanks.html`. After the first successful deploy, submit a test inquiry and confirm it appears under **Forms** in the Netlify site dashboard. Configure form email notifications in Netlify if you want submissions delivered to an inbox. The form collects inquiries; it does not confirm availability or accept payment.

## Local preview

Open `index.html` directly, or serve this directory with any static HTTP server. The inquiry form is processed only when deployed to Netlify.
