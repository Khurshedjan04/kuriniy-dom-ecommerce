@AGENTS.md

# AGENTS.md — Kuriniy Dom

Context file for AI coding agents (GitHub Copilot agent, Claude, etc.) working on this repo.
Read this before making structural changes, adding dependencies, or generating new pages/components.

---

## 1. Project Overview

**Kuriniy Dom** is an e-commerce website for a local shop selling:
- **Chicken/meat products**: whole chicken, wings, breast, back, neck, leg
- **Grocery products**: spices, canned goods, sauces, snacks, cleaning products, drinks

This is a small business site for a local shop (not a large-scale marketplace). Prioritize simplicity, maintainability, and fast load times over enterprise-scale architecture.

**Status:** Early scaffolding phase. Folder structure and empty route placeholders exist. No real data, styling, or business logic implemented yet.

---

## 2. Tech Stack

| Layer | Choice | Notes |
|---|---|---|
| Framework | Next.js (App Router) | Created via `create-next-app@latest --typescript --tailwind --app --eslint` |
| Language | TypeScript | Strict mode — do not introduce `any` without justification |
| Styling | Tailwind CSS | No CSS-in-JS, no separate SCSS files unless discussed |
| Product/content data | **TBD — currently local JSON placeholder** | Plan: start with local JSON (`src/lib/data/`) for MVP, migrate to Sanity CMS later once UI is approved. Do not wire up a CMS or database until explicitly instructed. |
| Cart state | Zustand (planned, not yet installed) | Do not install until cart logic work begins |
| Auth | Not implemented yet | Only needed if/when an admin panel is built |
| Payments | **None for MVP.** Order flow is: cart → order summary → submit via WhatsApp/Telegram/phone. Do not integrate Click, Payme, Stripe, or any payment gateway unless explicitly requested. |
| Deployment target | Vercel | Keep builds Vercel-compatible (no Node-only APIs incompatible with edge/serverless unless configured) |

**Do not add new dependencies without flagging it in the response.** If a task seems to require a new package, state that first rather than installing silently.

---

## 3. Folder Structure

All routing and source code lives under `src/`. **There must be only ONE `app/` directory — under `src/app`.** A duplicate root-level `app/` folder from initial scaffolding was identified as a bug and should not exist. If you ever see both `/app` and `/src/app`, stop and flag it — do not silently merge or delete without confirmation.

```
src/
├─ app/
│  ├─ layout.tsx              # Root layout — nav, footer, fonts, metadata
│  ├─ page.tsx                 # Home
│  ├─ globals.css
│  ├─ catalog/
│  │  ├─ page.tsx              # Catalog listing (chicken products + groceries)
│  │  └─ [slug]/page.tsx       # Single product page
│  ├─ promotions/page.tsx
│  ├─ blog/
│  │  ├─ page.tsx              # Blog listing
│  │  └─ [slug]/page.tsx       # Single post
│  ├─ about/page.tsx
│  ├─ contact/page.tsx
│  ├─ cart/page.tsx
│  └─ api/
│     ├─ contact/route.ts      # Contact form submission handler
│     └─ order/route.ts        # Order submission handler (WhatsApp/Telegram send)
│
├─ components/
│  ├─ layout/        # Navbar, Footer, MobileMenu
│  ├─ home/           # Hero, FeaturedCategories, PromoBanner, Testimonials
│  ├─ catalog/         # ProductCard, ProductGrid, CategoryFilter, ProductDetail
│  ├─ cart/             # CartItem, CartSummary
│  └─ ui/                # Generic/reusable: Button, Badge, etc.
│
├─ lib/
│  ├─ types.ts        # Product, Category, Order, BlogPost types
│  ├─ utils.ts
│  └─ data/            # Local JSON placeholder data (temporary, pre-CMS)
│
└─ store/
   └─ cartStore.ts     # Zustand cart state (not yet implemented)
```

---

## 4. Navigation (fixed — do not change without discussion)

```
Home | Catalog | Promotions | About Us | Blog | Contact | [Cart icon]
```

- **Catalog** has two top-level categories: **Chicken Products** and **Groceries**.
- **About Us** (`/about`) is static content (shop story, hours, location).
- **Blog** (`/blog`) is dynamic content (recipes, shop news, promos) — separate route from About, even though they're grouped in nav copy.

---

## 5. Conventions

- **Components**: PascalCase filenames, one component per file, default export matches filename.
- **Pages**: Server Components by default. Only use `"use client"` when the component needs interactivity (state, event handlers, browser APIs).
- **Types**: All shared types live in `src/lib/types.ts`. Do not redefine `Product`/`Category`/`Order` shapes locally in components.
- **Styling**: Tailwind utility classes directly in JSX. No inline `style={}` unless dynamic values require it.
- **Imports**: Use the `@/` path alias (maps to `src/`) instead of relative `../../../` chains.
- **Commits/PRs**: Keep scaffolding, logic, and styling changes in separate, reviewable chunks where possible.

---

## 6. Current Priorities (update this section as work progresses)

- [x] Initial Next.js app created
- [x] Route/folder scaffolding created under `src/app`
- [ ] **Fix duplicate `app/` directory bug** (root `/app` vs `/src/app`) — resolve before further work
- [ ] Define `types.ts` (Product, Category, Order, BlogPost)
- [ ] Create placeholder product JSON data
- [ ] Build Navbar + Footer (real, not placeholder)
- [ ] Build Home page sections
- [ ] Build Catalog listing + filtering
- [ ] Build Product detail page
- [ ] Build Cart page + Zustand store
- [ ] Build Contact form + `/api/contact` handler
- [ ] Build Order submission flow + `/api/order` handler

---

## 7. Things NOT to do without explicit instruction

- Don't add a payment gateway.
- Don't add authentication/admin panel.
- Don't switch CSS frameworks away from Tailwind.
- Don't restructure the `app/` routing without flagging it first.
- Don't install new npm packages silently — mention it.
- Don't invent business details (pricing, delivery areas, shop hours) — leave as clearly marked placeholders (`TODO: confirm with client`) until real content is provided.