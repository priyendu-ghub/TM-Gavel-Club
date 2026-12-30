# Youth Speakers Club — v1.0

Portable source snapshot of the first published prototype.

## Files
- dist/index.html — website structure
- dist/style.css — responsive design
- dist/app.js — application, demo data, local storage, exports and workflows

No build process or external runtime dependencies are required.

## Run locally
From the extracted project directory:
    python3 -m http.server 8000 --directory dist
Open http://localhost:8000 in a browser.

## Deploy the demo with GitHub and Cloudflare Pages
1. Create an empty private GitHub repository.
2. From the extracted directory:
    git init -b main
    git add .
    git commit -m "Initial Youth Speakers Club prototype"
    git remote add origin https://github.com/YOUR-USERNAME/youth-speakers-club.git
    git push -u origin main
3. Connect that repository to a Cloudflare Pages project through Git integration.
   Production branch: main
   Framework preset: None
   Build command: blank (or exit 0)
   Build output directory: dist
4. Deploy and test on the generated URL.

Documentation:
https://developers.cloudflare.com/pages/get-started/git-integration/
https://developers.cloudflare.com/pages/framework-guides/deploy-anything/

## Important limitations
The current app uses fictional sample data and browser localStorage. It is not
a multi-user service. It does not implement real Google Sign-In, role-based
authorization, server-side database storage or automatic email delivery.
Do not load real student records or publish sensitive data in this version.
Changes saved locally in one browser or domain do not sync to another browser
or domain. Use Settings > Download JSON backup for browser-local demo records.

For production, implement Google authentication, invitation-only accounts,
server-enforced authorization for each group and role, a shared database,
backups, appropriate privacy controls, and a server-side email service. Never
commit private keys, credentials or live student records to Git.

## Future development
Keep GitHub as the source of truth after migrating. Use a feature branch for
each change, test locally and in a preview deployment, then merge into main.
This is plain HTML/CSS/JavaScript; React is not required for the demo.
