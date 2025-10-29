# TOMS Music School - Next.js Frontend Implementation Plan

## 📋 Executive Summary

This document outlines the complete strategy and implementation guide for rebuilding the TOMS (The Online Music School) Symfony/Pimcore application UI in Next.js 16 with TypeScript, following FANG-level engineering standards.

**Goal**: Create a production-ready, performant, accessible, and maintainable frontend that matches or exceeds the current application's UI/UX quality.

---

## 🎯 Architecture Overview

### Tech Stack Decisions

#### Core Framework
- **Next.js 16** (App Router)
  - Server Components by default
  - Streaming SSR for performance
  - Built-in image optimization
  - Route handlers for API proxy

#### Styling Strategy
- **Tailwind CSS v4** (already included)
  - Utility-first approach
  - CSS-in-JS alternative eliminated for performance
  - Custom design tokens via CSS variables
  - PurgeCSS for optimal bundle size

#### Type Safety
- **TypeScript** (strict mode)
  - Full type coverage
  - Shared types between frontend/backend
  - API contract types generation

#### State Management
- **React Server Components** (primary)
  - Fetch data on server, stream to client
- **Zustand** (client-side state)
  - Lightweight (1KB), simple API
  - Perfect for auth state, UI state
- **TanStack Query (React Query)** (server state)
  - Caching, refetching, optimistic updates
  - Parallel queries, dependent queries

#### Forms & Validation
- **React Hook Form**
  - Best performance (uncontrolled components)
  - Minimal re-renders
- **Zod**
  - TypeScript-first schema validation
  - Type inference
  - Works with React Hook Form

#### UI Component Library
- **Custom Components** (built from scratch)
  - Tailwind CSS for styling
  - Radix UI primitives for accessibility
  - shadcn/ui philosophy (copy-paste components)

#### Animations
- **Framer Motion**
  - Declarative animations
  - Page transitions
  - Micro-interactions

#### Icons
- **Lucide React** (modern, tree-shakeable)
  - Replace Font Awesome
  - Better bundle size
  - Consistent design language

---

## 📐 Design System Migration

### Color Palette (from tokens.css)

```typescript
// design-tokens.ts
export const colors = {
  brand: {
    50: '#fff7ed',
    300: '#fdba74',
    400: '#fb923c',
    500: '#f97316',  // Primary brand
    600: '#ea580c',
    700: '#c2410c',
  },
  gray: {
    50: '#f9fafb',
    100: '#f3f4f6',
    200: '#e5e7eb',
    500: '#6b7280',
    900: '#111827',
  },
  success: '#10b981',
  // ... etc
} as const;
```

### Typography System

- **Primary Font**: Inter (body, UI)
- **Secondary Font**: Poppins (headings)
- **Font Sizes**: xs (12px) → 2xl (24px) scale
- **Line Heights**: Tight (1.25), Normal (1.5), Relaxed (1.75)

### Spacing System

- **Scale**: 4px base unit (4, 8, 12, 16, 24, 32, 48, 64px)
- **Naming**: Tailwind conventions (p-4, gap-6, etc.)

---

## 🏗️ Project Structure

```
learnattoms-nextjs/
├── src/
│   ├── app/                      # Next.js App Router
│   │   ├── (auth)/               # Route groups
│   │   │   ├── login/
│   │   │   ├── register/
│   │   │   └── layout.tsx        # Auth-specific layout
│   │   ├── (dashboard)/          # Protected routes
│   │   │   ├── dashboard/
│   │   │   ├── learning/
│   │   │   ├── profile/
│   │   │   └── layout.tsx        # Dashboard layout with sidebar
│   │   ├── (public)/             # Public marketing pages
│   │   │   ├── page.tsx          # Homepage
│   │   │   ├── about/
│   │   │   ├── contact/
│   │   │   └── category/[slug]/
│   │   ├── api/                  # API routes (proxy to Symfony backend)
│   │   │   ├── auth/
│   │   │   ├── courses/
│   │   │   └── users/
│   │   ├── layout.tsx            # Root layout
│   │   ├── loading.tsx           # Global loading UI
│   │   ├── error.tsx             # Global error boundary
│   │   └── not-found.tsx         # 404 page
│   │
│   ├── components/               # Reusable components
│   │   ├── ui/                   # Base UI primitives (buttons, inputs, cards)
│   │   │   ├── button.tsx
│   │   │   ├── input.tsx
│   │   │   ├── card.tsx
│   │   │   ├── modal.tsx
│   │   │   └── ...
│   │   ├── layout/                # Layout components
│   │   │   ├── Navbar.tsx
│   │   │   ├── Footer.tsx
│   │   │   ├── Sidebar.tsx
│   │   │   └── Container.tsx
│   │   ├── features/             # Feature-specific components
│   │   │   ├── Hero.tsx
│   │   │   ├── FeaturesSection.tsx
│   │   │   ├── PricingCards.tsx
│   │   │   ├── Testimonials.tsx
│   │   │   └── TeachersGrid.tsx
│   │   └── forms/                # Form components
│   │       ├── LoginForm.tsx
│   │       ├── RegisterForm.tsx
│   │       └── ...
│   │
│   ├── lib/                      # Utilities and helpers
│   │   ├── api/                  # API client
│   │   │   ├── client.ts         # Axios/Fetch wrapper
│   │   │   ├── auth.ts           # Auth endpoints
│   │   │   └── courses.ts        # Course endpoints
│   │   ├── hooks/                # Custom React hooks
│   │   │   ├── useAuth.ts
│   │   │   ├── useDebounce.ts
│   │   │   └── useMediaQuery.ts
│   │   ├── utils/                # Pure functions
│   │   │   ├── cn.ts             # className merger
│   │   │   ├── format.ts         # Date, currency formatting
│   │   │   └── validators.ts     # Validation helpers
│   │   └── constants/            # Constants
│   │       ├── routes.ts
│   │       └── config.ts
│   │
│   ├── store/                    # State management (Zustand)
│   │   ├── authStore.ts
│   │   ├── uiStore.ts
│   │   └── cartStore.ts
│   │
│   ├── types/                    # TypeScript types
│   │   ├── api.ts                # API response types
│   │   ├── user.ts
│   │   ├── course.ts
│   │   └── index.ts
│   │
│   └── styles/                   # Global styles
│       ├── globals.css           # Tailwind directives + custom CSS
│       └── tokens.css            # Design tokens (CSS variables)
│
├── public/
│   ├── images/
│   │   └── logo_transparent_cropped.jpeg
│   └── favicon.ico
│
├── next.config.ts
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

---

## 🎨 Component Implementation Strategy

### 1. Base UI Components (shadcn/ui style)

**Principles:**
- Unstyled, accessible primitives
- Use Radix UI for complex components (Dialog, Dropdown, etc.)
- Tailwind for styling
- Composition over configuration

**Components to Build:**
- `Button` - Variants: primary, secondary, outline, ghost, danger
- `Input` - Text, email, password with error states
- `Card` - Container with optional header, footer
- `Modal/Dialog` - Accessible modal using Radix
- `DropdownMenu` - User menu, filters
- `Toast/Alert` - Success/error notifications
- `Badge` - Status indicators
- `Avatar` - User profile image/initials
- `Tabs` - Content switching
- `Accordion` - Collapsible sections
- `Select` - Dropdown select
- `Checkbox`, `Radio` - Form controls

### 2. Layout Components

#### Navbar
- **Server Component** (fetch user on server)
- Fixed positioning with backdrop blur
- Responsive: hamburger menu on mobile
- Profile dropdown (client component)
- Notification bell (real-time indicator)

#### Footer
- Links to legal pages
- Social media icons
- Copyright info

#### Sidebar (Dashboard)
- Navigation for authenticated users
- Collapsible on mobile
- Active state indicators

### 3. Feature Components

#### Hero Section
- Full-width carousel/hero
- CTA buttons
- Smooth animations on scroll

#### Features Grid
- Icon + title + description cards
- Hover effects
- Responsive grid (1/2/3 columns)

#### Pricing Cards
- Feature comparison table
- Highlighted recommended plan
- Interactive hover states

#### Testimonials
- Carousel/Slider
- Quote + avatar + name
- Auto-rotate with pause on hover

#### Teachers Grid
- Card layout with image
- Filter/search functionality
- Modal for detailed view

---

## 📄 Page-by-Page Implementation

### Public Pages

#### 1. Homepage (`/`)
**Components:**
- Hero carousel (custom, not library)
- Why Choose Us (FeaturesSection)
- How It Works (Stepper component)
- Featured Courses/Instruments (Cards grid)
- Testimonials carousel
- CTA section
- Footer

**Data Fetching:**
- Server Component fetches featured courses, teachers
- Streaming SSR for progressive loading

#### 2. Category Pages (`/category/[slug]`)
- Dynamic route for each instrument
- Course packages listing
- Teacher profiles
- Pricing information

#### 3. About/Contact/Terms
- Static content pages
- Markdown support for easy content updates

### Authentication Pages

#### Login (`/login`)
- **Client Component** (form needs interactivity)
- React Hook Form + Zod validation
- Social OAuth buttons (Google, Apple, Facebook)
- Error handling with toast notifications
- Redirect after successful login

#### Register (`/register` or `/register/step-1`)
- Multi-step form (3 steps)
- Progress indicator
- Step validation
- Data persistence between steps (Zustand or URL state)

### Protected Pages (Dashboard)

#### Dashboard (`/dashboard`)
- Overview of active packages
- Upcoming sessions
- Progress tracking
- Quick actions

#### Learning (`/learning`)
- List of enrolled courses/packages
- Filter/search functionality
- Progress cards
- Teacher information

#### Profile (`/profile`)
- Edit profile form
- Avatar upload
- Settings management

---

## 🔐 Authentication Flow

### Strategy: JWT Tokens + HTTP-Only Cookies

1. **Login Flow:**
   ```
   User submits form
   → POST /api/auth/login
   → Backend validates, returns JWT
   → Next.js API route sets HTTP-only cookie
   → Redirect to dashboard
   ```

2. **Server-Side Auth:**
   - Middleware to check cookie on protected routes
   - Decode JWT server-side (no client access)
   - Pass user data to Server Components via props

3. **Client-Side Auth State:**
   - Zustand store for UI state (isAuthenticated, user)
   - Sync with server on mount
   - Logout clears cookie + store

4. **Protected Routes:**
   - Middleware checks auth before rendering
   - Redirect to `/login` if not authenticated

---

## 🚀 Performance Optimizations

### 1. Code Splitting
- Route-based splitting (automatic with App Router)
- Component lazy loading for heavy features
- Dynamic imports for modals, charts

### 2. Image Optimization
- Next.js Image component everywhere
- Responsive images with srcset
- Blur placeholders (blurDataURL)
- Lazy loading below fold

### 3. Font Optimization
- Next.js Font Optimization (next/font)
- Preload critical fonts
- Display swap for faster FCP

### 4. Bundle Size
- Tree-shaking (automatic with ES modules)
- Analyze bundle: `npm run build` → analyze
- Remove unused dependencies regularly

### 5. Caching Strategy
- **Static Pages:** ISR (Incremental Static Regeneration)
- **Dynamic Pages:** Server Components with revalidation
- **API Routes:** Response caching headers
- **Client:** TanStack Query cache (5min TTL for most queries)

### 6. Core Web Vitals
- LCP: Optimize hero image, preload fonts
- FID: Defer non-critical JS, use React Server Components
- CLS: Reserve image dimensions, stable layouts

---

## ♿ Accessibility (WCAG 2.1 AA)

### Requirements
- **Keyboard Navigation:** All interactive elements accessible
- **Screen Readers:** ARIA labels, semantic HTML
- **Color Contrast:** 4.5:1 for normal text, 3:1 for large text
- **Focus Management:** Visible focus indicators
- **Alt Text:** All images have descriptive alt text
- **Form Labels:** All inputs have associated labels
- **Error Messages:** Clear, inline validation errors

### Implementation
- Use Radix UI (built-in accessibility)
- Test with keyboard-only navigation
- Test with screen reader (NVDA/JAWS)
- Lighthouse accessibility audit (target: 100)

---

## 📱 Responsive Design

### Breakpoints (Tailwind defaults)
- `sm`: 640px (mobile landscape)
- `md`: 768px (tablet)
- `lg`: 1024px (desktop)
- `xl`: 1280px (large desktop)
- `2xl`: 1536px (extra large)

### Mobile-First Approach
- Design for mobile, enhance for desktop
- Touch targets: minimum 44x44px
- Hamburger menu for navigation
- Stack layouts vertically on mobile

---

## 🧪 Testing Strategy

### Unit Tests (Jest + React Testing Library)
- Component rendering
- User interactions (clicks, form submissions)
- Utility functions

### Integration Tests
- API route handlers
- Authentication flows
- Form validations

### E2E Tests (Playwright)
- Critical user journeys:
  1. Homepage → Register → Dashboard
  2. Login → Browse Courses → Purchase
  3. Dashboard → Join Session → Complete Session

### Visual Regression (optional)
- Chromatic or Percy for component snapshots

---

## 🛠️ Development Workflow

### 1. Setup Phase
```bash
# Install dependencies
npm install

# Setup environment variables
cp .env.example .env.local

# Run development server
npm run dev
```

### 2. Component Development
1. Create component in `src/components/`
2. Write Storybook story (optional)
3. Add TypeScript types
4. Write tests
5. Document with JSDoc

### 3. Styling
- Use Tailwind utility classes
- Custom classes only when needed (add to `globals.css`)
- Follow design tokens (colors, spacing, typography)

### 4. Git Workflow
- Feature branches: `feature/navbar-component`
- PR reviews required
- Commit conventions: Conventional Commits

---

## 📦 Third-Party Integrations

### Backend API
- **Base URL:** Environment variable `NEXT_PUBLIC_API_URL`
- **Authentication:** JWT in HTTP-only cookies
- **Error Handling:** Centralized error handler
- **Type Safety:** Generate types from OpenAPI schema (future)

### Payment (Stripe)
- Stripe Elements for card input
- Server-side payment intent creation
- Webhook handling in Next.js API routes

### OAuth (Google, Apple, Facebook)
- NextAuth.js or custom implementation
- Server-side token exchange
- Session management

---

## 🔄 Migration Phases

### Phase 1: Foundation (Week 1)
- ✅ Project setup (done)
- Setup design system (tokens, typography)
- Build base UI components (Button, Input, Card)
- Setup routing structure
- Implement Navbar and Footer

### Phase 2: Public Pages (Week 2)
- Homepage with all sections
- Category pages
- Static pages (About, Contact, Terms)

### Phase 3: Authentication (Week 3)
- Login page
- Register (multi-step)
- Auth middleware
- Protected route handling

### Phase 4: Dashboard (Week 4)
- Dashboard layout with sidebar
- Dashboard homepage
- Learning page
- Profile page

### Phase 5: Advanced Features (Week 5)
- Session booking/chat
- Payment integration
- Notifications
- Real-time features (WebSockets)

### Phase 6: Polish & Performance (Week 6)
- Performance optimization
- Accessibility audit
- E2E testing
- Production deployment prep

---

## 📊 Success Metrics

### Performance
- **Lighthouse Score:** 90+ (all categories)
- **First Contentful Paint:** < 1.5s
- **Time to Interactive:** < 3.5s
- **Bundle Size:** < 200KB (initial JS)

### Accessibility
- **Lighthouse A11y:** 100
- **WCAG 2.1 AA:** Compliant
- **Keyboard Navigation:** 100% functional

### Code Quality
- **TypeScript Coverage:** 100%
- **Test Coverage:** 80%+
- **ESLint:** Zero warnings/errors

---

## 📚 Resources & References

### Design Inspiration
- Apple.com (clean, minimal)
- Stripe.com (excellent typography, spacing)
- Linear.app (smooth animations)

### Documentation
- [Next.js App Router Docs](https://nextjs.org/docs/app)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [Radix UI Docs](https://www.radix-ui.com/)
- [React Hook Form](https://react-hook-form.com/)
- [TanStack Query](https://tanstack.com/query/latest)

---

## ⚠️ Important Notes

1. **No Data Integration Initially:** Focus on UI/UX, use mock data
2. **Progressive Enhancement:** Start with HTML/CSS, enhance with JS
3. **Mobile-First:** Design for mobile, scale up
4. **Accessibility First:** Build accessible, then enhance
5. **Type Safety:** Strict TypeScript, no `any` types
6. **Performance Budget:** Monitor bundle size, Core Web Vitals

---

## 🎯 Next Steps

1. Review and approve this plan
2. Setup design tokens in Tailwind config
3. Begin Phase 1: Foundation components
4. Daily progress reviews
5. Iterative feedback loops

---

**Document Version:** 1.0  
**Last Updated:** 2025-01-XX  
**Author:** FANG-Level Frontend Architecture

