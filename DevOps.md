## Deployment

We use [Railway](https://railway.com/) for hosting services. 
Request per team basis to be added to a Railway project.
Each team has a quota of $x/month, where x is to be defined for 2026-2027.

Tips: 
* lower your cost by enabling [serverless](https://docs.railway.com/deployments/serverless)
* use [PR preview deployment](https://docs.railway.com/guides/preview-deployments-with-pr-environments) at a cost

## DB Migration

SSH into Railway server and run 

```
bun i drizzle-kit drizzle-orm pg 
bun x drizzle-kit migrate
```

## User Analytics 

[PostHog](https://posthog.com/)

## Error Logging

[Sentry](https://sentry.io/)

## Domains

Buy in [Porkbun.com](http://porkbun.com/).

Onboard in [Cloudflare.com](https://dash.cloudflare.com/f8b0a968c44462e7f9128ad43151d2c4/add-site).

Add to [Google Search Console](https://search.google.com/search-console) of [ops@scottylabs.org](mailto:ops@scottylabs.org).