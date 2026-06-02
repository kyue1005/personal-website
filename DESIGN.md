# Software Engineer Portfolio Website - System Design Document

## 1. Project Overview
The goal of this project is to build a modern, high-performance, single-page portfolio website for a software engineer. The website must serve as a dynamic resume, a project showcase, and a professional landing page to attract recruiters and hiring managers.

### Core Objectives
*   **Performance:** Achieve 90+ lighthouse scores (fast loading times, optimized images).
*   **Responsiveness:** Perfect mobile-first responsive layout (desktop, tablet, mobile).
*   **Accessibility:** Adhere to WCAG AA guidelines (semantic HTML, proper contrast, ARIA labels).
*   **Clean Architecture:** Maintainable, modular, and component-based codebase.

---

## 2. Technical Stack
*   **Framework:** Next.js (App Router, React)
*   **Styling:** Tailwind CSS (utility-first, responsive utilities)
*   **Icons:** Lucide React (clean, vector icons)
*   **Animations:** Framer Motion (subtle, high-performance page transitions and scroll effects)
*   **Deployment:** Vercel (automatic CI/CD via GitHub integration)

---

## 3. UI/UX Design System
*   **Theme:** Default to a clean Dark Mode with a togglable Light Mode.
*   **Color Palette (Dark Mode):**
    *   Background: Deep Slate (`#0B1220`)
    *   Surface/Cards: Charcoal Slate (`#1E293B`)
    *   Primary Text: Pure White / Off-White (`#F8FAFC`)
    *   Secondary Text: Muted Gray (`#94A3B8`)
    *   Accent Color: Neon Cyan or Emerald (`#06B6D4` / `#10B981`)
*   **Typography:** Sans-serif stack (e.g., Inter or Geist). Clear hierarchy using Tailwind typography scales.
*   **Design Language:** Minimalist, card-based layouts, subtle borders, and smooth hover state transitions.

---

## 4. Site Structure & Layout (Single-Page App)

### 4.1. Navigation Bar (Sticky Header)
*   Desktop: Logo/Name on left, text links on right (About, Projects, Skills, Contact), and a theme toggle button.
*   Mobile: Hamburger menu that transitions into a full-screen overlay or sliding drawer.
*   Interaction: Smooth scrolling to active sections using standard browser anchors.

### 4.2. Hero Section (Above the Fold)
*   **Headline:** Big, bold text containing a clear 1-sentence elevator pitch.
*   **Subheadline:** A 2-line expansion on core domains, current role, or areas of expertise.
*   **CTA Buttons:** Primary ("View Work" linking to Projects) and Secondary ("Download Resume" pointing to a static PDF asset).
*   **Visual:** Abstract tech pattern, floating geometry using Framer Motion, or a minimalist avatar.

### 4.3. About Me Section
*   **Layout:** Two columns on desktop, single column on mobile.
*   **Left Column:** A professional, high-quality headshot or personalized developer illustration.
*   **Right Column:** A 2-3 paragraph professional narrative focusing on engineering philosophy, problem-solving mindset, and professional background.

### 4.4. Technical Skills Section
*   **Layout:** Categorized grid view rather than an unorganized cloud.
*   **Categories:** Frontend, Backend, DevOps/Cloud, Tools/Databases.
*   **Visuals:** Each skill formatted inside a pill or small card component containing its respective vector icon and text label.

### 4.5. Featured Projects Section
*   **Layout:** Grid of cards (1 column mobile, 2 or 3 columns desktop).
*   **Card Data Structure:**
    *   Project Thumbnail/Image (Aspect ratio 16:9, optimized via `next/image`).
    *   Project Title.
    *   Short description (max 3 sentences outlining the core problem solved).
    *   Tech Stack tags (e.g., "Next.js", "PostgreSQL", "Docker").
    *   Actionable Links: "GitHub Repo" icon link and a "Live Demo" button link.
*   **Interaction:** Smooth scale-up or shadow elevation effect upon mouse hover.

### 4.6. Contact & Footer Section
*   **Layout:** Centered, highly visible footer block.
*   **Content:** "Let's connect" headline with an easy-to-copy text block for the primary email address.
*   **Social Icons:** Large, accessible social media links pointing to GitHub, LinkedIn, and Twitter/X profiles.
*   **Copyright:** Static text declaring the current year and ownership.

---

## 5. Development Guidelines for the Agent
*   **Component Modularity:** Break down code into re-usable, atomic UI pieces located in `/components` (e.g., `Button.tsx`, `ProjectCard.tsx`, `Navbar.tsx`).
*   **Static Assets:** Store all raw images, avatars, and resume PDFs securely in the `/public` directory.
*   **Type Safety:** Write strict TypeScript. Absolutely no utilization of the `any` keyword. Define explicit interfaces for components and project structures.
*   **State Management:** Utilize native React `useState` and `useContext` hooks exclusively. Do not install heavy state libraries like Redux.
*   **Mock Data:** Keep project metadata and technical skills arrays in a central configurations file (`/config/portfolio.ts`) to allow easy text editing later.
