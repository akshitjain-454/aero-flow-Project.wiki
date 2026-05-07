# Accessibility & Code Quality Standards

This document outlines the rigorous testing protocols, accessibility guidelines, and code formatting standards established by our team. These self-imposed standards ensure the Aetheria platform remains inclusive, highly maintainable, and visually professional across all development branches.\


## 1. Accessibility (a11y) Testing

**Rubric Target:** No significant accessibility errors.

We believe that booking a flight should be an inclusive experience for all users, including those using screen readers or keyboard navigation. To enforce this, we use Google Lighthouse to audit our templates, targeting almost 100/100 Accessibility Score on all major pages.


### Key Accessibility Standards Implemented:

* **Semantic HTML Landmarks:** All pages are structured using proper HTML5 landmarks (`<header>`, `<main>`, `<nav>`, `<footer>`) to allow screen reader users to easily "skip to content."

* **WCAG AA Color Contrast:** We enforce strict foreground-to-background contrast ratios (e.g., adjusting Tailwind's `text-gray-400` to `text-gray-500` on light backgrounds, and darkening our primary `--sky-blue` logo to `#0284c7` for readability).

* **ARIA Attributes & Dynamic Content:** Interactive elements that cannot be natively read by screen readers (such as our HTML5 Canvas interactive charts and dynamic tier-loading badges) are equipped with `aria-label`, `role="img"`, and `aria-live="polite"` attributes.

* **Keyboard Navigation:** All interactive elements (`<a>`, `<button>`, `<input>`) feature highly visible custom focus rings (`focus-visible:ring-[--sky-blue]`) to support users who cannot use a mouse.

* **Image Alt Text:** All decorative and functional images require descriptive `alt` tags.

---

## 2. Code Quality & Consistency
**Rubric Targets:** No linter issues. Code is extremely consistent. Team have set own standards which have been followed by all developers.

To ensure our Kotlin backend remains pristine regardless of which team member is committing code, we have established strict, automated formatting and documentation rules.

### The Ktlint Standard
We utilize Ktlint integrated via Gradle to enforce a universal Kotlin style guide.

* **Zero-Tolerance Linter Policy:** No code is merged into the `main` branch if it fails the linter check.

* **Automated Formatting:** Developers are required to run `./gradlew ktlintFormat` to automatically resolve trailing spaces, missing newlines, and indentation errors before pushing commits.

* **Continuous Verification:** We verify codebase health locally using `./gradlew ktlintCheck test` to ensure both tests and formatting pass simultaneously.

### KDoc Documentation Standard
**Rubric Target:** Comments use KDoc or similar format throughout.

We mandate the use of KDoc for all classes, complex functions, and repository methods. Inline comments are reserved only for explaining *why* a specific algorithmic choice was made, never *what* the code is doing (the code should be self-documenting).

---

## 3. UI/UX Professionalism
**Rubric Target:** Intuitive and professional UI with some significant changes from base library.

While we utilize Tailwind CSS as our utility framework, we have established a bespoke design system that heavily modifies and extends the base library to create a premium, intuitive user interface suitable for a luxury airline platform.

### Design System Modifications:
* **Glassmorphism & Depth:** We utilize custom backdrop-blurs (`backdrop-blur-lg`), semi-transparent background utilities (`bg-white/80`), and complex layered drop-shadows to create a modern, deep UI rather than flat standard components.

* **Bespoke Animations:** We implemented custom keyframe animations (like the "pinging" live status indicators) and complex CSS transitions (such as the 2000ms easing on the loyalty progress bar) to make the UI feel reactive and polished.

* **Data Visualization:** We integrated Chart.js to replace standard HTML tables or text lists with interactive, dynamic donut charts that respond in real-time to user data (e.g., the Lifetime vs. Redeemed points breakdown).

* **Responsive Fluidity:** Our custom grid layouts (`lg:col-span-7`, `md:grid-cols-2`) ensure the UI remains intuitive and structurally sound on both 4K desktop monitors and mobile devices without relying on standard, blocky framework templates.