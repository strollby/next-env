---
"@strollby/next-env": minor
---

Initial release of `@strollby/next-env`.

- Define and validate environment variables in a root-level `env.ts` using any Standard Schema validator.
- Typed getters for `server`, build-time `client`, and runtime `runtime` variables, with support for coercions, transforms, and the `json()` helper.
- `RuntimeEnvScript` component to inject `RUNTIME_PUBLIC_*` variables into the browser at request time.
- `next-env check` CLI to validate all declared variables against `process.env`.
