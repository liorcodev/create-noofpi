# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [2.4.0] - 2026-12-20

### Changed

- `app/composables/useAuth.ts` is now generated with sessions, not only with session guards.
- With `--pm bun`, `--prettier` uses the built-in `bun fmt` (`format` and `format:check` scripts, `[fmt]` in a generated `bunfig.toml`) instead of Prettier, so no `prettier` dependency, `.prettierrc` or `.prettierignore`.
- With `--pm bun`, `--eslint` uses the built-in `bun lint`, configured in `bunfig.toml`. Vue files are linted by a second pass with `eslint.vue.config.js` (`vue-eslint-parser` and Babel), replacing `eslint.config.js`, `@eslint/js` and `typescript-eslint`.
- With `--pm bun`, the VS Code recommendations no longer list the ESLint and Prettier extensions. Other package managers are unchanged, and `typecheck` still uses `vue-tsc`.

## [2.3.0] - 2026-12-16

### Added

- With session guards, `app/composables/useAuth.ts` holds a commented `defineAuth()` example (`useAuth()` with `user`, `signIn` and `signOut`) to uncomment once the sign-in, sign-out and user routes exist.

### Changed

- With sessions, `server/doofpi.ts` (and the `zod` dependency) is generated in every fetch mode, not only `lfetch`, so there is a local API for signing in and out.

## [2.2.0] - 2026-12-16

### Fixed

- The Cloudflare presets' `tsconfig.json` now includes `worker-configuration.d.ts`; the replacement never matched the template before.

### Added

- With sessions, the generated `env.d.ts` has a `//session:` placeholder in `Register`, next to `//remoteRoutes:`, for typing the session.
- `--[no-]guards` and an "Add session guards?" prompt, asked after the sessions one: writes `server/middleware/00-guard.ts` (`sessionGuard()`) and `app/middleware/auth.global.ts` (`routeGuard()`), both protecting `/dashboard/**` and redirecting to `/login`. Needs sessions (default: off).

### Changed

- Generated projects depend on `noofpi` `^5.0.0` (was `^4.0.0`).

## [2.1.0] - 2026-12-06

### Changed

- Generated projects depend on `noofpi` `^4.0.0` (was `^3.0.0`).

## [2.0.1] - 2026-12-02

### Fixed

- Generated `env.d.ts` is now a module (`export {};`), so its `noofpi/runtime` declaration augments the package instead of replacing it. Before, `useSession()` and the other runtime exports lost their types. The empty `Register` interface also carries an `eslint-disable` for `no-empty-object-type`.

## [2.0.0] - 2026-12-01

### Added

- `--[no-]session` and an "Add sessions (securegeer)?" prompt: adds `securegeer` as a dependency, sets `session: true` in `noofpi.config.ts` and writes a random `NOOFPI_SESSION_SECRET` to `.env` (plus a placeholder in `.env.example`). Not available with the `github-pages` preset (default: off).

### Changed

- **Breaking:** the `docker` preset is split into `docker-node` and `docker-bun`, matching the new noofpi presets (`--preset docker` is no longer accepted). Both write `.output/Dockerfile`, for a Node or a Bun image.
- Generated projects depend on `noofpi` `^3.0.0`.

## [1.2.1] - 2026-12-01

### Changed

- Generated `env.d.ts` declares an empty `Register` interface for `noofpi/runtime`, with a `remoteRoutes` placeholder for typing remote routes.

## [1.2.0] - 2026-11-25

### Added

- `--[no-]images` and an "Add image optimization (sharp)?" prompt: adds `sharp` as a dev dependency, which noofpi needs for `?image` imports (default: off).

### Changed

- The generated Dockerfile (`--docker`) has three stages: the build, the production dependencies (`--production` / `--omit=dev` / `--prod`) and the final image, which only holds those and `.output`. It runs as the `node` / `bun` user and declares a `HEALTHCHECK`.
- With the `docker` preset, the generated `.dockerignore` no longer excludes `.output`, which that preset's Dockerfile copies.
- Generated projects depend on `noofpi` `^2.0.0`.
- Projects with Tailwind CSS (the default, and always with `--ui`) get `tailwindcss` and `@tailwindcss/vite` as dev dependencies. They are optional peer dependencies of noofpi 2, which no longer installs them itself.

## [1.1.1] - 2026-11-17

### Changed

- Starter template: `server/middleware/log.ts` replaces `app/middleware/log.global.ts`. It logs every request (pages, the doofpi API and the proxy) with its response status, method, path and duration in dev, instead of only logging navigations.

### Removed

- Starter template: `app/middleware/log.global.ts`.

## [1.1.0] - 2026-11-17

### Added

- `--preset <name>`: `node` (default), `bun`, `docker`, `cloudflare-worker`, `cloudflare-pages` and `github-pages`. Cloudflare presets add Wrangler, `wrangler.json` and a `deploy` script with typed bindings. `github-pages` is a client-only SPA (forces `dfetch`, no SSR) with a Pages deploy workflow.
- `--pm <name>` (`bun`, `pnpm`, `yarn`, `npm`), defaulting to the package manager running `create-noofpi`. Scripts, Dockerfile, CI and next steps use it.
- `--port <port>` for the dev server and the Dockerfile.
- `--[no-]devtools`, `--[no-]ui` (noofpi-ui and `theme.css`), `--[no-]eslint` and `--[no-]editor` (`.editorconfig`, VS Code recommendations).
- Prompt to rename, overwrite or cancel when the target directory is not empty, and project name validation up front.
- Starter template: example `Hint` component, `useToggle` composable, `clamp` util and a richer `log.global.ts` middleware.
- Logo, and a new favicon, in the generated project.

### Changed

- `--docker` now applies to the `node`, `bun` and `docker` presets only.
- The generated welcome page no longer calls the doofpi API (`useDoofpiFetch`).
- Generated projects depend on `noofpi` `^1.1.0`.
- `.wrangler` is in the generated `.gitignore`; `.prettierignore` also covers other lockfiles and `worker-configuration.d.ts`.
- README documents presets and the new options.

### Fixed

- The `pfetch` proxy hook (`server/proxy.ts`) no longer destructures an unused `request`, so `--fetch pfetch --eslint` projects pass `lint` out of the box.

## [1.0.0]

Initial release.

[1.1.0]: https://github.com/liorcodev/create-noofpi/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/liorcodev/create-noofpi/releases/tag/v1.0.0
