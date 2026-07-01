## Object Storage

Use [Railway Storage Buckets](https://docs.railway.com/storage-buckets) for S3-compatible object storage. 

## Cron Jobs

Use [Railway Cron Jobs](https://docs.railway.com/cron-jobs).

## Emailing

[Resend](https://resend.com/) + [React Email](https://react.email/)

## Docker Cache

https://docs.railway.com/builds/dockerfiles#cache-mounts.

Note: Railway requires a hardcoded service UUID in mount IDs, so template users would need per-service setup. 
That complexity isn't worth the extra speed for beginner users.

## Marketing

Use [SSR](https://tanstack.com/router/latest/docs/how-to/deploy-to-production) for better SEO. 

Talk to ScottyLabs Outreach committee.

## Mobile

If you want to build a fully native mobile app, we recommend using React Native with Expo. 
However, none of our project have successfully published with that approach yet...

### PWA

Use [PWA Builder](https://www.pwabuilder.com/) to wrap a web application inside an app container. 

**IOS**: To prepare your app for distribution, open your project in Xcode and navigate to Product -> Archive (WIP)

**Android**: WIP

### Distribution

ScottyLabs will help you distribute your app on both App Store and Google Play.