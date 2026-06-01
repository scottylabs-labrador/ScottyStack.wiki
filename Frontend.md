## Web App vs Website

These recommendations apply to building interactive web applications. 
For how we build websites, see [ScottyLabs website repo](https://github.com/ScottyLabs/scottylabs.org). 
One notable difference is that the website uses CSS Modules instead of Tailwind CSS for better organization of styles.

## Client

[React](https://react.dev/)

## Build Tool

[Vite](https://vite.dev/)

## Styling

[Tailwind CSS](https://tailwindcss.com/) + [Shadcn](https://ui.shadcn.com/)

Use [Corgi](https://github.com/ScottyLabs/corgi) (ScottyLabs Component Library) instead of Shadcn
when the Figma design uses the [ScottyLab UI Kit](https://www.figma.com/design/TlYR1IqgGhRDXHyKJ1LHQs/ScottyLabs-UI-Kit).

## Routing

[TanStack Router](https://tanstack.com/router)

## Data Fetching

[TanStack Query](https://tanstack.com/query): [an example using TanStack Query with TanStack Router](https://tanstack.com/router/latest/docs/framework/react/guide/external-data-loading#a-more-realistic-example-using-tanstack-query)

## State Management

Use [Local Storage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) for states you want to persist across browser sessions, such as themes.

Use [TanStack search params](https://tanstack.com/router/v1/docs/framework/react/guide/search-params) with [Zod adaptor](https://tanstack.com/router/v1/docs/framework/react/guide/search-params#zod) for storing states you want to persists on a browser refresh.

Keep it simple with `useState` until you prop drilled so much that you are sure you need a state library: [Zustand](https://zustand-demo.pmnd.rs/)

## Forms

[Tanstack Form](https://tanstack.com/form/)

## Environments

Use an [env.ts](https://github.com/search?q=org%3AScottyLabs%20env.ts&type=code) file to validate environment secrets with [Zod](https://zod.dev/).

## Plugin

[React Compiler](https://react.dev/learn/react-compiler): automatically optimizes your React application by handling memoization for you