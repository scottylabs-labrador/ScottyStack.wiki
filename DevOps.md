## Deployment

We use [Railway](https://railway.com/) for hosting services. 
Request per team basis to be added to a Railway project.
Each team has a quota of $x/month, where x is to be defined for 2026-2027.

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