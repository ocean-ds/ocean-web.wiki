## Monorepo

### Pros

- **Single source of truth**: all code is located in one repository, remove the need for npm/yarn link or individually update different repos.
- **Visibility**: everyone can see everyone else’s code. This property leads to better collaboration and cross-team contributions.
- **Code sharing**: keeps your code DRY across your entire organization. Reuse validation code, UI components, and types across the codebase.
- **Consistency**: enforcing code quality standards and a unified style is easier when you have all your codebase in one place.
- **Atomic commits**: atomic commits make large-scale refactoring easier. A developer can update several packages in a single commit.
- **Simpler dependency management**: sharing dependencies is trivial. There’s little need for a package manager as all modules are hosted in the same repository.
- **Unified CI/CD**: you can use the same CI/CD deployment process for every package in the repo.

### Cons


### Examples

[Babel](https://github.com/babel/babel/tree/main/packages), [React](https://github.com/facebook/react/tree/main/packages), [Jest](https://github.com/facebook/jest/tree/master/packages), [Vue](https://github.com/vuejs/vue/tree/dev/packages), [Angular](https://github.com/angular/angular/tree/master/packages), [Create-React-App](https://github.com/facebook/create-react-app/tree/main/packages), [Material-UI](https://github.com/mui-org/material-ui/tree/next/packages), [Next](https://github.com/vercel/next.js/tree/canary/packages) and much more.

## Lerna & Yarn Workspaces

## Github Actions

## Typescript

## Sass
