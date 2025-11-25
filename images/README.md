Tantric Theater — Final Website Package
======================================

This package is tailored for GitHub Pages hosting under the username: **tantrictheater**.
If you want me to deploy or walk you through the steps live, I will guide you.

Files included:
- index.html
- images/ (logo + gallery images)
- README.md (this file)

---
1) Create the GitHub repository (exact name for GitHub Pages):
   Repository name: **tantrictheater.github.io**
   Steps:
     - Sign in to GitHub or create an account: https://github.com
     - Click "New" to create a new repository
     - Repository name: **tantrictheater.github.io** (this exact name will make the site live at https://tantrictheater.github.io)
     - Set repository to Public (recommended) and click Create repository
     - Upload all files from this ZIP to the repository root (index.html and the images folder)
       - You can drag & drop in the GitHub web UI or use git commands locally
     - After upload, go to Settings -> Pages (or Settings -> Pages & functions)
       - Source: Deploy from branch: main / folder: /
       - Save
     - After a minute or two the site will be live at: https://tantrictheater.github.io

2) Mailchimp Newsletter (quick activation):
   Option A (fastest):
     - Create a Mailchimp account and audience: https://mailchimp.com
     - Audience -> Signup forms -> Embedded forms
     - Copy the <form> tag's ACTION URL and paste it into index.html replacing ACTION_PLACEHOLDER
     - Save & push to GitHub. The newsletter form will become live.
   Option B (hosted Mailchimp form):
     - In Mailchimp's Embedded forms page, there is also a hosted form link you can use immediately.
     - Replace the Newsletter section with a link to that hosted form for instant activation.

3) Instagram quick-feed (no API; fastest):
   - Use a free widget service like LightWidget (https://lightwidget.com) or SnapWidget (https://snapwidget.com)
   - On their site, create a free widget for username: @tantrictheater
   - They will give you an iframe embed code — paste that iframe into the <div id="insta-widget"> area of index.html
   - Commit & push — the feed will show automatically.

4) Google Reviews:
   - Claim or create a Google Business Profile for Tantric Theater.
   - In Google Maps or Google My Business, get the 'Write a review' link.
   - Replace the placeholder link in the Reviews section of index.html with that URL.

5) Image management via GitHub (fastest & simplest):
   - Go to your repository -> images folder -> Add file -> Upload files
   - Drag any new photo into the images folder and commit
   - If you want to remove an image, delete it in the GitHub UI
   - The gallery loads all files in images/ used in index.html. To change filenames used, edit index.html or add images with the same names.

6) Optional: Custom domain
   - To use a custom domain, add a file named CNAME in the repo root with your domain (e.g. mydomain.com)
   - Then configure DNS: add a CNAME or A records per GitHub Pages instructions.
   - GitHub Docs: https://docs.github.com/en/pages

7) Need help?
   - If you want, I can deploy this for you. To do that I will either:
     A) Give you a git commit script and exact commands you paste (I won't access your account), or
     B) Walk you step-by-step while you perform the actions in your browser.

8) Extras I can do for you (on request):
   - I can prepare the Mailchimp embed form filled with your audience IDs once you give me the Mailchimp form action URL.
   - I can generate a LightWidget / SnapWidget iframe for you if you create the widget on their site and paste back the widget ID.
   - I can build a simple Netlify/Vercel serverless upload endpoint if you prefer server-managed uploads (requires me to show code and you to deploy).

Thank you — enjoy your new site!

