# Meridian Pharmacy Portal – UX Design & Interactive Prototype

**Area:** UX Design · Frontend

Pharmacies that join Meridian need a portal to set up their storefront and run their delivery business day to day. The people using it are pharmacy owners, pharmacists, and technicians who are often non-technical and usually working in it between customers at a busy counter. The portal has to be fast to learn, hard to make mistakes in, and readable at a glance. Your task is to research, design, and prototype this pharmacy-facing portal.

## Core Requirements

1. **UX research and flows.** Define two personas (e.g., an independent pharmacy owner and a pharmacy technician filling orders), map their key tasks, and produce user-flow diagrams for the core journeys below.
2. **High-fidelity designs in Figma.** Design desktop screens, with tablet adaptations where relevant, for:
   - Pharmacy onboarding: business details, license verification upload, hours, delivery radius, and storefront branding
   - OTC catalog management: add/edit products, pricing, inventory, out-of-stock handling, and bulk CSV import
   - Live order queue: moving orders from New → Accepted → Packed → Out for Delivery → Delivered/Cancelled
   - Delivery tracking: driver assignment, ETA, and status
   - Storefront preview: how customers see the pharmacy's store on desktop and mobile
3. **Mini design system.** Color and typography tokens, a spacing scale, and core components (buttons, inputs, tables, status badges, toasts, and empty/loading/error states). Text and interactive elements should meet WCAG 2.1 AA contrast.
4. **Working prototype.** Build the order queue and catalog management flows as a functional front end in Next.js, TypeScript, and Tailwind CSS (shadcn/ui is welcome) using mock data or a mock API. It should be responsive across desktop and tablet.
5. **Usability check.** Test your prototype with 2–3 people (friends or classmates are fine), log your findings with severity and recommended fixes, and show what you changed as a result.

## Stretch Goals (Optional)

- Persist data with PostgreSQL and Prisma, including role-based access (owner vs. technician).
- Simulated real-time order updates (polling or WebSockets) with a clear alert for new orders.
- Keyboard shortcuts for high-volume order processing.
- An accessibility audit using Lighthouse or axe, with fixes applied.

## What to Submit

- A Figma link (view access) containing your personas, flows, design system, and screens.
- A deployed prototype link (e.g., Vercel) and the GitHub repository, with a README covering setup, key design decisions, and your AI Usage section.
- A short UX case study (in the README or a 3–6 page PDF) covering the problem, your process, your decisions, and your usability findings.
- A 5–7 minute demo video walking through your designs and prototype.
