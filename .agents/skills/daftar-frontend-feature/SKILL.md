---
name: daftar-frontend-feature
description: Develop, modify, debug, test, or refactor Blue Daftar’s customer-facing Vue app in daftar-front, including UI components, routing, and API consumption. Exclude backoffice-only, backend-only, Keycloak-only, and DevOps-only tasks.
---

# Blue Daftar customer frontend

Work from the daftar-front root. Follow applicable instructions and read the shared `../daftar-back/AGENTS.md`. Preserve existing working-tree changes. Edit sibling repositories only when explicitly required. Keep `devOps/` outside scope unless deployment work is requested. Never change secrets, production configuration, or IntelliJ settings. Require explicit permission to commit, push, or deploy.

## Trace and plan

- Describe the customer journey, expected behavior, constraints, edge cases, and observable acceptance criteria. For bugs, capture reproduction steps and actual results.
- Trace the route in `src/router/index.js` through `src/views`, child components, props, emitted events, local state, composables, and requests. Check route parameters, direct links, history navigation, and metadata where relevant.
- Verify HTTP methods, paths, payloads, response fields, and errors against controllers and DTOs in daftar-back. For example, `ArticlesGrid.vue` loads article overviews with GET and submits filters with POST to `/v1/articles/overviews`. Axios uses `DAFTAR_BACK_BASE_URL` from root `config.js`.
- Trace existing authentication, session handling, and authorization before touching them. Preserve server-side enforcement. Never expose credentials or rely on hidden controls or route guards for authorization.
- For nontrivial changes, propose a concise plan covering affected files, repositories, dependencies, compatibility, and tests. Obtain approval before modifying application code.

## Test and implement

- Inspect scripts, dependencies, test files, and workflows first. Run available baseline tests. If integration coverage is absent, recommend browser tests against the Vue CLI app using Playwright Test, a browser binary, local server configuration, and controlled HTTP responses. Explain required dependencies and configuration before introducing them. Avoid unnecessary packages.
- Add automated integration coverage for each main journey through real user actions and visible outcomes. For example, change a filter, verify the request body and rendered cards, then exercise an empty response. If tooling is unavailable, report the coverage gap.
- Reproduce bugs with failing regression tests first. Verify changed expectations fail for the intended reason and investigate unexpected passes. For refactors, capture observable behavior before editing and keep those tests passing.
- Reuse Vue 3 single-file components, existing libraries, and nearby conventions. Follow the article components’ Options API, local state, props, and events where applicable. Check `src/components/shared`, `src/components/reusable`, and `src/composables` before adding abstractions.
- Check responsive Tailwind layouts, light and dark themes, keyboard access, focus, labels, and contrast. Preserve Arabic copy, mixed RTL/LTR text, and the global `$formatDate` convention in `src/main.js`. Exercise loading, empty, error, slow or failed connections, and stale responses where relevant.

## Verify and report

Recheck `package.json`. Run `npm run lint`, `npm run build`, and all applicable discovered test commands after implementation. Never invent commands. Review the final diff and new files, including unintended lint edits. Report affected files, customer-visible changes, cross-service impacts, check results, unverified cases, and remaining risks.
