## Typescript

**variableNames/functionName**: `camelCase`

**constants**: `SCREAM_CASE`

**.tsx file names**: `PascalCase`

**.ts files names**: `camelCase`

**functions**: use `function` declarations instead of `const`. 
- This enables function [hoisting](https://developer.mozilla.org/en-US/docs/Glossary/Hoisting), which is required by TanStack Router.
- This style can be enforced automatically after Biome implements the `func-style` rule. 
  - See this [GitHub issue](https://github.com/biomejs/biome/discussions/3) and this [Github discussion](https://github.com/biomejs/biome/discussions/8216).

## JSON

**file names**: `kebab-case`

**fields**: `camelCase`

## GitHub Branch Name

`username/feature-name`

## Everything Else

**kebab-case**: (`image-name`, `folder-name`)
