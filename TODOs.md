## Documentation

- Migrate Clerk vs Keycloak and other docs from Notion

- Add rationales as needed

## Backend

- [ ] Switch from Hono to Express (document memory usage change)

## Frontend 

- [ ]  Features folder (post and reply)
- [ ]  Rewrite forms with https://tanstack.com/form/
- [ ]  Add emailing feature 
- [ ]  React skeleton (shadcn)

## Tooling

- Dev container
  - Port forwarding

- Cache docker layer

- [ ] Bun ci

- [ ]  Bun run check uses quality and test

- [ ] Make a demo branch and make default branch small for template use


## AI

- [ ]  How to pull secrets in [agents.md](http://agents.md/)

- [ ] [AGENTS.md](http://agents.md/) (including style guide) -> document in Tooling

## Auth 

- Permission v2
    - Store role in db table
    - db folder → permissions folder
    - Private field
    - Can’t make a post private
    - Dashboard redirect

- Document Auth (including M2M and ABAC)

- The current new version of auth should be using Keycloak. 

- Client creation handled by Governance. 

- Backend for Frontend approach OIDC compatible.

- Reference Notion wiki: https://www.notion.so/wiki-scottylabs/Auth-22496192554c80a5907eca01c477483d

