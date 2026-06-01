- [ ] Document
  - Migrate Clerk vs Keycloak and other docs from Notion
  - Observability: PostHog + Sentry
    - Sentry frontend for complex client side logic
  - Setup guide (devcontainer and local)
  - DB migrate rational (https://12factor.net/) 

  - ScottyStack+: 
    - Emailing: [resend](https://resend.com/) + React Email
    - Forms: https://tanstack.com/form/ or https://react-hook-form.com/
    - S3 (using Railway bucket)
    - Deployment guide on Railway. Count number of clicks. Also secrets sync secrets.
    - SEO ScottyStack with SSR (https://tanstack.com/router/latest/docs/how-to/deploy-to-production)
      - SEO unnecessary until later due to GTM
    - Railway access

- [ ] [AGENTS.md](http://agents.md/) (including style guide) -> document in Tooling

- [ ] Add rationales as needed

- [ ] Make a demo branch and make default branch small for template use

- [ ] Switch from Hono to Express (document memory usage change)

- [ ] Bun ci

- [ ] Review "Set up guide and quick start"

- [ ] Project board
- [ ] Wiki vs Website

- [ ]  Cache docker layer
- [ ]  Features folder (post and reply)
- [ ]  React Form
- [ ]  React skeleton (shadcn)
- [ ]  Bun run check uses quality and test
- [ ]  How to pull secrets in [agents.md](http://agents.md/)

- Dev container
    - Port forwarding

## Auth 

- Permission v2
    - Store role in db table
    - db folder → permissions folder
    - Private field
    - Can’t make a post private
    - Dashboard redirect

- Document Auth (including M2M and ABAC)
