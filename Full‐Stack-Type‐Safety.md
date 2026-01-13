## OpenAPI

In the backend, we generate OpenAPI specification with [TSOA](https://tsoa-community.github.io/docs/) and [openapi-typescript](https://www.npmjs.com/package/openapi-typescript).

In the frontend, we use [openapi-react-query](https://www.npmjs.com/package/openapi-react-query) to generate a 
fully type-safe fetch client based on that spec.

## A word about tRPC

tRPC is good for bootstrapping/proof of concepts but breaks down when you do anything complex. For example, for code organization, all the functionality will live in the routers and it becomes an unmaintainable mess. Sub route is not enough.

Also since you couple your frontend and backend together, it'll basically be impossible for any other frontend to interact with that backend. tRPC is not for public or shared APIs but for a enclosed system where you fully control and are the only user of that api.