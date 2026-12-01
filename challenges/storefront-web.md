# Meridian Storefront Web – Multi-Tenant Pharmacy Storefront in React

**Area:** Frontend (Web)

Every pharmacy on Meridian gets its own online storefront: the same underlying platform, but with its own name, colors, logo, catalog, prices, and delivery area. For many customers, this storefront is their first impression of the pharmacy, so it has to be fast, easy to use on a phone, and accessible to everyone, including older customers and people who use screen readers. Your task is to build the customer-facing web storefront.

## Core Requirements

1. **Multi-tenancy and theming.** One codebase serves at least three pharmacies, selected by subdomain or path (e.g., /store/sunrise-pharmacy), each with its own branding (theme tokens), catalog, prices, and hours.
2. **Customer journey.** Browse and search OTC products by category, product details, cart, checkout with a mock payment step, delivery-address entry with a delivery-area check, and an order-tracking page with a status timeline.
3. **API.** A Node.js/Express API with MongoDB (or a mock API) for stores, products, inventory, and orders. Out-of-stock items cannot be added to the cart.
4. **Responsive, accessible design.** Mobile-first layouts built with Tailwind CSS that meet WCAG 2.1 AA (keyboard navigation, visible focus states, labels, and color contrast) and still work at 200% zoom.
5. **Performance and SEO.** Lighthouse scores of at least 90 for performance, accessibility, and SEO on the product listing and product detail pages, with an explanation of what you did to get there (code splitting, image optimization, caching, metadata).
6. **Testing and deployment.** Component and end-to-end tests (e.g., Vitest and Playwright) for the key flows, and a live deployment (e.g., Vercel).

## Stretch Goals (Optional)

- Server-side rendering or static generation (e.g., Next.js) for product pages.
- An installable PWA with an offline-cached catalog.
- Spanish localization.
- Saved addresses and one-click reordering from order history.

## What to Submit

- A deployed link and a GitHub repository with a README covering setup, the architecture, your multi-tenancy approach, your state-management choice, and your AI Usage section.
- Lighthouse reports for the main pages.
- A 5–7 minute demo video showing at least two differently branded storefronts and the full customer journey.
