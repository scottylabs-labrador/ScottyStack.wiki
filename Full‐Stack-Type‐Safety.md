## OpenAPI

In the backend, we generate OpenAPI specification with [TSOA](https://tsoa-community.github.io/docs/) and [openapi-typescript](https://www.npmjs.com/package/openapi-typescript).

In the frontend, we use [openapi-react-query](https://www.npmjs.com/package/openapi-react-query) to generate a 
fully type-safe fetch client based on that spec.

## Sharing APIs across Projects

At ScottyLabs, we aim to promote collaboration and interoperability between projects throughly easily sharable APIs. 
This is why we use the TSOA approach described in this Wiki, which allows you to easily generate a fully type-safe fetch 
client in your project with library like [openapi-client-axios](https://github.com/openapistack/openapi-client-axios).

For example, you can generate one for the CMU Maps API with the following command:
```zsh
bunx openapi-typescript https://api.stack.scottylabs.org/openapi.json -o swagger.d.ts
```