# AGENTS.md

## Project

osm-pt-ngx-leaflet is a browser-based editor for public transport routes on OpenStreetMap
(Angular + Leaflet), usable on desktop and mobile. Default branch is `develop`.
Maintainer: dkocich. MIT licensed.

## Stack and versions

- Angular 16.2 (`@angular/*` `~16.2.8`, CLI `~16.2.5`), TypeScript `~5.1.6`, RxJS `~7.8.1`, zone.js `~0.13.1`
- Leaflet 1.9.4, Bootstrap 5.3.2, `ngx-bootstrap` `~11.0.2`, `ngx-toastr`, `@ngx-translate`
- State: Redux (`redux` 4.2.1, `redux-logger`); local storage via Dexie (`src/database/dexiedb.ts`)
- OSM access: `osm-auth`, `osmtogeojson`, Overpass API (`src/services/overpass.service.ts`)
- Styles: component `.less` files plus `src/styles.css` and `src/styles/main.less`
- Node: `engines.node` is `22` in `package.json`; the Dockerfile builds with `node:20`
- Package manager: `pnpm-lock.yaml` is the only lockfile tracked in git (commit "build: pnpm, sentry, eslint, stylelint"),
  but the README and Dockerfile still say `npm install` / `npm ci`. Prefer `pnpm` and do not commit a second lockfile.

## Toolchain state (read this first)

The toolchain is old and partly inconsistent. Do not assume anything works until you have run it.

- Angular 16 is end-of-life. TypeScript 5.1, Karma, and Protractor-era tooling are all dated.
- `@angular-eslint/*` is `19.0.2` while Angular is 16, and `@typescript-eslint` is `^7`; versions are mismatched.
- `angular.json` has no `lint` target, so `ng lint` (and `npm run lint`, `lint:fix`) cannot work as written.
  `npm run lint:all` calls `eslint` directly and is the one lint script that does not depend on Angular.
- `angular.json` points `ng test` at `src/tsconfig.spec.json`, which does not exist, and `ng e2e` at
  `e2e/protractor.conf.js`, which does not exist. `karma`, `karma-jasmine` and `protractor` are not in
  `package.json`. Treat `npm test` and `npm run e2e` as not working until fixed.
- `src/` still imports `@angular-redux/store`, which is not in `package.json` (removed in "build: remove tslint; ngredux").
  The app may not compile on `develop`. Verify with a build before relying on it.
- There is no CI workflow in the repo (no `.github/workflows`, no `.travis.yml`); the README badges are stale.
- `tsconfig.json` is not strict. `prettier` is configured through ESLint but is not listed in `package.json`.

## Commands

All taken from `package.json` scripts. None were run while writing this file.

- Install: `pnpm install` (README says `npm install`)
- Dev server: `npm start` (`ng serve --port=4200`, then open `http://localhost:4200/`)
- Dev server with HMR: `npm run ngstart-hmr`
- Build: `npm run build` (`ng build`); output goes to `public/osm-pt-leaflet-ngx` (gitignored)
- AOT build: `npm run ngbuild`
- Lint: `npm run lint:all` (eslint over `src/**/*.ts`); autofix with `npm run lint:all:fix`
- Style lint: `npm run stylelint`
- Unit tests: `npm test` (`ng test`, Karma/Jasmine, needs Chrome); known broken, see above
- E2E: `npm run e2e`; known broken, see above

If a command fails because of the problems listed above, report it. Do not "fix" the toolchain as a side effect
of an unrelated task; propose it as its own change.

## Directory map

- `src/main.ts`, `src/app.module.ts`, `src/polyfills.ts`: bootstrap and root module
- `src/components/`: Angular components, one folder each (`app`, `auth`, `beginner`, `editor`, `expert`, `lang`,
  `modal`, `navigator`, `route-master-wizard`, `route-wizard`, `settings`, `sidebar`, `toolbar`, `transporter`, `tutorials`)
- `src/services/`: injectable services (`map`, `overpass`, `edit`, `auth`, `db`, `geocode`, `process`, `storage`, ...)
  and `tutorials.json`
- `src/store/`: Redux store (`model.ts`, `reducers.ts`, `epics.ts`, `module.ts`, `app/actions.ts`, `app/reducer.ts`)
- `src/core/`: shared interfaces and classes (`ptStop`, `ptRelation`, `osmElement`, `utils.class.ts`, ...)
- `src/database/dexiedb.ts`: Dexie (IndexedDB) schema
- `src/environments/`: `environment.ts`, `environment.prod.ts`, `environment.hmr.ts`
- `src/pipes/`, `src/styles/`, `src/assets/`: pipes, styles, static assets
- `test/main.spec.ts`, `e2e/src/app.po.ts`: the only test files in the repo
- `Dockerfile`, `nginx-custom.conf`: container build and nginx serving
- `.github/`: contributing guide, PR and issue templates, `dependabot.yml`

## Conventions

- Language: TypeScript with Angular decorators; templates are `.html`, component styles are `.less`.
- Formatting: `.editorconfig` (UTF-8, 2 spaces, final newline, trimmed trailing whitespace, single quotes in `.ts`). Prettier rules are enforced
  through ESLint (`plugin:prettier/recommended`); run `npm run lint:all:fix` instead of hand-formatting.
- ESLint (`.eslintrc`) downgrades `no-explicit-any`, `ban-types`, `ban-ts-comment` to warnings, so warnings are expected;
  do not add new `any` or `@ts-ignore` without a reason.
- Naming: files are `name.type.ts` kebab-case (`map.service.ts`, `app.component.ts`); classes `PascalCase`;
  interfaces in `src/core` use `*.interface.ts` and Redux state uses an `I` prefix (`IAppState`); component selector prefix `app`.
- Imports are relative paths; one component per folder with `.ts`, `.html`, `.less` side by side.
- Commits: Conventional Commits style, lowercase type and scope, short subject. Recent history:
  `chore: cleanup eslint deps - codelyzer, plugin prefer arrow`, `build: pnpm, sentry, eslint, stylelint`,
  `ci: del heroku config unused angular json props`, `style: run eslint fix`, `build(deps-dev): bump ...`.
  `.github/CONTRIBUTING.md` also asks for an issue reference (`#1234`) on non-trivial commits.
- Dependabot ignores patch and major updates (`.github/dependabot.yml`), so do not bump majors casually.

## Never do

- Never push to `develop` or `master`. Work on a branch and open a pull request against `develop`.
- Never commit secrets: `.env*`, API keys, OSM OAuth credentials, Sentry DSNs or tokens, credentials files.
  Do not print or quote them either. `src/environments/*.ts` hold configuration; keep real keys out of them.
- Never edit generated or vendored output: `public/`, `dist/`, `node_modules/`, `coverage/`, or lockfiles by hand.
  Change `pnpm-lock.yaml` only through the package manager, and do not add `package-lock.json`.
- Never force-push, rewrite published history, or skip hooks.
- Never write against the live OSM API with test data. Use the OSM dev server or mocks.
- Never invent commands. If you cannot verify how to build or test something, say so.
