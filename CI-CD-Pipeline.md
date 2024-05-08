# The CI/CD Pipeline

See also [admin/cipipeline](https://github.com/20-20REENVISIONED/Refactored-fortune-teller/tree/main/admin/cipipeline).

## Overview

There are currently 3 [Github Actions workflows](https://docs.github.com/en/actions/using-workflows/about-workflows) automatically running. You can see the files defining these workflows in [.github/workflows](https://github.com/20-20REENVISIONED/Refactored-fortune-teller/tree/main/.github/workflows):

`main.yml` (Lint, Check Format, and Generate JSDocs) which runs on `push`:

- `lint_check`: Does a linting check by running [ESLint](https://eslint.org/) on the entire directory
- `format_check`: Checks that all of the code has been formatted via [Prettier](https://prettier.io/).
- `jsdocs`: Generates documentation using JSDOCs and commits them to the `JSDOCs` folder.

`pages-build-deployment` (this is part of github and you won't see an associated `yml` file in the directory. Our current setup should match what's shown [here](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#publishing-from-a-branch) in the Github Docs) which runs on `push` to the `main` branch:

- Automatically deploy the entire repo to https://20-20reenvisioned.github.io/Refactored-fortune-teller/ .

`testing.yml` (Post Pages Deployment Testing ) which runs after `pages-build-deployment` is completed:

- `testing`: Runs [Jest](https://jestjs.io/) tests on the live Github pages website. Currently these are some E2E test and integration tests.


***

In addition there is one more Github workflow which you can trigger manually:

`format.yml` (Auto-format code with Prettier): 

- Actually formats the code using Prettier. This will modify the repo and code, adding another commit titled `Auto-format` with the author being `tpowell`. 

## Known Bugs/Problems

- Jest tests are only run on the live website which is deployed from main after deployment. This means there is no automated testing for any other branches and the tests only run after something potentially breaking is live and visible to the public.

- When there is nothing to format when running the `Auto-format code with Prettier` action (because everything is formatted already), it exits with status code 1 (failure) causing us to see a sad `❌`. Really we should exit with status code 0 (success) in such a case and get a `✅`.

- `main.yml`,`testing.yml` and `format.yml` are running using depreciated versions of Node.js.