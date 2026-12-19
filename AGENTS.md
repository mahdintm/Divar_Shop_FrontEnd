# AGENTS.md — Divar Shop FrontEnd

## Project context (verified from README.md and package.json)
- This repository is the Nuxt.js 2 front end for Divar Shop.
- It uses Nuxt 2.15.x and Vue 2.7.x, with npm scripts for development, build, start, generate, and Prettier-based linting.
- The development server defaults to port 3000.
- The app communicates with the BackEnd and CDN through `SERVER_URL` and `SERVER_CDN_URL`; do not assume production service availability in local tests.

## Working rules
1. Read the relevant Vue components, pages, layouts, store/modules, plugins, middleware, and `nuxt.config.js` before changing behavior. Confirm actual paths before relying on them.
2. Preserve the existing Nuxt 2 / Vue 2 architecture and dependency compatibility. Do not migrate to Nuxt 3, Vue 3, or upgrade major dependencies unless explicitly requested.
3. Make the smallest coherent change. Avoid unrelated formatting, dependency churn, broad refactors, or generated-file changes.
4. Follow existing component conventions, naming, formatting, and state-management patterns.
5. For UI work, check responsive behavior, accessibility, loading/empty/error states, and existing RTL/Persian layout conventions where present.
6. Treat API responses as untrusted. Validate and safely render user-controlled values; do not introduce unsafe HTML rendering.
7. Do not hard-code credentials, tokens, private URLs, or user data. Never print secret values from local environment files. Do not commit `.env` or secret files.
8. Do not modify backend or CDN behavior from this repository. If a change requires a service contract update, describe the required coordinated change separately.
9. Do not deploy or make requests that mutate production data.

## Validation
- Install dependencies with `npm ci` when a compatible lockfile exists; otherwise inspect the repository state before choosing an install command.
- Available scripts (confirmed in `package.json`): `npm run dev`, `npm run build`, `npm run start`, `npm run generate`, `npm run lint`, and `npm run lintfix`.
- Prefer `npm run lint` and the narrowest relevant build/check. `npm run lintfix` rewrites formatting; do not run it unless formatting changes are explicitly intended.
- Report exactly which checks ran and their actual results. Do not claim a test suite exists or passes unless verified.

## Git safety
- Work only on the currently checked-out task branch. Before editing, verify the branch and working tree.
- Never edit the default branch (`main`) directly. If currently on `main`, stop and ask for a task branch.
- Do not force-push, merge, deploy, or rewrite Git history.
- Local commits on the task branch may be prepared only as requested. Ask before pushing or opening a pull request unless the user has explicitly authorized that operation for the current task.
