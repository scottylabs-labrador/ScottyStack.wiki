## Framework

[Express](https://expressjs.com/) + [TSOA](https://tsoa-community.github.io/docs)

## API Documentation

- https://api.stack.scottylabs.org/swagger serves the interactive [Swagger UI](https://swagger.io/tools/swagger-ui/)
  
- https://api.stack.scottylabs.org/openapi.json serves the [OpenAPI JSON specificication](https://swagger.io/specification/)

## Error Handling

[neverthrow](https://github.com/supermacro/neverthrow)

## Database Provider

[PostgreSQL](https://www.postgresql.org/)

## Database ORM

[Drizzle ORM](https://orm.drizzle.team/)

### Rationale

[Prisma](https://www.prisma.io/) is also a good choice. In fact, [CMU Maps](https://github.com/ScottyLabs/cmumaps/tree/main/apps/server/prisma) still uses it. 
However, we prefer Drizzle because it is simple and very similar to SQL (which is good for you). 
By the way, if you insist on using Prisma, remember to copy over their binary engine in your [Dockerfile](https://github.com/ScottyLabs/cmumaps/blob/main/apps/server/Dockerfile#L42)...
