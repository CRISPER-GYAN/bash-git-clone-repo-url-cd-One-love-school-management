# Website Audit Report: https://sms-wine-eight.vercel.app

## Scope
High-level functional and UX analysis of the deployed School Management System website, including route accessibility, authentication behavior, error handling, and deployment readiness.

## Executive Summary
The deployed site currently has a **critical routing/deployment issue**: deep links such as `/login`, `/dashboard`, `/students`, `/forgot-password`, and other direct routes return **Vercel 404 NOT_FOUND** pages when visited directly. The app appears to rely on client-side routing, but Vercel is not configured to rewrite all routes to the SPA entry point.

As deployed, the app is only reliably reachable through `/` and then navigates client-side to `/login`. This will break bookmarked pages, refreshes on sub-routes, and any route opened from external links.

Authentication UI appears to work at the form level; invalid credentials return a clear message. However, the application readiness is blocked by routing and likely environment/config hardening gaps.

---

## What Was Tested

### 1) Entry page and route handling
- Navigated to `/`.
- Verified rendered login interface and branding text.
- Tested direct route access to likely app routes:
  - `/login`
  - `/forgot-password`
  - `/dashboard`
  - `/students`
  - `/teachers`
  - `/classes`
  - `/settings`
  - `/register`

### 2) Authentication interaction
- Submitted invalid credentials via login form.
- Observed returned UI error messaging.
- Checked network result from auth endpoint.

### 3) Browser console/network health
- Collected console and request failures to detect runtime/resource problems.

---

## Findings

## Critical (P0)
1. **Deep-link routing is broken in production**
   - Visiting `/login` and other routes directly returns Vercel `404: NOT_FOUND`.
   - This indicates missing SPA rewrite/fallback in Vercel configuration.
   - Impact:
     - Refreshing any non-root route breaks the app.
     - Shared links to internal pages fail.
     - SEO and crawler route discovery are impaired.

## High (P1)
2. **Potential user flow break for “Forgot password?” and any route-based navigation**
   - Link exists in login UI, but direct route request returns 404.
   - Even if client-side navigation works in-session, users entering URL directly will fail.

3. **Console/network error noise observed**
   - Multiple 404-type resource errors were logged while probing routes.
   - This may reflect route requests, missing assets, or endpoint mismatches.

## Medium (P2)
4. **Authentication validation feedback is present but system observability likely minimal**
   - Invalid credential response is user-friendly.
   - Should still add structured telemetry and error-state instrumentation for production diagnostics.

## Low (P3)
5. **Title/metadata quality**
   - Page title observed as generic (`Lovable App`) instead of product-specific metadata.
   - Branding consistency and SEO can be improved.

---

## Recommendations

## A) Fix deployment routing immediately (P0)
For React/Vite/SPA deployment on Vercel, configure a rewrite so every non-asset path resolves to `index.html`.

Example `vercel.json`:

```json
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```

If using framework-specific build output (Next.js, etc.), use the appropriate adapter/output and avoid conflicting static hosting settings.

## B) Verify router mode and route protection
- Ensure the app uses a consistent router strategy (BrowserRouter + rewrites, or HashRouter if rewrites are impossible).
- Confirm protected routes redirect unauthenticated users without causing loop/404.
- Add dedicated 404 in-app route for unknown client paths.

## C) Strengthen auth flows
- Validate login, forgot password, reset password, and session restore end-to-end.
- Ensure Supabase env vars are correctly injected in Vercel (`VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, etc.).
- Add retry-safe error messages and loading states for network latency.

## D) Improve runtime reliability and quality gates
- Add pre-deploy checks:
  - Build + lint + typecheck
  - Smoke E2E tests for route refresh/deep-link and login flow
- Add structured logging (Sentry/LogRocket or equivalent).
- Monitor key web vitals and auth error rates.

## E) UX/content polish
- Replace generic title and metadata with school/system-specific tags.
- Ensure all critical user actions have success/error states and clear guidance.

---

## Suggested QA Test Matrix (Post-Fix)
1. Open each critical route directly in a new tab (`/login`, `/dashboard`, `/students`, `/forgot-password`) – should not return host 404.
2. Refresh each route after navigation – should remain in app.
3. Invalid login – should show non-crashing inline error.
4. Valid login – should redirect to dashboard.
5. Password reset request – should show success/failure feedback.
6. Mobile viewport check (360x800) for login and dashboard.
7. Browser compatibility: Chrome, Firefox, Safari.

---

## Prompt for AI Code Writer (Use This)

```text
You are a senior full-stack web engineer. Fix all functional faults in this School Management System web app and make it production-ready on Vercel.

Project goals:
1) Fix broken direct-route access (critical): visiting /login, /dashboard, /students, /forgot-password, etc. must load the SPA correctly in production.
2) Ensure authentication and route guards work correctly with Supabase.
3) Remove runtime 404/resource errors where possible.
4) Improve metadata, robustness, and test coverage.

Required actions:
- Inspect current framework/build setup (Vite/React or other) and router configuration.
- Add/adjust Vercel deployment config so all client-side routes rewrite to index.html (or framework-appropriate fallback).
- Ensure static assets are correctly referenced and not rewritten incorrectly.
- Implement/verify protected routes and unauthenticated redirects.
- Validate login + forgot-password flows with clear UI feedback.
- Add environment variable validation for Supabase config and fail-fast messages in development.
- Add an in-app Not Found page for unknown client routes.
- Update document title and meta description to product-specific values.
- Add automated tests:
  - Unit/integration tests for auth guard behavior.
  - E2E smoke tests for deep-link + refresh behavior on key routes.
- Add a deployment checklist in README for Vercel env vars and post-deploy verification.

Acceptance criteria:
- Opening any app route directly in production no longer shows Vercel 404.
- Refreshing any client route keeps the app functional.
- Invalid login shows user-friendly error; valid login lands on dashboard.
- Forgot-password route and flow are reachable and functional.
- CI passes lint/typecheck/tests.
- No critical console errors on initial load and primary flows.

Output format:
1) List root causes found.
2) Show exact files changed with concise diffs/explanations.
3) Provide test commands run and results.
4) Provide final deployment verification steps.
```

---

## Notes
This audit was black-box based on the deployed URL behavior and browser interaction. A follow-up white-box review of source code is recommended to pinpoint exact implementation-level fixes and security hardening.
