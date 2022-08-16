There are a lot of active initiatives in Spectacle-land. I'd like to roughly document some near-terms goals and a roadmap for the Spectacle project.

## Monorepo/Infrastructure

One active initiative is converting the `spectacle` repo into a monorepo using `pnpm`, `wireit`, and `changesets` (almost done!).

- [pnpm migration PR](https://github.com/FormidableLabs/spectacle/pull/1139) ✅ 
- [changesets PR](https://github.com/FormidableLabs/spectacle/pull/1143) ✅ 
- wireit: _in progress_ ⚪ 

Once this tooling is in place, we can begin to migrate other spectacle-related repos into the monorepo, including [`spectacle-cli`](https://github.com/FormidableLabs/spectacle-cli) and [`spectacle-mdx-loader`](https://github.com/FormidableLabs/spectacle-mdx-loader).

## `create-spectacle`

We plan to split the boilerplate generation out of the existing `spectacle-cli` package into a new package `create-spectacle`. This will allow us to instantiate a spectacle project via:

```shell
yarn create spectacle
npm create spectacle
pnpm create spectacle
``` 

We also want to have support for creation options being passed via flags, and via an interactive console prompt. 

This batch of work requires the following:

- Initial setup of `create-spectacle` ✅ 
- Automate the testing of generated projects [#1146](https://github.com/FormidableLabs/spectacle/issues/1146), completed via [#1185](https://github.com/FormidableLabs/spectacle/pull/1185) ✅
- Publishing `create-spectacle` and ensuring `yarn create spectacle` etc. work properly. ✅
- Force flag for (optionally) clobbering existing directory. ✅ via [#1195](https://github.com/FormidableLabs/spectacle/pull/1195)
- Interactive prompts for options. ✅ via [#1195](https://github.com/FormidableLabs/spectacle/pull/1195)
- Generate READMEs for created projects [#1196](https://github.com/FormidableLabs/spectacle/issues/1196). ✅ via [#1200](https://github.com/FormidableLabs/spectacle/pull/1200)
- MDX support ❌ [#1198](https://github.com/FormidableLabs/spectacle/issues/1198)

## `spectacle-cli`

We plan to migrate [`spectacle-cli`](https://github.com/FormidableLabs/spectacle-cli) into the monorepo. This work has not yet started. We plan to also slim the `spectacle-cli` down to just being responsible for spinning up markdown presentations without having to create a whole new spectacle project on your machine. E.g., `npx spectacle-cli slides.mdx`.

This requires the following work:

- Migration of `spectacle-cli` to the monorepo ❌ [#1174](https://github.com/FormidableLabs/spectacle/issues/1174)
- Ensuring changesets publishing works as expected. ❌ [#1175](https://github.com/FormidableLabs/spectacle/issues/1175)
- Drop boilerplate-generation functionality from `spectacle-cli`. ❌ [#1176](https://github.com/FormidableLabs/spectacle/issues/1176)

## `spectacle-mdx-loader`

Similar to `spectacle-cli`, we want to migrate [`spectacle-mdx-loader`](https://github.com/FormidableLabs/spectacle-mdx-loader) into the monorepo. This will require a similar process as the CLI migration.

- Initial setup of the `mdx-loader` in the monorepo and migrate existing code. ❌ [#1178](https://github.com/FormidableLabs/spectacle/issues/1178)
- Ensuring changesets publishing works as expected. ❌ [#1179](https://github.com/FormidableLabs/spectacle/issues/1179)

## Documentation

Ryan Srofe is working on updating our existing documentation to use Docusaurus and be branded more on-brand with Formidable. We'd love to see the docs overhauled to be sexier, and more streamlined so that it's easier to tell how to get up and running with Spectacle.

- Migration to docusaurus ⚪ 
- Large docs update to incorporate changes to the CLI/create-spectacle and streamline the getting-started guide. I envision a somewhat significant overhaul to the documentation that will take its own set of considerations. ❌

## Upcoming Features

- We recently added [SlideLayout helpers](https://github.com/FormidableLabs/spectacle/pull/1123) to streamline the creation of some common slide layouts. We'd like to vastly expand that list of slide layouts.
- ...