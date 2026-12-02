# ArlenFluffyPlush

This project was generated using [Angular CLI](https://github.com/angular/angular-cli) version 21.2.10.

## Development server

To start a local development server, run:

```bash
ng serve
```

Once the server is running, open your browser and navigate to `http://localhost:4200/`. The application will automatically reload whenever you modify any of the source files.

## Code scaffolding

Angular CLI includes powerful code scaffolding tools. To generate a new component, run:

```bash
ng generate component component-name
```

For a complete list of available schematics (such as `components`, `directives`, or `pipes`), run:

```bash
ng generate --help
```

## Building

To build the project run:

```bash
ng build
```

This will compile your project and store the build artifacts in the `dist/` directory. By default, the production build optimizes your application for performance and speed.

## Running unit tests

To execute unit tests with the [Vitest](https://vitest.dev/) test runner, use the following command:

```bash
ng test
```

## Running end-to-end tests

For end-to-end (e2e) testing, run:

```bash
ng e2e
```

Angular CLI does not come with an end-to-end testing framework by default. You can choose one that suits your needs.

## Deployment (Vercel)

Every request is served by the SSR function: `vercel.json` rewrites all paths to
`api/ssr.mjs`, which hands them to the Express app built from `src/server.ts`.
Static files in `dist/Arlen-Fluffy-Plush/browser` are matched _before_ the
rewrite, and that ordering is the thing to keep in mind here — a rewrite cannot
reclaim a path the static layer has already answered.

`npm run build` therefore deletes `index.csr.html` from the browser output, in
the `postbuild` script. Left in place, Vercel's static layer treats it as the
root index document and answers `/` with it: an empty `<app-root></app-root>`
under a 200, while every other path reached the function and behaved correctly.
That made the breakage invisible on all but the one URL that matters most —
the generated sitemap lists `/` at priority 1.0 and names it `x-default` in
every hreflang set, so crawlers were pointed at a blank page while the rendered
homepage sat at `/uk` and `/en`. Setting `"framework": null` was tried first and
did _not_ fix it; the mapping does not come from the Angular framework preset.
The key is kept anyway, so that no preset route can start competing for the
root, and so the behaviour does not depend on the Framework Preset configured
in the Vercel dashboard.

Deleting the file costs nothing. Angular embeds its own copy of the client-side
shell in the server bundle (`server/assets-chunks/index_csr_html.mjs`, reached
through `angular-app-manifest.mjs`), which is what the engine serves if it ever
has to fall back to client rendering, and `express.static` is mounted with
`index: false` so it never served the file at `/` either. It is removed in
`postbuild` rather than in `vercel.json`'s build command so that a local build
produces the same output as a deployed one; a bare `ng build` skips the hook.

The root is a redirect, not a page: there is no prefix-less homepage. The
middleware in `src/server.ts` answers `/` with a 302 to `/uk` or `/en`, choosing
by `?lang=`, then the `language` cookie, then `Accept-Language`, and sets
`Vary: Accept-Language, Cookie` so caches do not serve one visitor's language to
another. After a deploy, that is what to check:

```bash
curl -sI https://www.koshenya.com/ | grep -i 'HTTP/\|location'
# expected: 302 + Location: /uk or /en  — NOT 200
```

A 200 with a ~23 KB body means the shell is back in the static output and the
rewrite is being bypassed again.

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.
