## Deployment

We use [Railway](https://railway.com/) for hosting services. 
Request per team basis to be added to a Railway project.

_**Tip**: lower your cost by enabling [serverless](https://docs.railway.com/deployments/serverless)_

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

_**Tip**: If you run out of budget, you may use an available CNAME of ScottyLabs (i.e. https://maps.scottylabs.org/) for free!_