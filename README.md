# TOMS Next.js Frontend

> Modern, performant, accessible frontend for The Online Music School (TOMS)

## 📚 Documentation

- **[Implementation Plan](./IMPLEMENTATION_PLAN.md)** - Complete architecture and strategy
- **[Implementation Guide](./IMPLEMENTATION_GUIDE.md)** - Step-by-step code examples and instructions

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Start production server
npm start
```

## 🎨 Design System

- **Brand Color**: Orange (#f97316)
- **Typography**: Inter (body), Poppins (headings)
- **Framework**: Next.js 16 (App Router)
- **Styling**: Tailwind CSS v4
- **Components**: Custom built with Radix UI primitives

## 📁 Project Structure

```
src/
├── app/              # Next.js App Router pages
├── components/        # Reusable UI components
├── lib/              # Utilities and helpers
├── store/            # Zustand state management
└── types/            # TypeScript type definitions
```

## 🛠️ Tech Stack

- **Framework**: Next.js 16 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS v4
- **State**: Zustand + TanStack Query
- **Forms**: React Hook Form + Zod
- **UI**: Radix UI primitives
- **Animations**: Framer Motion
- **Icons**: Lucide React

## 📋 Implementation Phases

1. **Foundation** - Setup, design tokens, base components
2. **Public Pages** - Homepage, category pages, static pages
3. **Authentication** - Login, register, auth middleware
4. **Dashboard** - Protected routes, user dashboard
5. **Advanced Features** - Sessions, payments, real-time
6. **Polish** - Performance, accessibility, testing

## 🎯 Goals

- ✅ **Performance**: Lighthouse 90+ (all categories)
- ✅ **Accessibility**: WCAG 2.1 AA compliant
- ✅ **Type Safety**: 100% TypeScript coverage
- ✅ **Bundle Size**: < 200KB initial JS
- ✅ **Core Web Vitals**: All green

## 📝 Current Status

**Phase 1: Foundation** - In Progress

Next steps:
1. Complete dependency installation
2. Setup Tailwind configuration with design tokens
3. Build base UI components (Button, Input, Card)
4. Implement Navbar and Footer

## 🤝 Contributing

Follow the implementation guide step-by-step. Each phase builds on the previous one.

---

**Last Updated**: 2025-01-XX
