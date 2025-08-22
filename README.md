# airbnb-clone-project

A front - end clone of the AirBnB accommodation booking platform. Users can browse listings, view details, and complete bookings through a responsive, accessible web app.

---

## Project Overview

**Goals**
- Build a functional booking experience across web (mobile-first).
- Practice component-based frontend architecture and clean API design.
- Collaborate using Git/GitHub and follow best practices for documentation, testing, and CI/CD.

**Tech Stack**
- **Frontend:** HTML, CSS, JavaScript (React)
- **Version Control:** Git & GitHub
- **Design:** Figma (UI/UX design system & specs)

> This repository currently tracks planning and documentation. Implementation repos/folders will be added as the project evolves.

---

## UI/UX Design Planning

### Design Goals
- Create **intuitive booking flow** with minimal friction.
- Maintain **visual consistency** with a shared design system.
- Ensure **fast loading times** (optimize images, code-split, cache).
- Prioritize **mobile responsiveness** (mobile-first breakpoints).

### Key Features
- **Property search & filtering**
- **Detailed property viewing** (images, amenities, reviews)
- **Secure checkout** (streamlined payment & confirmation)
- **User authentication** (sign in/up, session state)

### Primary Pages

| Page | Description |
|---|---|
| **Property Listing View** | Grid display of available properties with filters (price, location, rating, dates). |
| **Listing Detailed View** | Full property details: image gallery, amenities, location map, reviews, and booking form. |
| **Simple Checkout View** | Streamlined payment & booking confirmation with summary and receipt. |

### Importance of User‑Friendly Design
A well-designed booking system reduces friction, increases conversion, and improves satisfaction. Clear navigation, predictable patterns, and responsive layouts help users find properties quickly, evaluate them confidently, and complete checkout without confusion.

---

## More UI/UX Design Planning (Figma Specs)

> Visit the Figma file for full specs and redlines (components, spacing, grids, states).

### Color Styles
- **Primary:** `#FF5A5F`
- **Secondary:** `#008489`
- **Background:** `#FFFFFF`
- **Text:** `#222222`
- **Secondary Text:** `#717171`

### Typography
- **Primary Font:** Circular
  - **Headings:** Bold (700), 24–32px
  - **Body / Primary:** Medium (500), 16px
  - **Secondary Text:** Book (400), 14px

### Why Identify Design Properties Early?
Documenting **color tokens, type scales, spacing, grid, and component states** up front creates a single source of truth for designers and developers. It reduces ambiguity, accelerates implementation, ensures accessibility (contrast & readable sizes), and keeps the UI consistent across pages and features.

---

## Project Roles and Responsibilities

| Role | Responsibilities |
|---|---|
| **Project Manager** | Owns timeline & scope, coordinates team, manages deliverables & risks. |
| **Frontend Developers** | Build responsive UI, reusable components, state management, accessibility, integration with APIs. |
| **Backend Developers** | Design REST APIs, data models, business logic, authentication, performance & security. |
| **Designers** | Create mockups, maintain design system, run usability checks, ensure UX quality. |
| **QA/Testers** | Write test plans/cases, execute manual & automated tests, track/report bugs. |
| **DevOps Engineers** | CI/CD, environments, monitoring, infra as code, cloud deployment, secrets. |
| **Product Owner** | Defines requirements, prioritizes features, aligns with stakeholders & users. |
| **Scrum Master** | Facilitates agile ceremonies, removes blockers, improves team process. |

---

## UI Component Patterns (Planned)

### Navbar
- Logo, search bar, user menu (auth state aware), responsive hamburger.
- Supports routing, sticky behavior, accessible focus handling.

### Property Card
- Image thumbnail, price, location, rating, favorite button.
- Clickable area opens details; keyboard navigable; responsive grid sizing.

### Footer
- Site links, company info, social links, copyright.
- Global, consistent across pages; accessible landmark.

> Components will be designed for **reusability**, with clear props, documented states (hover/focus/disabled), and testing.

---

## Best Practices

- **Code Organization:** Clean, modular, feature-based structure.
- **Version Control:** Feature branches, meaningful commits, PR reviews.
- **Responsive Design:** Mobile-first breakpoints; fluid grids/images.
- **Accessibility:** WCAG 2.1 AA targets; semantic HTML; keyboard support; color contrast.
- **Documentation:** Keep README and design docs updated.
- **Testing:** Unit & integration tests (components, API calls); smoke tests for critical flows.

---

## Getting Started Locally (placeholder)

```bash
# 1) Clone
git clone https://github.com/<your-username>/airbnb-clone-project.git
cd airbnb-clone-project

# 2) (Optional) Initialize a frontend app later
# npx create-react-app web || npm create vite@latest web
```

---

## Repository Structure (initial)

```
airbnb-clone-project/
├─ README.md
├─ docs/
│  ├─ design-system.md
│  └─ user-flows.md
└─ .gitignore
```

---

## License

MIT © Contributors
