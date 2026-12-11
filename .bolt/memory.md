# Project memory

## Product intent & audience

- E-commerce storefront (clothing/shoes shop) built with Vite + React + Tailwind + lucide-react.
- Fully database-backed via Supabase; no mock/dummy data layers in use (a dummyjson helper exists but is dead code).
- Targets end-user shoppers browsing categories/products, plus an admin dashboard for catalog management.
- Prices displayed in KES (Kenyan Shillings) — audience likely Kenyan market.

## Brand personality & voice

- Inferred standard e-commerce tone; no explicit brand voice established yet.

## Visual design & UX direction

- Product photos are real external image URLs (not placeholders).
- Key surfaces: home page, shop page with category filters, product detail pages, admin dashboard.
- Empty states exist (e.g., "No categories yet") — empty DB can render as a blank-looking store; keep seed data present.

## Decisions, constraints & rationale

- Data model: 4 main categories (Men, Women, Kids, Shoes) with sub-categories (6 total, e.g., Men's Clothes, Women's Shoes, Kids' Sneakers); 22 products; 22 size/color variants for shirts, sneakers, heels.
- Products include photos, descriptions, prices (KES), ratings, tags, and sale prices on select items.
- Supabase client may fall back to hardcoded values when env vars are missing; migrations/policies/grants verified healthy.
- Root-cause lesson: "connection failure" symptoms were actually an empty database — verify data presence before assuming connectivity issues.
- App relies on `.env`-style Supabase env vars when available; no `.env` file existed at seed time.

## Open questions & assumptions

- Assumed catalog content (categories, product names, pricing) was acceptable as seeded defaults; user may want their own inventory.
- Whether admin dashboard auth/roles are configured is unverified.
- Whether Supabase env vars should be formally set in the deployment environment remains open.