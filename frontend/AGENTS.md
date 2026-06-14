# AGENTS.md

## Architecture Overview
This is a Vue 3 SPA using Vite, PrimeVue UI library, and TailwindCSS for styling. Authentication is JWT-based with role-based routing. Key components:
- **Pages**: Auto-generated routes from `src/pages/` structure (e.g., `/u/auth/login` maps to `src/pages/u/auth/login/index.vue`)
- **Services**: Singleton classes for HTTP (`httpClient.ts` auto-adds Bearer tokens), JWT management, and business logic
- **State**: Pinia stores (e.g., `stores/user.ts` for language preference)
- **i18n**: Typed internationalization with generated schemas from `src/locales/*.json`

## Key Patterns
- **Authentication**: JWT stored in localStorage; `router.beforeEach` checks token validity and role permissions via `definePage({ meta: { allowedRoles: [Roles.Admin] } })`
- **HTTP Requests**: Use `httpClient` singleton; it automatically includes Authorization header (e.g., `authHttpService.login(login, password)` returns AxiosResponse)
- **Notifications**: `useToast()` for UI feedback; `useMessageNotifier()` composable for i18n-aware error/success messages
- **Events**: `emitter.ts` (mitt-based) for cross-component communication (e.g., language changes update `document.documentElement.lang`)
- **Types**: Branded types like `Id` for type safety; generated i18n types from `pnpm generate:i18n`

## Developer Workflows
- **Dev Server**: `pnpm dev` starts HTTPS on localhost:5205, proxies `/api` to `VITE_API_PROXY_URL`
- **Build**: `pnpm build` runs type-check + production build with custom chunking (PrimeVue, Vue, vendor separated)
- **Linting**: `pnpm lint` runs oxlint + ESLint with auto-fix; pages allow single-word component names
- **Formatting**: `pnpm format` uses Prettier on `src/`
- **i18n**: Edit `src/locales/*.json`, run `pnpm generate:i18n` to update types

## Conventions
- **Imports**: `@/` alias for `src/`; auto-import PrimeVue components via resolver
- **Roles**: Enum in `constants.ts` (Admin, User); role in JWT payload
- **Logout**: Clears localStorage and reloads page (no server call)
- **Dark Mode**: Supported via PrimeVue theme options (`.app-dark` selector)
- **Error Handling**: Console log errors in `useMessageNotifier`; JWT expiration auto-invalidates token</content>
<parameter name="filePath">C:\Users\damir\RiderProjects\GroupTrainReg\frontend\AGENTS.md
