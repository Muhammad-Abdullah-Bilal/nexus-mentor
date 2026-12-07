# Nexus Mentor (MentorMatch.AI)

**MentorMatch.AI** is an AI-powered mentorship platform frontend designed to connect ambitious learners (mentees) with experienced professionals (mentors) based on goals, industry interests, and availability.

---

## Features

- **Responsive Landing Page**: Modern, mobile-friendly navigation, hero section, feature highlights, step-by-step workflow overview, role selector, and footer.
- **Role-Based Onboarding Wizards**:
  - **Mentor Registration (`MentorRegistrationDialog`)**: 3-step validated form collecting basic details, professional background (job role, industry, years of experience, mentorship topics), bio, availability, languages, LinkedIn, and portfolio links.
  - **Mentee Registration (`MenteeRegistrationDialog`)**: 3-step validated form collecting basic details, current role, industry interest, mentorship goals, bio, availability, and languages.
- **Sign-In Modal (`SignInDialog`)**: Email and password authentication dialog accessible from the navigation bar.
- **404 Fallback Route**: Dedicated `NotFound` page for unmatched routes.
- **Custom Design System & UI Library**: Built with Tailwind CSS custom CSS variables, animations (`float`, `fadeInUp`, `slideInRight`, `pulse-glow`), and reusable `shadcn/ui` components powered by Radix UI.

> **Note:** This repository currently implements the frontend UI and client-side form validation. Sign-in and registration submissions currently log form payloads to the browser console rather than persisting to a backend API.

---

## Tech Stack

- **Framework**: [React 18](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/)
- **Build Tool**: [Vite](https://vitejs.dev/) (`@vitejs/plugin-react-swc`)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/), `tailwindcss-animate`, `@tailwindcss/typography`
- **UI Components**: [shadcn/ui](https://ui.shadcn.com/) & [Radix UI](https://www.radix-ui.com/)
- **Icons**: [Lucide React](https://lucide.dev/)
- **Routing & State**: `react-router-dom`, `@tanstack/react-query`

---

## Project Structure

```text
.
├── index.html                  # App entry HTML & metadata (MentorMatch.AI)
├── package.json                # Dependencies & npm scripts
├── tailwind.config.ts          # Tailwind theme, colors, fonts & keyframes
├── vite.config.ts              # Vite config (dev server on port 8080, '@' alias)
├── components.json             # shadcn/ui configuration
├── public/                     # Static public assets (favicon, robots.txt, placeholder)
└── src/
    ├── App.tsx                 # Root app with QueryClient, Toaster, TooltipProvider & Router
    ├── main.tsx                # React DOM root mount
    ├── index.css               # Design tokens, utility classes & animations
    ├── assets/                 # Images (hero-bg.jpg, ai-icon.png, mentor/mentee avatars)
    ├── hooks/                  # Custom hooks (use-mobile, use-toast)
    ├── lib/utils.ts            # Classname merge helper (cn)
    ├── pages/
    │   ├── Index.tsx           # Main landing page composing all sections
    │   └── NotFound.tsx        # 404 fallback page
    └── components/
        ├── Navigation.tsx              # Fixed header, mobile menu & modal triggers
        ├── HeroSection.tsx             # Hero banner with Mentor & Mentee CTAs
        ├── FeaturesSection.tsx         # 4 core platform feature cards
        ├── HowItWorksSection.tsx       # 3-step mentorship matching flow
        ├── UserTypeSelector.tsx        # "I Want to Learn" vs "I Want to Mentor" cards
        ├── Footer.tsx                  # Footer links & brand summary
        ├── SignInDialog.tsx            # Sign-in modal
        ├── MentorRegistrationDialog.tsx# 3-step mentor signup wizard
        ├── MenteeRegistrationDialog.tsx# 3-step mentee signup wizard
        └── ui/                         # shadcn/ui primitive components
```

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18+ recommended) and `npm` (or [Bun](https://bun.sh/), as `bun.lockb` is also included)

### Installation & Local Development

1. **Clone the repository**

   ```sh
   git clone https://github.com/Muhammad-Abdullah-Bilal/nexus-mentor.git
   cd nexus-mentor
   ```

2. **Install dependencies**

   ```sh
   npm install
   ```

3. **Start the development server**

   ```sh
   npm run dev
   ```

   The Vite dev server runs on port `8080` (`http://localhost:8080`) as configured in `vite.config.ts`.

---

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Vite development server on port `8080` |
| `npm run build` | Builds the production bundle into `dist/` |
| `npm run build:dev` | Builds the app in `development` mode |
| `npm run preview` | Previews the production build locally |
| `npm run lint` | Runs ESLint across the codebase |
