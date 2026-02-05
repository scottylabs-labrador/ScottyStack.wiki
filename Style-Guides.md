## Typescript

**variableNames/functionName**: `camelCase`

**constants**: `SCREAM_CASE`

**.tsx file names**: `PascalCase`

**.ts files names**: `camelCase`

**functions**: use `function` declarations instead of `const`. 
- This is to enable hoisting, as required by TanStack Router. 
- Can't be enforced until the `func-style` rule is implemented in Biome, see this [GitHub issue](https://github.com/biomejs/biome/discussions/3).

## JSON

**file names**: `kebab-case`

**fields**: `camelCase`

## GitHub Branch Name

`username/feature-name`

## Everything Else

**kebab-case**: (`image-name`, `folder-name`)
