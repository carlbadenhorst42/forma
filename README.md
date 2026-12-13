# Forma · Swiss-Brutalist Astro starter

Use Node 24 and npm at the workspace root. The lockfile pins Astro 6.4.8. Both apps render static HTML and serve Inter locally. No account, credentials or external font service are needed.

## Run

```sh
npm ci
npm run dev
```

Follow the address Astro prints. Visit /foundations/, /components/ and /start/. In another terminal run `npm run starter` for the independent example site. The apps can use different ports.

## Build a site

1. Keep the two local packages in the workspace. Edit `apps/starter/src/pages/index.astro` and use that app as the starting point. It builds without the documentation app. Copying the starter directory alone leaves out its local dependencies.
2. Import `@forma/tokens/index.css` once in the document shell. Copy the desired example from a component page. Merge its imports into the existing Astro frontmatter and place the markup in the body.
3. Change shared colours, type, spacing and shadow variables in `packages/tokens/index.css`. To customise just the starter, override role variables such as `--signal` or `--offset` on its body. Set `--span` on a direct grid child at the required breakpoints. The grid defaults to 4, 8 and 12 columns from 0, 768 and 1200px.
4. Run `npm run build -w starter` and `npm run preview -w starter`. The static output is in `apps/starter/dist`. The docs use root-relative paths. Serve each app at its own origin root.

## Extend the library

Add a typed Astro file in `packages/components` and export it from index.ts. Add an example with the same filename in `apps/docs/src/examples` and register its name, group, slug, slot and props in `apps/docs/src/library.ts`. The reference page renders that example and reads its source for the copy button. Keep the displayed props and defaults in sync with the component. Use local scripts only where native behaviour needs enhancement.

## Verification

```sh
npm run format:check
npm run check
npm run build
npm run preview
```

The last command previews the documentation. The component workspace has no standalone pages, so Astro may report a missing pages directory during checks. See [verification notes](VERIFICATION.md) for the browser checks and limits.

