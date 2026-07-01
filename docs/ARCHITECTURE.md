# Mitan - System Architecture

**Version:** 1.0.0  
**Last Updated:** 2026-07-01  

---

## 1. High-Level Architecture

### Architecture Diagram

```
┌─────────────────────────────────────────────────────────┐
│                    CLIENT BROWSER                        │
│  ┌──────────────────────────────────────────────────┐   │
│  │           Next.js App Router (SSR/SSG)          │   │
│  │  ┌────────────────────────────────────────────┐  │   │
│  │  │  React Components (30+ UI Components)     │  │   │
│  │  │  ├─ Buttons, Inputs, Cards               │  │   │
│  │  │  ├─ Modals, Dialogs, Dropdowns          │  │   │
│  │  │  ├─ Forms, Tables, Pagination           │  │   │
│  │  │  └─ Navigation, Breadcrumbs             │  │   │
│  │  └────────────────────────────────────────────┘  │   │
│  │  ┌────────────────────────────────────────────┐  │   │
│  │  │      State Management (React Hooks)       │  │   │
│  │  │  ├─ usePerformanceMonitoring()           │  │   │
│  │  │  ├─ useLazyLoad()                        │  │   │
│  │  │  ├─ useLocalStorage()                    │  │   │
│  │  │  └─ Custom hooks                         │  │   │
│  │  └────────────────────────────────────────────┘  │   │
│  └──────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
                          │
                    HTTP/HTTPS
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                 NEXT.JS SERVER                          │
│  ┌──────────────────────────────────────────────────┐   │
│  │          Middleware (Security Headers)          │   │
│  │  ├─ X-Content-Type-Options: nosniff            │   │
│  │  ├─ X-Frame-Options: DENY                      │   │
│  │  ├─ X-XSS-Protection: 1; mode=block            │   │
│  │  ├─ Referrer-Policy: strict-origin-...         │   │
│  │  └─ Cache-Control headers                      │   │
│  └──────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────┐   │
│  │          API Routes (Placeholder)               │   │
│  │  └─ /api/* (Not implemented)                    │   │
│  └──────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────┐   │
│  │       Static Generation & Caching               │   │
│  │  ├─ HTML generation                            │   │
│  │  ├─ Image optimization                         │   │
│  │  └─ Asset delivery                             │   │
│  └──────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
                          │
                    HTTP/HTTPS
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│              VERCEL EDGE NETWORK                        │
│  ├─ Global CDN for static assets                       │
│  ├─ Edge caching (1 year for immutable assets)         │
│  ├─ Image optimization edge functions                  │
│  └─ Request routing & load balancing                   │
└─────────────────────────────────────────────────────────┘
```

### Architecture Type
**Serverless JAMstack with Server-Side Rendering**

- **Frontend:** React 18 components (SSR/SSG)
- **Backend:** Node.js runtime (Vercel)
- **Data:** No persistent data layer (template)
- **API:** Placeholder structure (no endpoints)
- **Database:** Not applicable

---

## 2. Directory Structure & Module Breakdown

```
mitan/
│
├── app/                          # Next.js App Router
│   ├── layout.tsx               # Root layout (metadata, HTML setup)
│   ├── page.tsx                 # Home page (/)
│   ├── error.tsx                # Error boundary
│   ├── not-found.tsx            # 404 page
│   ├── loading.tsx              # Suspense fallback
│   ├── globals.css              # Global styles + design tokens
│   └── api/                     # API routes (placeholder)
│       └── README.md            # API documentation template
│
├── components/                   # React components
│   ├── ui/                      # UI component library (25 components)
│   │   ├── Button.tsx           # Action button
│   │   ├── Input.tsx            # Text input
│   │   ├── Card.tsx             # Content container
│   │   ├── Dialog.tsx           # Modal overlay
│   │   ├── Dropdown.tsx         # Context menu
│   │   ├── Form*.tsx            # Form components
│   │   ├── Table.tsx            # Data grid
│   │   ├── Tabs.tsx             # Tab navigation
│   │   ├── Toast.tsx            # Notifications
│   │   ├── Tooltip.tsx          # Hover info
│   │   └── index.ts             # Barrel export
│   │
│   ├── layout/                  # Layout components
│   │   └── (directory structure)
│   │
│   └── providers.tsx            # Client-side providers (hooks)
│
├── hooks/                        # Custom React hooks
│   ├── useClickOutside.ts       # Detect outside clicks
│   ├── useDebounce.ts           # Debounce values
│   ├── useLazyLoad.ts           # IntersectionObserver lazy load
│   ├── useLocalStorage.ts       # Browser storage
│   ├── usePagination.ts         # Pagination logic
│   ├── usePerformanceMonitoring.ts  # Web Vitals tracking
│   ├── useToast.ts              # Toast notifications
│   ├── use-mobile.ts            # Mobile detection
│   └── index.ts                 # Barrel export
│
├── lib/                          # Utility functions
│   ├── utils.ts                 # className utilities (cn, createClassNameMemo)
│   ├── constants.ts             # Design tokens & constants
│   ├── validators.ts            # Input validation functions
│   ├── formatting.ts            # Format date, currency, numbers
│   ├── classnames.ts            # Class combination utilities
│   ├── accessibility.ts         # WCAG AA utilities
│   ├── performance.ts           # Web Vitals reporting
│   ├── dynamic.ts               # Dynamic imports
│   └── index.ts                 # Barrel export
│
├── types/                        # TypeScript definitions
│   └── index.ts                 # Type interfaces
│
├── public/                       # Static assets
│   ├── favicon.ico              # Favicon
│   ├── robots.txt               # SEO robots directive
│   └── manifest.json            # PWA manifest
│
├── middleware.ts                # Next.js middleware (Edge Runtime)
├── next.config.js               # Next.js configuration
├── tailwind.config.js           # Tailwind CSS configuration
├── tsconfig.json                # TypeScript configuration
├── package.json                 # Dependencies & scripts
├── vercel.json                  # Vercel deployment config
├── .eslintrc.json               # ESLint rules
├── .gitignore                   # Git ignore patterns
├── README.md                    # Project README
└── DEVELOPMENT.md               # Development guide
```

---

## 3. Data Flow

### Page Load Flow

```
1. User Request
   ↓
2. Browser HTTP Request to Vercel
   ↓
3. Vercel Edge Network (CDN)
   ├─ If cached → Serve static asset
   └─ If not cached → Route to Next.js server
   ↓
4. Next.js Middleware
   ├─ Apply security headers
   ├─ Set cache headers
   └─ Continue to route handler
   ↓
5. Next.js Server-Side Rendering
   ├─ Generate/cache HTML
   ├─ Inject CSS (Tailwind)
   ├─ Inject metadata (OpenGraph, etc.)
   └─ Send to browser
   ↓
6. Browser Receives HTML
   ├─ Parse HTML
   ├─ Download CSS (inline or linked)
   ├─ Download JS bundles
   └─ Begin React hydration
   ↓
7. React Hydration
   ├─ Attach event listeners
   ├─ Run useEffect hooks
   ├─ Initialize component state
   └─ Page is interactive
   ↓
8. Post-Load
   ├─ Load Web Vitals library (if enabled)
   ├─ Send performance metrics
   └─ User can interact
```

### Component Interaction Flow

```
User Action (click, type, etc.)
   ↓
React Event Handler (onClick, onChange)
   ↓
Component State Update (useState, useReducer)
   ↓
Re-render Component
   ├─ Call component function
   ├─ Run hooks (useEffect, useMemo)
   └─ Return JSX
   ↓
React Reconciliation (VDOM diff)
   ↓
DOM Updates (only changed elements)
   ↓
Browser Repaints/Reflows
   ↓
User Sees Result
```

### Dynamic Data Flow (Placeholder)

```
Future Implementation:

User Action
   ↓
Client Hook / Event Handler
   ↓
fetch() to API endpoint
   ↓
Next.js API Route Handler
   ↓
Business Logic
   ↓
Database Query (if needed)
   ↓
Return JSON response
   ↓
Client Updates State
   ↓
Re-render with new data

NOTE: Currently no API endpoints exist
```

---

## 4. Component Architecture

### Component Layers

```
Page Layer (Server Components)
├─ app/page.tsx
├─ app/layout.tsx
└─ Generate metadata, render layout

   ↓

Provider Layer (Client Components)
├─ components/providers.tsx
├─ Wrap page with hooks
├─ Initialize performance monitoring
└─ Manage client-side setup

   ↓

Feature Components (Client Components)
├─ Custom business logic components
├─ Use hooks, state management
└─ Compose UI components

   ↓

UI Component Layer (Client Components)
├─ components/ui/*
├─ Button, Input, Card, etc.
├─ Radix UI primitives
├─ Accessible by default
└─ Styled with Tailwind

   ↓

HTML Elements
└─ <button>, <input>, <div>, etc.
```

### Component Composition Patterns

**Compound Components:**
```tsx
// Card with sub-components
<Card>
  <CardHeader>
    <CardTitle>Title</CardTitle>
  </CardHeader>
  <CardContent>
    Content here
  </CardContent>
</Card>
```

**Variants Pattern:**
```tsx
// Button with size and variant props
<Button variant="primary" size="lg">
  Click me
</Button>
```

**Polymorphic Components:**
```tsx
// asChild allows component to be any HTML element
<Button asChild>
  <a href="/about">Link Button</a>
</Button>
```

**Render Props / Children:**
```tsx
// Dialog with flexible content
<Dialog>
  <DialogTrigger>Open</DialogTrigger>
  <DialogContent>
    {children}
  </DialogContent>
</Dialog>
```

---

## 5. State Management

### State Strategy
**React Hooks + Local Component State**

### Built-in Hooks (From lib/hooks/)

**usePerformanceMonitoring**
```typescript
// Tracks Core Web Vitals
- Runs only in production
- Feature-flagged (NEXT_PUBLIC_ENABLE_PERFORMANCE_MONITORING)
- Lazy loads web-vitals library
- Sends metrics to /api/analytics/web-vitals
```

**useLazyLoad**
```typescript
// Lazy loads content on scroll
- Uses IntersectionObserver API
- Returns ref and isVisible state
- Useful for images, heavy components
```

**useLocalStorage**
```typescript
// Persists state to browser localStorage
- Syncs between tabs
- Survives page refresh
- Use for: preferences, drafts, cache
```

**useToast**
```typescript
// Manages toast notifications
- Queue-based system
- Customizable duration
- Accessibility-aware
```

**useDebounce**
```typescript
// Debounces rapid updates
- Useful for search, auto-save
- Reduces API calls
- Configurable delay
```

**useClickOutside**
```typescript
// Detects clicks outside element
- Close modals, dropdowns
- Ref-based targeting
- Event listener cleanup
```

**usePagination**
```typescript
// Manages pagination state
- Current page tracking
- Total pages calculation
- Page change callbacks
```

### Global State Pattern (Not Yet Implemented)

For future global state needs, recommended approaches:
1. **React Context** - For small, non-frequently-updated data
2. **Zustand** - Lightweight state management
3. **Redux** - Complex, multi-module state
4. **SWR/React Query** - Server state management

---

## 6. Module Breakdown by Feature

### Core Modules

**Utility Module** (`lib/`)
- Purpose: Shared functions and constants
- Exports: className utilities, validators, formatters
- Dependency: Tailwind, clsx, tailwind-merge
- No dependencies on React

**Hook Module** (`hooks/`)
- Purpose: Reusable React logic
- Exports: usePerformanceMonitoring, useLazyLoad, etc.
- Dependency: React, browser APIs
- Can depend on lib/ utilities

**Component Module** (`components/`)
- Purpose: Reusable UI elements
- Exports: Button, Input, Card, etc.
- Dependency: React, Radix UI, Tailwind, hooks
- Can depend on lib/ and hooks/

**Page Module** (`app/`)
- Purpose: Application pages and layout
- Exports: Pages, layouts, middleware
- Dependency: Components, hooks, utilities
- Server components by default (faster)

**Type Module** (`types/`)
- Purpose: Shared TypeScript definitions
- Exports: Interfaces and types
- Dependency: None (only types)
- Imported everywhere

---

## 7. Dependency Tree

```
Pages (app/)
├── Metadata (Next.js)
├── Components (components/ui)
│   ├── Hooks (hooks/)
│   │   └── Utils (lib/)
│   │       └── Types (types/)
│   ├── Radix UI (npm)
│   │   └── React (npm)
│   └── Tailwind CSS (npm)
└── Middleware (middleware.ts)

Utility Functions (lib/)
├── Constants
├── Validators
├── Formatters
└── Types (types/)

Custom Hooks (hooks/)
├── React API
├── Browser API
└── Utils (lib/)

Components (components/)
├── React
├── Radix UI (npm)
├── Hooks (hooks/)
├── Utils (lib/)
├── Tailwind CSS
└── Types (types/)
```

---

## 8. Performance Architecture

### Optimization Layers

**Build-Time Optimization**
```
Next.js Build
├─ Static Generation (SSG) for pages
├─ Metadata generation
├─ CSS extraction (Tailwind)
├─ JavaScript minification (SWC)
├─ Tree-shaking (unused code removal)
└─ Code splitting (route-based)
```

**Delivery Optimization**
```
Vercel CDN
├─ Global edge caching
├─ Image optimization (AVIF/WebP)
├─ Gzip compression
├─ HTTP/2 multiplexing
└─ IPv6 support
```

**Runtime Optimization**
```
Browser
├─ Lazy component imports (next/dynamic)
├─ Intersection Observer for lazy loading
├─ Web Vitals monitoring
├─ CSS-in-JS optimized
└─ No layout shifts (CLS < 0.1)
```

### Performance Monitoring

```
Web Vitals Tracked:
├─ LCP (Largest Contentful Paint)
│   └─ Measures: When main content is visible
│   └─ Target: < 2.5s
├─ FID (First Input Delay) / INP
│   └─ Measures: Input responsiveness
│   └─ Target: < 100ms
├─ CLS (Cumulative Layout Shift)
│   └─ Measures: Visual stability
│   └─ Target: < 0.1
├─ FCP (First Contentful Paint)
│   └─ Measures: First paint
│   └─ Target: < 1.8s
└─ TTFB (Time to First Byte)
    └─ Measures: Server response time
    └─ Target: < 600ms
```

---

## 9. Security Architecture

### Security Layers

**Middleware Security**
```typescript
// middleware.ts runs on every request

Security Headers:
├─ X-Content-Type-Options: nosniff
│   └─ Prevents MIME type sniffing
├─ X-Frame-Options: DENY
│   └─ Prevents clickjacking
├─ X-XSS-Protection: 1; mode=block
│   └─ Enables XSS filter
├─ Referrer-Policy: strict-origin-when-cross-origin
│   └─ Controls referrer info
└─ Permissions-Policy: camera=(), microphone=(), geolocation=()
    └─ Disables sensitive APIs
```

**Content Security Policy**
```javascript
// next.config.js images CSP
contentSecurityPolicy: "default-src 'self'; script-src 'none'; sandbox;"

// Allows only inline SVGs with sandboxing
// Blocks external scripts
// Restricts content origins
```

**Production Environment**
```javascript
// Remove console logs in production
compiler: {
  removeConsole: process.env.NODE_ENV === "production"
}

// Remove powered-by header
poweredByHeader: false
```

**No Vulnerabilities**
- ✅ Dependencies regularly updated
- ✅ No hardcoded secrets
- ✅ No SQL injection risk (no database)
- ✅ Input validation framework ready
- ✅ HTTPS enforced on Vercel

---

## 10. Scalability Considerations

### Current Scalability
**Perfect for:** Content sites, documentation, portfolios, boilerplates
**Scales with:** Content updates, not user load

### To Add Scalability

**For Dynamic Data:**
```
1. Add database layer (PostgreSQL, MongoDB)
2. Implement API endpoints
3. Add caching layer (Redis)
4. Use SWR/React Query for client
```

**For Users:**
```
1. Implement authentication (Auth0, NextAuth)
2. Add user database
3. Implement sessions/JWT
4. Add rate limiting (Vercel limits)
```

**For Traffic:**
```
Vercel automatically scales:
├─ Serverless functions auto-scale
├─ CDN handles traffic spikes
├─ Edge caching reduces origin load
└─ No infrastructure management needed
```

---

## Conclusion

Mitan's architecture is **modern, performant, and secure**:
- ✅ Serverless deployment ready
- ✅ Static generation optimized
- ✅ Performance monitoring built-in
- ✅ Security hardened
- ✅ Easily extensible
- ✅ Scales with Vercel
