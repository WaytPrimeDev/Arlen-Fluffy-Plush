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
Static files in `dist/Arlen-Fluffy-Plush/browser` are matched first, before the
rewrite, which is the one thing to keep in mind when changing that file.

`"framework": null` is load-bearing and must stay. With the Angular preset
active, Vercel adds a single-page-app fallback route of its own that answers `/`
with the static `index.csr.html` shell — an empty `<app-root></app-root>` under
a 200. Every other path reached the function and behaved correctly, so the
breakage was invisible except on the one URL that matters most: `/` is what the
sitemap advertises as `x-default`, so crawlers were pointed at a blank page
while the rendered homepage sat at `/uk` and `/en`. The key is set to `null`
rather than removed, because an absent key falls back to the Framework Preset
chosen in the Vercel project settings, which is where the preset came from in
the first place.

The root is a redirect, not a page: there is no prefix-less homepage. The
middleware in `src/server.ts` answers `/` with a 302 to `/uk` or `/en`, choosing
by `?lang=`, then the `language` cookie, then `Accept-Language`, and sets
`Vary: Accept-Language, Cookie` so caches do not serve one visitor's language to
another. After a deploy, that is what to check:

```bash
curl -sI https://www.koshenya.com/ | grep -i 'HTTP/\|location'
# expected: 302 + Location: /uk or /en  — NOT 200
```

A 200 with a 21 KB body means the preset is back and the rewrite is being
bypassed again.

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.
