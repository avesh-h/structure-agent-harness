---
description: Deploy the application to production. Use when user asks to deploy, push to production, release, or ship.
disable-model-invocation: true
---

## Pre-deployment Checklist

1. Ensure all changes are committed
2. Check there are no console.log statements left in code
3. Verify .env.example is updated if new env vars were added
4. Run the build command: `npm run build`

## Deployment Steps

### Backend (Render)
1. Push to main branch
2. Render auto-deploys from main
3. Verify health endpoint: `GET /api/health`
4. Check logs for startup errors

### Frontend (Vercel)
1. Push to main branch
2. Vercel auto-deploys from main
3. Verify the app loads at the production URL
4. Test critical user flows (login, main feature)

## Post-deployment
- Monitor error logs for 15 minutes
- Test the deployed endpoints manually
- Notify team if any issues found
