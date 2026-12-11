# Project memory

## Product intent & audience

- E-commerce storefront (clothing/shoes shop) built with Vite + React + Tailwind + lucide-react.
- Fully database-backed via Supabase (project: gaxkksakfuaobfgovazl); no mock/dummy data layers in use.
- Targets end-user shoppers browsing categories/products, plus an admin dashboard for catalog management.
- Prices displayed in KES — audience likely Kenyan market.

## Brand personality & voice

- Inferred standard e-commerce tone; no explicit brand voice established yet.

## Visual design & UX direction

- Product photos are real external image URLs (not placeholders).
- Key surfaces: home page, shop page with category filters, product detail pages, admin dashboard.
- Empty/paused DB states can render as a blank-looking store; keep seed data present and handle connectivity failures gracefully.

## Decisions, constraints & rationale

- Data model: 4 main categories (Men, Women, Kids, Shoes) with sub-categories (10 total); 22 products; 22 size/color variants; 0 orders.
- Products include photos, descriptions, prices (KES), ratings, tags, and sale prices on select items.
- Supabase publishable key now lives in environment configuration as the single source of truth; hardcoded fallback key was removed — missing key yields a clear error instead of silent failure.
- Root-cause history: "connection failure" symptoms were (1) an empty database, then (2) a paused Supabase free-tier project. Supabase pauses projects after ~1 week of inactivity; restoring from the dashboard recovers everything with no data loss.
- RLS/security audit: admin actions (add/edit/delete products) are currently unprotected — any visitor could modify the catalog. Flagged to user; to be locked down before launch.

## Open questions & assumptions

- Assumed catalog content was acceptable as seeded defaults; user may want their own inventory.
- Admin dashboard auth/roles are not yet configured — tied to the unprotected admin-actions finding.
- Deployment environment should ensure the Supabase publishable key env var is set; unverified whether user has done this.
- Whether user wants help hardening RLS policies before launch remains open.