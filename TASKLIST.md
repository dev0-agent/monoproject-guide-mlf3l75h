# Task List

This file shows the current progress of all tasks in this project.
It is automatically updated by dev0 as tasks are completed.

---

## Phase 1

- [ ] ⏳ **Configure Environment and Drizzle Client**
  Create an `env.ts` file using `@t3-oss/env-core` or `zod` to validate environment variables (DATABASE_URL). Initialize the Drizzle ORM client instance and ensure connection to the database is established. Export the db instance for use in server functions.

- [ ] ⏳ **Define Database Schema**
  Create Drizzle schema definitions for `guides` (id, title, description, slug, difficulty, estimated_time) and `steps` (id, guide_id, title, content, order_index). Ensure proper relationships are defined. Run migration generation.

- [ ] ⏳ **Create Seeding Script**
  Write a script to seed the database with 3-4 realistic 'AI Workflow' guides (e.g., 'Setting up AI Triage', 'Automating Sprint Reports'). This is essential for UI development in later steps.

## Phase 2

- [ ] ⏳ **Implement Root Layout and Typography**
  Configure the root layout in `__root.tsx`. Import a high-quality sans-serif font (e.g., Inter or Geist). Implement a minimalist sticky header with the project logo (text-based) and a clean footer. Enforce a white background with black text as the default.

- [ ] ⏳ **Develop Landing Page Hero**
  Create the `index.tsx` route. Build a high-contrast hero section with large typography, a clear value prop, and a 'Get Started' call-to-action button that links to the guides list. Use shadcn/ui Button component with 'outline' or 'default' variants styled strictly in black/white.

- [ ] ⏳ **Build Guides Index Page**
  Create `/guides/index.tsx`. Implement a TanStack Start `loader` to fetch all guides from Drizzle. Display them in a clean grid layout using Card components. Display metadata like 'Estimated Time' and 'Difficulty' using badge-like minimalist styling.

- [ ] ⏳ **Build Individual Guide Detail View**
  Create `/guides/$guideId.tsx`. Implement a loader to fetch a specific guide and its steps by ID or slug. Render the guide header followed by a vertical list of steps. Use a clean, readable layout optimized for documentation.

## Phase 3

- [ ] ⏳ **Implement Interactive Step Component**
  Create a `StepItem` component used in the Guide Detail view. It should have a checkbox or toggle to mark the step as 'Complete'. Use local state (or localStorage) to persist the checked state for this MVP. The design should be collapsible (Accordion style) to keep the view clean.

- [ ] ⏳ **Add Breadcrumbs and Navigation**
  Implement a breadcrumb component for the guide detail pages (Home > Guides > [Guide Name]). Add 'Next Guide' and 'Previous Guide' links at the bottom of the detail page to encourage continuous learning.

## Phase 4

- [ ] ⏳ **Polish Mobile Responsiveness**
  Review all pages on mobile viewports. Ensure typography scales down appropriately, padding is adjusted, and the grid layout on the index page converts to a single column stack.

- [ ] ⏳ **Refine Monochrome Theme**
  Do a final styling pass. Ensure all borders are crisp (1px solid black/gray-200). Verify hover states are high-contrast (e.g., black button turns white with black text on hover). Remove any accidental colors (blue links, etc).

---

_Last updated by dev0 automation_
