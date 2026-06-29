# next-eda-boilerplate

A production-ready Next.js 14 starter for building multi-tenant SaaS frontends with pluggable auth, payments, and cloud hosting.

It ships with tenant subdomain detection and routing handled in middleware, an OIDC client abstracted behind a single interface so you can swap Okta, Auth0, or Cognito without touching application code, and a typed API client that automatically attaches JWTs and tenant headers to every request. Payment UI is similarly abstracted behind a pluggable interface with a Stripe.js implementation included.

The App Router structure separates public tenant-scoped pages, protected admin routes, and the operator console into distinct route groups from the start. Shared hooks (`useAuth`, `useTenant`, `usePayment`) keep auth and tenant state out of component logic.

## Core features

- Tenant subdomain detection and routing via middleware
- Pluggable OIDC client (Okta, Auth0, Cognito, Keycloak)
- Typed API client with automatic JWT + tenant header attachment
- Pluggable payment UI (Stripe.js implementation included)
- App Router route groups: public, auth-protected, operator console
- Shared hooks: useAuth, useTenant, usePayment
