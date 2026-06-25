# Deployment Guide

This project is prepared for GitHub backup and Vercel deployment.

## One-Time Setup

1. Create a GitHub repository named `usbbt-homepage`.
2. Push this local repository to GitHub.
3. Import the GitHub repository into Vercel.
4. Add your custom domain in Vercel.
5. Update DNS records at your domain provider according to Vercel's instructions.

## Automatic Updates

After GitHub and Vercel are connected, future updates are simple:

```bash
git add .
git commit -m "Update homepage"
git push
```

Vercel will automatically build and publish the latest version from the `main` branch.

## Suggested Domain Setup

For `bbtuv.com` and `www.bbtuv.com`, Vercel usually asks for:

- Apex domain: an `A` record pointing to Vercel's IP.
- `www` subdomain: a `CNAME` record pointing to Vercel.

Always follow the exact values shown inside the Vercel project dashboard, because Vercel may provide account-specific verification records.
