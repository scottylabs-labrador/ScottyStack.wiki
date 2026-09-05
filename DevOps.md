## Deployment

We use [Railway](https://railway.com/) for hosting services. 
Request per team basis to be added to a Railway project.
Use [Railway IaC](https://docs.railway.com/infrastructure-as-code).

_**Tip**: lower your cost by enabling [serverless](https://docs.railway.com/deployments/serverless)_

## Example Secrets

```
DATABASE_URL="$${{Postgres.DATABASE_URL}}"
AUTH_ISSUER="https://idp.scottylabs.org/realms/labrador"
AUTH_JWKS_URI="https://idp.scottylabs.org/realms/labrador/protocol/openid-connect/certs"

ADMIN_GROUP="{slug}-admins"
SENTRY_DSN= # Need to be requested
BETTER_AUTH_URL= # frontend url
ALLOWED_ORIGINS_REGEX= # frontend url
SERVER_URL= 

# See https://github.com/scottylabs-labrador/ScottyStack/wiki/Auth
AUTH_CLIENT_ID=
AUTH_CLIENT_SECRET=
```

## DB Migration

To be beginner friendly, we run database migration as a [Railway pre-deploy command](https://docs.railway.com/deployments/pre-deploy-command#:~:text=database%20migrations). 

_**Note**: if you enabled serverless, the pre-deploy might failed while waiting for the database to start up. In that case, simply redeploy would fix the issue._

However, following the 12th factor of the [The Twelve Factors](https://12factor.net/) methodology, migrations should ideally run as a separate, one-off process. You can achieve that by SSH into Railway server and run 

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

_**Tip**: If you run out of budget, you may use a CNAME of scottylabs.org (i.e. https://maps.scottylabs.org/) for free!_