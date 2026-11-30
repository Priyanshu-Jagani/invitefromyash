# ભોયરેશ્વર રામામંડળ

The Gujarati invitation, schedule, and contact details are in `index.html`. The responsive layout and CSS animations are in `style.css`. Update the `datetime` attributes alongside any visible schedule changes.

From the repository root, run `python3 -m http.server 8000 --bind 127.0.0.1` to serve the card locally.

## Deploy to Vercel

1. Commit and push the site to the GitHub repository's `main` branch.
2. In Vercel, choose **Add New → Project** and import `Priyanshu-Jagani/invitefromyash`. Grant the Vercel GitHub integration access if prompted.
3. Choose the **Other** framework preset. Keep the repository root as the project root and leave install, build, and output directory overrides disabled.
4. Click **Deploy**. Use the production URL shown by Vercel when the deployment is ready. Future pushes to the connected production branch redeploy the site.
