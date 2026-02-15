## OpenAPI

In the backend, we generate OpenAPI specification with [TSOA](https://tsoa-community.github.io/docs/) and [openapi-typescript](https://www.npmjs.com/package/openapi-typescript).

In the frontend, we use [openapi-react-query](https://www.npmjs.com/package/openapi-react-query) to generate a 
fully type-safe fetch client based on that spec.

## tRPC

[tRPC](https://trpc.io/) is good for bootstrapping and proof of concepts, but breaks down when you do anything complex. For example, for code organization, all the functionality will live in the routers and it becomes an unmaintainable mess. Sub route is not enough.

Also since you couple your frontend and backend together, it'll basically be impossible for any other frontend to interact with that backend. tRPC is not for public or shared APIs but for a enclosed system where you fully control and are the only user of that api.

## Sharing APIs across Projects

At ScottyLabs, we aim to promote collaboration and interoperability between projects throughly easily sharable APIs. 
This is why we use the TSOA approach described in this Wiki, which allows you to easily generate a fully type-safe fetch 
client in your project with library like [openapi-client-axios](https://github.com/openapistack/openapi-client-axios).

For example, you can generate one for the CMU Maps API with the following command:
```zsh
bunx openapi-typescript https://api.stack.scottylabs.org/openapi.json -o swagger.d.ts
```