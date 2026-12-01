> **Audit checklist — reference only. Read `docs/ai/checklists/README.md` before using it.**
> The rule files in `docs/ai/*.md` and `AGENTS.md` **override** anything in this file.
> - Commands here that touch a database, production, cloud resources or user data **MUST NOT** be run without the user's permission (`SECURITY.md` §1).
> - "Read every file" means every file **relevant to the audit scope** the user approved.
> - Findings are **reported**, not fixed, unless the user asks for fixes.
> - Tool, framework and version names are examples, not facts about this project.

# Universal Performance Audit Checklist

## Purpose

This checklist is a comprehensive, project-agnostic guide for auditing the performance of any web application. It covers frontend, backend, network, database, and infrastructure concerns. Use it as a systematic walkthrough — every item is a potential source of performance degradation. Not every item applies to every project; skip what is irrelevant and focus on what matches your stack.

## How to Use with a Local LLM

Provide the LLM with this checklist alongside your codebase (or relevant excerpts). Use the prompt template in Appendix B. Ask the LLM to walk through each section, identify which items apply, flag violations, and suggest fixes with code examples. For large codebases, audit one section at a time. Feed the LLM configuration files, bundle analysis output, Lighthouse reports, and relevant source files as context.

---

## 1. Core Web Vitals

### Largest Contentful Paint (LCP) — Target: < 2.5s

- [ ] Identify the LCP element on each key page (hero image, heading, video poster, etc.)
- [ ] Ensure the LCP resource is not lazy-loaded
- [ ] Preload the LCP image or resource with `<link rel="preload">`
- [ ] Serve the LCP image from the same origin or a fast CDN (avoid redirect chains)
- [ ] Avoid CSS background images for LCP elements (use `<img>` for discoverability)
- [ ] Ensure server response time (TTFB) is under 800ms for LCP pages
- [ ] Remove render-blocking CSS and JS that delays LCP
- [ ] Inline critical CSS required to render the LCP element
- [ ] Avoid client-side rendering for LCP content — use SSR or SSG
- [ ] Set explicit `width` and `height` on the LCP image to avoid layout recalculation
- [ ] Use `fetchpriority="high"` on the LCP image element
- [ ] Avoid chains of redirects before the document loads
- [ ] Minimize the number of resources loaded before LCP (reduce critical request depth)
- [ ] Ensure fonts required for LCP text are preloaded or use `font-display: optional`
- [ ] Verify LCP is measured with real user monitoring (RUM), not just lab data
- [ ] Check LCP on slow 3G and 4G throttled connections
- [ ] Verify LCP across mobile and desktop viewports separately

### First Input Delay (FID) / Interaction to Next Paint (INP) — Target: < 200ms (INP)

- [ ] Identify long tasks (> 50ms) on the main thread during page load
- [ ] Break long JavaScript tasks into smaller chunks using `setTimeout`, `requestIdleCallback`, or `scheduler.yield()`
- [ ] Defer non-critical JavaScript execution until after first interaction
- [ ] Avoid synchronous XHR or heavy computation during event handlers
- [ ] Use `requestAnimationFrame` for visual updates triggered by user input
- [ ] Profile input event handlers — ensure they complete within a single frame (< 16ms)
- [ ] Avoid forced synchronous layouts inside event handlers
- [ ] Minimize JavaScript execution during page load to reduce input delay
- [ ] Use `isInputPending()` API to yield to user input during long tasks
- [ ] Audit third-party scripts that may block the main thread
- [ ] Measure INP across all interactive elements, not just the first click
- [ ] Ensure click, keydown, and pointerdown handlers are lightweight
- [ ] Avoid layout thrashing in scroll and resize handlers
- [ ] Test INP on low-end mobile devices (Moto G Power or similar)
- [ ] Use web workers for CPU-intensive operations triggered by user interaction
- [ ] Verify that event delegation is used where appropriate to reduce listener count

### Cumulative Layout Shift (CLS) — Target: < 0.1

- [ ] Set explicit `width` and `height` attributes on all images and videos
- [ ] Use CSS `aspect-ratio` for responsive media containers
- [ ] Reserve space for ads, embeds, and iframes with fixed dimensions or `min-height`
- [ ] Avoid injecting content above existing content after initial render
- [ ] Use `font-display: swap` or `optional` to prevent invisible text causing layout shift
- [ ] Ensure web fonts have size-adjusted fallbacks (`size-adjust`, `ascent-override`, `descent-override`)
- [ ] Avoid dynamically inserted banners, cookie notices, or notification bars that push content down
- [ ] Pin fixed/sticky elements so they do not shift surrounding content
- [ ] Avoid animations that trigger layout (use `transform` and `opacity` only)
- [ ] Ensure skeleton screens or placeholders match the final content dimensions
- [ ] Test CLS with slow network conditions (fonts, images loading late)
- [ ] Verify CLS score accounts for the full page lifecycle, not just initial load
- [ ] Check for late-loading JavaScript that modifies DOM structure
- [ ] Ensure FOIT (Flash of Invisible Text) and FOUT (Flash of Unstyled Text) are minimized
- [ ] Avoid CSS that depends on JavaScript to determine element size
- [ ] Verify no layout shifts occur during route transitions in SPAs

### Measurement & Monitoring

- [ ] Run Lighthouse in CI on every pull request for key pages
- [ ] Set up real user monitoring (RUM) with CrUX, web-vitals library, or equivalent
- [ ] Monitor Core Web Vitals in production dashboards (Grafana, Datadog, etc.)
- [ ] Set performance budgets for LCP, INP, and CLS and alert on regressions
- [ ] Test on real devices, not just emulators
- [ ] Compare lab data (Lighthouse) with field data (CrUX) and investigate discrepancies
- [ ] Track performance metrics per route or page template, not just site-wide averages
- [ ] Monitor 75th percentile, not just median, for all Core Web Vitals
- [ ] Establish a performance regression testing workflow in CI

---

## 2. Bundle & Asset Size

### JavaScript Bundle Analysis

- [ ] Run a bundle analyzer (webpack-bundle-analyzer, source-map-explorer, @next/bundle-analyzer) and review output
- [ ] Identify the top 10 largest modules in the bundle
- [ ] Check total JavaScript transferred on initial page load (target: < 200KB compressed)
- [ ] Check total JavaScript parsed and executed (target: < 600KB uncompressed)
- [ ] Identify duplicate packages (multiple versions of the same library)
- [ ] Check for full library imports where partial imports suffice (e.g., `import _ from 'lodash'` vs `import debounce from 'lodash/debounce'`)
- [ ] Verify moment.js or similar heavy date libraries are replaced with lighter alternatives (date-fns, dayjs)
- [ ] Check for unnecessary polyfills for modern browsers
- [ ] Review `node_modules` inclusions that should be externalized or replaced
- [ ] Verify no development-only code (debug logs, devtools) ships to production

### Tree-Shaking

- [ ] Verify the bundler is configured for tree-shaking (production mode, ES modules)
- [ ] Ensure dependencies publish ES module builds (`"module"` or `"exports"` in package.json)
- [ ] Check for side effects that prevent tree-shaking (`"sideEffects": false` in package.json)
- [ ] Verify barrel files (index.ts re-exports) do not defeat tree-shaking
- [ ] Audit re-exported namespaces that pull in entire modules
- [ ] Confirm unused exports from local modules are eliminated in the production build
- [ ] Test tree-shaking effectiveness by comparing build output with and without specific imports

### Code Splitting

- [ ] Implement route-based code splitting (each route loads only its own code)
- [ ] Use dynamic `import()` for large features not needed on initial load
- [ ] Split vendor bundles from application code
- [ ] Ensure below-the-fold components are lazy-loaded
- [ ] Verify modals, dialogs, drawers, and tooltips are loaded on demand
- [ ] Split locale/translation files — load only the active language
- [ ] Ensure heavy visualization libraries (charts, maps, editors) are dynamically imported
- [ ] Verify admin-only code is not included in user-facing bundles
- [ ] Review chunk naming and caching (use content hashes in filenames)
- [ ] Set a maximum chunk size threshold and alert when exceeded
- [ ] Ensure critical path code is in the initial chunk, not split unnecessarily
- [ ] Use `/* webpackChunkName: "..." */` or framework equivalents for meaningful chunk names

### Lazy Loading

- [ ] Lazy-load images below the fold with `loading="lazy"` or Intersection Observer
- [ ] Lazy-load iframes and embedded content
- [ ] Lazy-load non-critical UI components (tabs, accordions, carousels)
- [ ] Implement `React.lazy()` or framework equivalent for component-level splitting
- [ ] Use Suspense boundaries with meaningful loading fallbacks
- [ ] Verify lazy-loaded content has appropriate placeholder dimensions
- [ ] Avoid lazy-loading above-the-fold content
- [ ] Lazy-load comments, reviews, and user-generated content sections

### Dead Code Elimination

- [ ] Run dead code detection tools (ts-prune, knip, depcheck)
- [ ] Remove unused dependencies from package.json
- [ ] Remove unused exports and functions from the codebase
- [ ] Remove unused CSS classes and selectors
- [ ] Remove feature flags for features that have been fully rolled out or abandoned
- [ ] Remove deprecated API endpoints and their client-side code
- [ ] Audit test utilities or storybook-only code leaking into production bundles
- [ ] Verify build output does not contain unreachable code branches

---

## 3. Image Optimization

### Format Selection

- [ ] Serve images in WebP format as the primary format
- [ ] Serve images in AVIF format for browsers that support it (better compression)
- [ ] Use `<picture>` element with `<source>` for format fallbacks (AVIF > WebP > JPEG/PNG)
- [ ] Use SVG for icons, logos, and simple illustrations
- [ ] Use CSS gradients or shapes instead of images where possible
- [ ] Avoid PNG for photographic content (use WebP/AVIF/JPEG)
- [ ] Avoid JPEG for images requiring transparency (use WebP/AVIF/PNG)
- [ ] Use animated WebP or video instead of GIF for animations
- [ ] Consider using JPEG XL where supported for high-quality images

### Responsive Images

- [ ] Use `srcset` and `sizes` attributes to serve appropriately sized images
- [ ] Generate multiple image sizes at build time or via an image CDN
- [ ] Ensure images are not served at sizes larger than their display dimensions
- [ ] Use `srcset` with `w` descriptors for responsive layouts
- [ ] Use `srcset` with `x` descriptors for fixed-size images on retina displays
- [ ] Define `sizes` attribute accurately (avoid `sizes="100vw"` when the image is not full-width)
- [ ] Verify art direction use cases use `<picture>` with media queries
- [ ] Test image sizes at common breakpoints (320, 768, 1024, 1440, 1920)

### Compression & Quality

- [ ] Compress all images before serving (lossy for photos, lossless for graphics)
- [ ] Set JPEG quality to 75-85% for most use cases
- [ ] Set WebP quality to 75-80% for most use cases
- [ ] Use progressive JPEG for large hero images
- [ ] Strip EXIF metadata from images to reduce file size
- [ ] Audit image file sizes — flag images over 200KB
- [ ] Use image optimization in the build pipeline (imagemin, sharp, squoosh)
- [ ] Verify thumbnails and previews are generated at actual display size, not full resolution

### Loading & Delivery

- [ ] Serve images from a CDN with global edge locations
- [ ] Use `loading="lazy"` on below-the-fold images
- [ ] Use `decoding="async"` on non-critical images
- [ ] Use `fetchpriority="high"` on the LCP image
- [ ] Preload hero/LCP images with `<link rel="preload" as="image">`
- [ ] Use blur-up or LQIP (Low Quality Image Placeholder) technique for progressive loading
- [ ] Verify image caching headers are set correctly (long max-age with content hashes)
- [ ] Use an image CDN (Cloudinary, imgix, Vercel Image Optimization) for on-the-fly resizing and format conversion
- [ ] Implement content-visibility for off-screen image sections
- [ ] Audit the number of image requests on initial page load

### Framework-Specific

- [ ] Use `next/image` (Next.js), `nuxt-image` (Nuxt), or equivalent optimized image components
- [ ] Verify the image component applies lazy loading, responsive sizing, and format optimization
- [ ] Configure image domains and remote patterns correctly
- [ ] Verify placeholder (blur, empty, or custom) is configured for a smooth loading experience
- [ ] Ensure image optimization does not degrade quality below acceptable thresholds

---

## 4. Font Optimization

### Font Loading Strategy

- [ ] Use `font-display: swap` for body text to avoid invisible text during load
- [ ] Use `font-display: optional` for non-critical decorative fonts
- [ ] Consider `font-display: fallback` for a balance between swap and optional
- [ ] Preload critical fonts with `<link rel="preload" as="font" type="font/woff2" crossorigin>`
- [ ] Self-host fonts instead of loading from Google Fonts or other third-party CDNs (eliminates DNS lookup and connection overhead)
- [ ] Use WOFF2 format exclusively (best compression, broad browser support)
- [ ] Verify fonts are served with correct `Content-Type` and CORS headers
- [ ] Limit the total number of font files loaded (target: < 4 font files)

### Subsetting

- [ ] Subset fonts to include only the characters used in the application
- [ ] Use `unicode-range` in `@font-face` to load subsets on demand
- [ ] Remove unused font weights and styles from the font files
- [ ] For Latin-only content, use a Latin subset instead of the full Unicode range
- [ ] Use tools like glyphhanger, pyftsubset, or fonttools for subsetting

### Fallbacks & Layout Stability

- [ ] Define system font fallbacks that closely match the web font metrics
- [ ] Use `size-adjust`, `ascent-override`, `descent-override`, `line-gap-override` for metric-compatible fallbacks
- [ ] Use `@font-face` `size-adjust` to reduce CLS caused by font swapping
- [ ] Test pages with fonts disabled to verify content remains readable
- [ ] Use the CSS Font Loading API for programmatic font load detection if needed
- [ ] Verify no layout shift occurs when web fonts load

### Audit

- [ ] Measure the total size of all font files loaded (target: < 100KB compressed)
- [ ] Check for unused `@font-face` declarations in CSS
- [ ] Verify fonts are cached with long max-age (immutable if content-hashed)
- [ ] Audit font requests in the network waterfall — ensure they start early
- [ ] Check for font-related render blocking in the critical rendering path

---

## 5. CSS Performance

### Unused CSS

- [ ] Measure total CSS size transferred (target: < 50KB compressed for initial load)
- [ ] Use PurgeCSS, UnCSS, or framework-built-in tree-shaking to remove unused CSS
- [ ] Audit CSS frameworks (Bootstrap, Tailwind) — ensure unused utilities are purged
- [ ] Remove deprecated or legacy CSS that no longer matches any DOM elements
- [ ] Split CSS per route to avoid loading styles for unvisited pages
- [ ] Check for duplicate CSS rules across stylesheets
- [ ] Remove vendor-prefixed properties that are no longer needed for target browsers

### Critical CSS

- [ ] Inline critical above-the-fold CSS in the `<head>` to avoid render blocking
- [ ] Use tools (critical, critters, penthouse) to extract and inline critical CSS
- [ ] Load non-critical CSS asynchronously with `media="print" onload="this.media='all'"`
- [ ] Verify critical CSS does not exceed 14KB (fits in the initial TCP congestion window)
- [ ] Ensure critical CSS is regenerated when templates change

### CSS-in-JS

- [ ] Measure the runtime cost of CSS-in-JS libraries (styled-components, emotion, etc.)
- [ ] Consider zero-runtime CSS-in-JS alternatives (vanilla-extract, Linaria, Panda CSS)
- [ ] Ensure CSS-in-JS generates static styles at build time where possible
- [ ] Avoid dynamic styles that force runtime computation on every render
- [ ] Profile CSS-in-JS overhead in React DevTools or Chrome Performance tab
- [ ] Check for excessive `<style>` tag injection in the DOM
- [ ] Verify server-side rendering properly extracts and inlines CSS-in-JS styles

### Layout & Rendering

- [ ] Avoid CSS properties that trigger layout recalculation on every frame (top, left, width, height in animations)
- [ ] Use `transform` and `opacity` for animations (compositor-only properties)
- [ ] Use `will-change` sparingly and only on elements that will animate
- [ ] Avoid `@import` in CSS files (blocks parallel downloading)
- [ ] Reduce CSS selector complexity — avoid deeply nested selectors (> 3 levels)
- [ ] Avoid universal selectors (`*`) in performance-critical selectors
- [ ] Use `contain: layout` or `content-visibility: auto` for off-screen sections
- [ ] Minimize use of expensive CSS properties (box-shadow, filter, backdrop-filter) on animated elements
- [ ] Avoid forced synchronous layout by batching DOM reads and writes
- [ ] Use CSS `contain` property to limit the scope of layout and paint operations

---

## 6. JavaScript Runtime Performance

### Main Thread Blocking

- [ ] Profile the main thread with Chrome DevTools Performance tab
- [ ] Identify all long tasks (> 50ms) and investigate their cause
- [ ] Break synchronous loops over large datasets into chunked asynchronous work
- [ ] Move heavy computation (parsing, sorting, filtering large arrays) to web workers
- [ ] Avoid synchronous file reads, JSON.parse of large payloads on the main thread
- [ ] Defer non-critical initialization code with `requestIdleCallback`
- [ ] Use `scheduler.postTask()` API for priority-based task scheduling
- [ ] Audit startup code — minimize work done before first paint
- [ ] Ensure `DOMContentLoaded` and `load` event handlers are lightweight
- [ ] Avoid blocking the main thread during route transitions

### Web Workers

- [ ] Identify CPU-intensive tasks that can be offloaded to web workers
- [ ] Use web workers for data processing, sorting, filtering, and search indexing
- [ ] Use web workers for image processing and canvas operations
- [ ] Use Comlink or similar library to simplify worker communication
- [ ] Consider SharedArrayBuffer for zero-copy data sharing between threads
- [ ] Pool web workers for recurring tasks to avoid spawn overhead
- [ ] Ensure web workers do not hold references to DOM (they cannot access it)

### Event Handling

- [ ] Debounce scroll, resize, and mousemove event handlers (100-300ms)
- [ ] Throttle input handlers for search-as-you-type (200-500ms)
- [ ] Use passive event listeners for scroll and touch events (`{ passive: true }`)
- [ ] Use `requestAnimationFrame` to batch visual updates
- [ ] Avoid expensive operations inside `requestAnimationFrame` callbacks
- [ ] Use event delegation on parent elements instead of individual listeners on many children
- [ ] Remove event listeners when components unmount or elements are removed
- [ ] Use `AbortController` to cancel pending fetch requests on navigation

### Data Processing

- [ ] Avoid `JSON.parse()` on payloads larger than 1MB on the main thread
- [ ] Use streaming JSON parsers for very large responses
- [ ] Paginate or virtualize rendering of large lists (> 100 items)
- [ ] Use indexed data structures (Map, Set) instead of linear array searches
- [ ] Memoize expensive computations with caching (LRU cache, memoization functions)
- [ ] Avoid deep cloning large objects — use structural sharing or immutable data structures
- [ ] Use `ArrayBuffer` and typed arrays for binary data processing
- [ ] Avoid creating excessive temporary objects that increase garbage collection pressure

---

## 7. React / Framework Performance

### Unnecessary Re-renders

- [ ] Use React DevTools Profiler to identify components that re-render without visible changes
- [ ] Enable "Highlight updates" in React DevTools to visualize re-render frequency
- [ ] Identify components that re-render due to parent state changes unrelated to their props
- [ ] Ensure context providers are granular — avoid single large context for all app state
- [ ] Split context into multiple smaller contexts to reduce consumer re-renders
- [ ] Avoid passing new object/array references as props on every render
- [ ] Avoid defining functions inline in JSX when they cause child re-renders
- [ ] Check that list items re-render only when their specific data changes

### Memoization

- [ ] Use `React.memo()` on components that receive the same props frequently
- [ ] Use `useMemo()` for expensive derived computations
- [ ] Use `useCallback()` for functions passed as props to memoized children
- [ ] Avoid over-memoization — do not memoize trivial computations (the check can cost more than the computation)
- [ ] Verify memoization dependencies are stable (no new references on every render)
- [ ] Use `useRef()` for values that should persist across renders without triggering re-renders
- [ ] Profile before and after memoization to verify actual improvement

### Virtualization

- [ ] Virtualize long lists (> 50 items) with react-window, react-virtuoso, or TanStack Virtual
- [ ] Virtualize large tables and grids
- [ ] Ensure virtualized lists maintain scroll position on data updates
- [ ] Use windowing for infinite scroll implementations
- [ ] Verify virtualized items are measured correctly for variable-height content
- [ ] Test virtualized lists with keyboard navigation and screen readers

### Component Design

- [ ] Use stable `key` props on list items (avoid using array index as key when items reorder)
- [ ] Lift state up only as far as necessary — avoid hoisting state to the root unnecessarily
- [ ] Colocate state with the component that needs it
- [ ] Use composition (children prop, render props) to avoid prop drilling and unnecessary re-renders
- [ ] Avoid deeply nested component trees that propagate re-renders
- [ ] Use `React.lazy()` with `Suspense` for route-level and feature-level code splitting
- [ ] Ensure error boundaries do not cause entire subtrees to unmount unnecessarily

### Server Components vs Client Components

- [ ] Default to server components; use client components only when interactivity is needed
- [ ] Verify `"use client"` is placed as deep in the tree as possible
- [ ] Avoid importing server-only libraries in client components
- [ ] Use server components for data fetching to avoid client-side waterfalls
- [ ] Ensure large static content (markdown, docs) is rendered in server components
- [ ] Verify serialization boundaries — avoid passing non-serializable props from server to client components
- [ ] Audit the client component boundary to minimize the client-side JavaScript payload

### State Management

- [ ] Evaluate whether global state management is necessary or if local state suffices
- [ ] Avoid storing derived data in state — compute it instead
- [ ] Use selectors to subscribe to specific slices of state (avoid full-store subscriptions)
- [ ] Use atomic state management (Jotai, Recoil) for fine-grained reactivity when applicable
- [ ] Batch state updates to avoid multiple re-renders in a single event handler
- [ ] Avoid storing server data in client state — use server state management (TanStack Query, SWR)
- [ ] Normalize nested data structures to avoid deep updates and re-renders
- [ ] Profile the cost of state management middleware (logging, persistence, devtools)

---

## 8. Network Performance

### Protocol & Compression

- [ ] Verify HTTP/2 (or HTTP/3) is enabled on the server and CDN
- [ ] Enable Brotli compression for text-based assets (HTML, CSS, JS, JSON, SVG)
- [ ] Fall back to gzip for clients that do not support Brotli
- [ ] Verify `Content-Encoding` headers in responses confirm compression is active
- [ ] Minimize the number of unique origins to reduce DNS lookups and TLS handshakes
- [ ] Use connection coalescing with HTTP/2 to reduce connection overhead
- [ ] Enable OCSP stapling to speed up TLS handshake
- [ ] Consider HTTP/3 (QUIC) for improved performance on lossy networks

### Resource Hints

- [ ] Use `<link rel="preconnect">` for critical third-party origins
- [ ] Use `<link rel="dns-prefetch">` for non-critical third-party origins
- [ ] Use `<link rel="preload">` for critical resources discovered late (fonts, above-fold images, key scripts)
- [ ] Use `<link rel="prefetch">` for resources needed on the next likely navigation
- [ ] Use `<link rel="modulepreload">` for ES module scripts
- [ ] Avoid over-prefetching — it wastes bandwidth and can hurt mobile users on metered connections
- [ ] Audit resource hints periodically — remove stale ones that no longer apply
- [ ] Use `fetchpriority` attribute (high, low, auto) to signal resource importance

### Caching Headers

- [ ] Set `Cache-Control: public, max-age=31536000, immutable` for fingerprinted/hashed static assets
- [ ] Set `Cache-Control: no-cache` (revalidation on each request) for HTML documents
- [ ] Use `ETag` and `Last-Modified` headers for conditional requests
- [ ] Verify CDN respects and propagates caching headers from the origin
- [ ] Set appropriate `Vary` headers to prevent cache pollution
- [ ] Audit `Set-Cookie` headers — cookies prevent CDN caching of responses
- [ ] Use `stale-while-revalidate` directive for assets that can tolerate brief staleness

### API & Data Fetching

- [ ] Minimize the number of API calls on initial page load
- [ ] Batch multiple API calls into a single request where possible (GraphQL, composite APIs)
- [ ] Use pagination or cursor-based pagination for large data sets
- [ ] Implement request deduplication to avoid identical concurrent requests
- [ ] Use optimistic updates for user actions to reduce perceived latency
- [ ] Compress API response payloads — avoid sending unused fields
- [ ] Use GraphQL field selection or REST sparse fieldsets to fetch only needed data
- [ ] Implement API response caching (TanStack Query, SWR, Apollo Client cache)
- [ ] Set appropriate `stale-while-revalidate` policies for cached API data
- [ ] Abort in-flight requests when the user navigates away or starts a new request
- [ ] Use streaming responses (NDJSON, Server-Sent Events) for large data transfers

### Service Workers

- [ ] Implement a service worker for offline support and cache-first strategies
- [ ] Use workbox or similar library for service worker cache management
- [ ] Cache static assets (JS, CSS, images, fonts) in the service worker cache
- [ ] Implement stale-while-revalidate strategy for API responses
- [ ] Precache critical assets during service worker installation
- [ ] Version service worker caches and clean up old caches on activation
- [ ] Ensure service worker updates do not break active sessions
- [ ] Avoid caching overly large payloads in the service worker cache

---

## 9. Database & Query Performance

### Query Optimization

- [ ] Identify slow queries using database query logs or slow query monitoring
- [ ] Ensure all queries used in list pages have appropriate indexes
- [ ] Check for N+1 query patterns — use eager loading, joins, or dataloaders
- [ ] Avoid `SELECT *` — select only the columns needed
- [ ] Use `EXPLAIN` / `EXPLAIN ANALYZE` to verify query plans use indexes
- [ ] Avoid full table scans on large tables
- [ ] Optimize `ORDER BY` queries with composite indexes that cover the sort
- [ ] Avoid correlated subqueries — rewrite as joins or CTEs
- [ ] Limit result sets with `LIMIT` and `OFFSET` (or cursor-based pagination)
- [ ] Avoid `OFFSET`-based pagination for deep pages — use keyset/cursor pagination
- [ ] Minimize the use of `DISTINCT` and `GROUP BY` on unindexed columns
- [ ] Audit ORM-generated queries for inefficiency (lazy loading, unnecessary joins)
- [ ] Use database-level aggregations instead of application-level counting and summing

### Indexing

- [ ] Add indexes on all columns used in `WHERE`, `JOIN`, and `ORDER BY` clauses
- [ ] Use composite indexes for queries that filter on multiple columns
- [ ] Ensure composite index column order matches query filter order (most selective first)
- [ ] Avoid over-indexing — each index adds write overhead
- [ ] Use partial indexes for queries that filter on a common condition
- [ ] Use covering indexes to avoid table lookups for read-heavy queries
- [ ] Audit unused indexes and remove them
- [ ] Monitor index size and fragmentation
- [ ] Use full-text search indexes for text search instead of `LIKE '%term%'`

### Connection Management

- [ ] Use connection pooling (PgBouncer, HikariCP, Prisma connection pool, etc.)
- [ ] Set appropriate pool sizes based on expected concurrency and database limits
- [ ] Monitor connection pool saturation and wait times
- [ ] Close idle connections to free database resources
- [ ] Use read replicas for read-heavy workloads
- [ ] Implement connection retry logic with exponential backoff
- [ ] Verify connection timeouts are set to avoid hanging requests

### Caching Layer

- [ ] Cache frequently read, rarely changed data (user profiles, configuration, catalogs)
- [ ] Use Redis, Memcached, or equivalent in-memory cache for hot data
- [ ] Implement cache invalidation strategy (TTL, event-driven, write-through)
- [ ] Cache computed aggregations and dashboards
- [ ] Use database query result caching for repeated identical queries
- [ ] Avoid caching data that changes on every request
- [ ] Monitor cache hit rates and eviction rates
- [ ] Ensure cache keys are deterministic and collision-free

### Schema & Data Design

- [ ] Normalize data to reduce redundancy but denormalize strategically for read performance
- [ ] Use appropriate data types (avoid storing numbers as strings, use appropriate integer sizes)
- [ ] Archive or partition old data to keep active tables small
- [ ] Use database-level constraints to enforce data integrity (cheaper than application-level checks)
- [ ] Audit row sizes — avoid storing large blobs in frequently queried tables
- [ ] Use JSONB columns judiciously — index specific paths if queried
- [ ] Implement soft deletes carefully — ensure queries filter deleted records efficiently

---

## 10. Server Performance

### Response Time & TTFB

- [ ] Measure Time to First Byte (TTFB) for key pages (target: < 800ms, ideally < 200ms)
- [ ] Profile server-side rendering time — identify slow data fetching or computation
- [ ] Implement server-side caching for rendered pages (full-page cache, fragment cache)
- [ ] Use streaming SSR to send HTML in chunks as data becomes available
- [ ] Optimize database queries that block page rendering
- [ ] Avoid synchronous external API calls that block response — parallelize or cache
- [ ] Monitor server response times in production with APM tools (New Relic, Datadog, OpenTelemetry)
- [ ] Set response time SLAs and alert on p95/p99 regressions

### Serverless & Edge

- [ ] Measure cold start times for serverless functions (target: < 500ms)
- [ ] Minimize function bundle size to reduce cold start time
- [ ] Keep serverless functions warm with scheduled pings if cold starts are unacceptable
- [ ] Use provisioned concurrency for latency-critical serverless functions
- [ ] Deploy latency-sensitive logic to edge functions (Cloudflare Workers, Vercel Edge Functions)
- [ ] Use edge caching for personalized content that can be assembled at the edge
- [ ] Avoid importing large SDKs in serverless functions — use lightweight alternatives
- [ ] Monitor serverless function duration and memory usage to optimize cost and performance
- [ ] Set appropriate memory allocation for serverless functions (more memory = faster CPU)

### Streaming & Incremental Rendering

- [ ] Use streaming HTML responses to send the shell before data-dependent content
- [ ] Use React Server Components streaming with Suspense boundaries
- [ ] Implement incremental static regeneration (ISR) for semi-static pages
- [ ] Use on-demand revalidation to refresh specific pages without full rebuilds
- [ ] Implement partial prerendering for pages with static shells and dynamic content
- [ ] Use `Transfer-Encoding: chunked` for large API responses

### Infrastructure

- [ ] Ensure the server is geographically close to the majority of users (or use a CDN)
- [ ] Use a reverse proxy (nginx, Caddy) for static asset serving and TLS termination
- [ ] Configure keep-alive connections to reduce TCP handshake overhead
- [ ] Set appropriate connection limits and rate limiting to prevent overload
- [ ] Monitor CPU, memory, and I/O utilization on servers
- [ ] Use horizontal scaling (auto-scaling groups) for traffic spikes
- [ ] Implement graceful shutdown to avoid dropping in-flight requests during deployments
- [ ] Use health checks and readiness probes for load balancer routing

---

## 11. Caching Strategy

### Browser Cache

- [ ] Verify all static assets have long-lived `Cache-Control` headers with content hashes
- [ ] Ensure HTML documents use `no-cache` (revalidate) rather than `no-store`
- [ ] Use `immutable` directive for fingerprinted assets to skip revalidation
- [ ] Verify `Service-Worker` cache covers offline-critical assets
- [ ] Audit `localStorage` and `sessionStorage` usage — avoid storing large data
- [ ] Use IndexedDB for client-side caching of structured data (> 5MB)
- [ ] Implement a cache busting strategy for breaking changes (new hash, new filename)
- [ ] Ensure `Vary` headers do not cause unnecessary cache fragmentation

### CDN Cache

- [ ] Serve static assets through a CDN (CloudFront, Cloudflare, Fastly, Vercel)
- [ ] Verify CDN cache hit rates for static assets (target: > 90%)
- [ ] Configure CDN cache TTLs appropriate for content freshness requirements
- [ ] Use cache tags or surrogate keys for granular CDN cache invalidation
- [ ] Ensure dynamic content that should not be cached is excluded from CDN caching
- [ ] Use CDN edge caching for API responses where appropriate
- [ ] Monitor CDN bandwidth and cache eviction rates
- [ ] Configure CDN to serve stale content while revalidating in the background
- [ ] Test cache behavior with authenticated vs unauthenticated requests

### Application-Level Cache

- [ ] Cache API responses in client-side state management (TanStack Query, SWR, Apollo)
- [ ] Set appropriate stale times and garbage collection times for cached queries
- [ ] Implement optimistic cache updates for mutations
- [ ] Use background refetching to keep cached data fresh
- [ ] Deduplicate identical requests made within a short window
- [ ] Cache computed values (selectors, derived state) to avoid redundant computation
- [ ] Implement request memoization in server components to avoid duplicate data fetching within a single render

### Cache Invalidation

- [ ] Define a clear invalidation strategy for each cache layer
- [ ] Use event-driven invalidation (webhooks, pub/sub) for real-time data
- [ ] Use TTL-based expiration for data that can tolerate staleness
- [ ] Implement cache versioning to handle schema changes
- [ ] Test cache invalidation paths — verify stale data is not served after updates
- [ ] Monitor for cache stampede (thundering herd) and implement locking or stale-while-revalidate
- [ ] Document cache lifetimes and invalidation triggers for each cached entity

---

## 12. Memory Management

### Memory Leaks

- [ ] Profile memory usage with Chrome DevTools Memory tab (heap snapshots, allocation timeline)
- [ ] Check for event listeners that are never removed (addEventListener without removeEventListener)
- [ ] Check for setInterval and setTimeout that are never cleared
- [ ] Check for closures that hold references to large objects or DOM nodes
- [ ] Verify WebSocket and EventSource connections are closed on component unmount
- [ ] Check for global variables and caches that grow unboundedly
- [ ] Verify React `useEffect` cleanup functions properly dispose resources
- [ ] Check for detached DOM nodes (DOM nodes removed from the tree but still referenced in JS)
- [ ] Audit `MutationObserver`, `IntersectionObserver`, and `ResizeObserver` — ensure they are disconnected when no longer needed
- [ ] Test for memory leaks during SPA navigation — take heap snapshots before and after navigating back and forth
- [ ] Check for map/object caches without size limits or eviction policies
- [ ] Verify AbortController is used to cancel fetch requests on unmount

### Garbage Collection

- [ ] Avoid creating excessive short-lived objects in hot paths (loops, animation frames)
- [ ] Reuse objects and arrays instead of creating new ones in performance-critical code
- [ ] Use object pools for frequently created and destroyed objects
- [ ] Monitor GC pauses in Chrome DevTools Performance tab
- [ ] Avoid patterns that create hidden classes or deoptimize V8 (polymorphic functions, delete operator)
- [ ] Use `WeakMap` and `WeakSet` for caches keyed by objects to allow garbage collection
- [ ] Use `WeakRef` and `FinalizationRegistry` for optional caching of expensive objects
- [ ] Avoid large string concatenations in loops — use array join or template literals

### Server-Side Memory

- [ ] Monitor server process memory usage (RSS, heap used, heap total)
- [ ] Set appropriate memory limits for Node.js processes (`--max-old-space-size`)
- [ ] Implement streaming for large file processing instead of loading entire files into memory
- [ ] Close database connections and file handles properly
- [ ] Avoid global caches that grow without bounds on the server
- [ ] Implement graceful memory limit handling — restart processes that exceed thresholds
- [ ] Use streaming JSON serialization for large API responses
- [ ] Profile server-side memory with `--inspect` flag and Chrome DevTools

---

## 13. Third-Party Scripts

### Audit & Inventory

- [ ] Create an inventory of all third-party scripts loaded on the site
- [ ] Measure the total size and load time contribution of each third-party script
- [ ] Identify third-party scripts that block the main thread (use Chrome DevTools, Lighthouse)
- [ ] Evaluate whether each third-party script is still needed and actively used
- [ ] Check for third-party scripts that load additional fourth-party scripts
- [ ] Audit third-party scripts for privacy compliance (GDPR, CCPA)
- [ ] Verify third-party scripts do not introduce security vulnerabilities (XSS, data exfiltration)
- [ ] Review third-party script SLAs for uptime and performance

### Loading Strategy

- [ ] Load non-critical third-party scripts with `async` or `defer` attributes
- [ ] Use the facade pattern for heavy widgets (chat, video players, maps) — show a static preview and load the real widget on interaction
- [ ] Delay non-critical third-party scripts until after page load or user interaction
- [ ] Use `requestIdleCallback` to initialize third-party scripts during idle time
- [ ] Self-host third-party scripts when possible to reduce DNS lookups and gain cache control
- [ ] Use resource hints (`preconnect`, `dns-prefetch`) for critical third-party origins
- [ ] Load analytics scripts asynchronously and verify they do not block rendering
- [ ] Avoid synchronous third-party script tags in the `<head>`

### Impact Mitigation

- [ ] Set a performance budget for total third-party script size
- [ ] Use Content Security Policy (CSP) to restrict which third-party scripts can execute
- [ ] Use iframe sandboxing for untrusted third-party widgets
- [ ] Monitor third-party script performance continuously — detect regressions
- [ ] Implement a consent management platform that defers scripts until consent is given
- [ ] Use `loading="lazy"` for third-party iframes (YouTube, maps, social embeds)
- [ ] Consider using Partytown to run third-party scripts in a web worker
- [ ] Implement fallback behavior when third-party scripts fail to load
- [ ] Regularly re-evaluate alternatives to heavy third-party scripts

---

## 14. Mobile Performance

### Network-Aware Loading

- [ ] Use the Network Information API (`navigator.connection`) to adapt content quality
- [ ] Serve lower-resolution images on slow connections
- [ ] Reduce the number of requests on slow connections
- [ ] Implement data saver mode that defers non-essential content
- [ ] Use `Save-Data` client hint header to serve lightweight responses from the server
- [ ] Prefetch less aggressively on metered connections
- [ ] Test performance on simulated 3G (slow) and 4G (fast) connections
- [ ] Test performance on real mobile devices, not just desktop emulation

### Touch & Interaction

- [ ] Ensure touch targets are at least 48x48px
- [ ] Remove the 300ms tap delay (use `touch-action: manipulation`)
- [ ] Use passive touch event listeners for scroll-related handlers
- [ ] Ensure scroll is smooth and does not jank (60fps)
- [ ] Avoid `hover` states that cause layout changes on touch devices
- [ ] Test pull-to-refresh, swipe gestures, and other touch interactions for responsiveness
- [ ] Ensure modals and overlays do not cause scroll lock issues on iOS

### Viewport & Rendering

- [ ] Set `<meta name="viewport" content="width=device-width, initial-scale=1">` correctly
- [ ] Avoid layout shifts caused by dynamic viewport height on mobile (use `dvh` units)
- [ ] Use `prefers-reduced-motion` media query to disable or simplify animations for users who prefer reduced motion
- [ ] Reduce animation complexity on low-powered devices
- [ ] Use `content-visibility: auto` for long pages to skip rendering of off-screen content
- [ ] Minimize DOM depth and total DOM node count (target: < 1500 nodes)
- [ ] Avoid complex CSS filters and backdrop effects on mobile (expensive on GPU)
- [ ] Test paint and composite performance on mobile with Chrome DevTools rendering tab

### Mobile-Specific Optimizations

- [ ] Audit page weight — target < 1MB total transfer size on mobile
- [ ] Minimize the number of HTTP requests on mobile (target: < 50)
- [ ] Use responsive breakpoints to avoid loading desktop-only assets on mobile
- [ ] Implement adaptive serving — different component trees for mobile vs desktop if needed
- [ ] Test with CPU throttling (4x or 6x slowdown) to simulate low-end devices
- [ ] Verify the application works in low-memory conditions (test on devices with 2GB RAM)
- [ ] Audit memory usage on long-lived SPA sessions on mobile (memory leaks are more impactful)
- [ ] Use the `memory` property of `performance` API to monitor JS heap size at runtime
- [ ] Verify back/forward cache (bfcache) compatibility for instant back navigation

---

## Appendix A: Quick Commands to Measure Performance

### Lighthouse

```bash
# Run Lighthouse from the command line
npx lighthouse https://example.com --output html --output-path ./lighthouse-report.html

# Run Lighthouse in CI (JSON output for automated checks)
npx lighthouse https://example.com --output json --output-path ./lighthouse-report.json --chrome-flags="--headless --no-sandbox"

# Run Lighthouse for mobile
npx lighthouse https://example.com --preset=desktop --output html --output-path ./lighthouse-desktop.html

# Run Lighthouse with specific categories
npx lighthouse https://example.com --only-categories=performance --output json
```

### Bundle Analysis

```bash
# Next.js bundle analyzer
ANALYZE=true npx next build

# Webpack bundle analyzer (standalone)
npx webpack-bundle-analyzer stats.json

# Generate webpack stats file
npx webpack --profile --json > stats.json

# Source map explorer
npx source-map-explorer build/static/js/*.js

# Check package sizes before installing
npx bundlephobia <package-name>

# Find duplicate packages in node_modules
npx depcheck

# Find unused exports
npx knip

# Check cost of individual imports
npx import-cost
```

### Chrome DevTools

```
# Open DevTools Performance tab
1. Open Chrome DevTools (F12)
2. Go to Performance tab
3. Click Record, interact with the page, then Stop
4. Analyze the flame chart for long tasks and layout/paint events

# Memory profiling
1. Open Chrome DevTools > Memory tab
2. Take a heap snapshot before and after an action
3. Compare snapshots to find detached DOM nodes and growing objects

# Network waterfall
1. Open Chrome DevTools > Network tab
2. Enable "Disable cache" checkbox
3. Throttle to "Slow 3G" or "Fast 3G"
4. Reload the page and analyze the waterfall

# Coverage analysis (unused CSS and JS)
1. Open Chrome DevTools > Sources tab > Coverage (Ctrl+Shift+P > "Coverage")
2. Click Record, reload the page, interact
3. Review unused bytes per file

# Core Web Vitals in DevTools
1. Open Chrome DevTools > Performance tab
2. Check "Web Vitals" checkbox
3. Record a session — LCP, CLS, and INP events appear on the timeline

# Rendering tab (paint flashing, layout shift regions)
1. Chrome DevTools > Rendering tab (Ctrl+Shift+P > "Rendering")
2. Enable "Paint flashing" to see repainted areas
3. Enable "Layout Shift Regions" to see CLS visually
```

### Web Vitals Measurement (In Code)

```javascript
// Install: npm install web-vitals
import { onLCP, onINP, onCLS, onFCP, onTTFB } from 'web-vitals';

onLCP(console.log);
onINP(console.log);
onCLS(console.log);
onFCP(console.log);
onTTFB(console.log);
```

### Server-Side Profiling

```bash
# Node.js profiling
node --inspect server.js
# Then open chrome://inspect in Chrome

# Node.js CPU profiling
node --prof server.js
node --prof-process isolate-*.log > processed-profile.txt

# Node.js heap dump
node --expose-gc -e "global.gc(); const v8 = require('v8'); v8.writeHeapSnapshot();"

# Monitor Node.js memory usage
node -e "setInterval(() => { const m = process.memoryUsage(); console.log('RSS:', (m.rss/1024/1024).toFixed(1), 'MB', 'Heap:', (m.heapUsed/1024/1024).toFixed(1), 'MB'); }, 1000)"
```

### Network & Compression

```bash
# Check if Brotli/gzip is enabled
curl -s -H "Accept-Encoding: br,gzip" -I https://example.com | grep -i content-encoding

# Check response headers for caching
curl -s -I https://example.com/static/app.js | grep -i -E "cache-control|etag|last-modified|content-encoding"

# Measure TTFB
curl -o /dev/null -s -w "DNS: %{time_namelookup}s\nConnect: %{time_connect}s\nTLS: %{time_appconnect}s\nTTFB: %{time_starttransfer}s\nTotal: %{time_total}s\n" https://example.com

# Check HTTP/2 support
curl -s -o /dev/null -w "%{http_version}\n" https://example.com
```

---

## Appendix B: Prompt Template for Local LLM Performance Audit

Use the following prompt template when feeding this checklist to a local LLM for automated audit. Replace the placeholders with your actual project files and data.

```
You are a senior performance engineer. Audit the provided web application for
performance issues using the checklist below. For each section:

1. Identify which checklist items apply to this project.
2. For each applicable item, determine whether it PASSES, FAILS, or NEEDS INVESTIGATION.
3. For each FAIL, provide a specific code fix or configuration change.
4. Prioritize findings by impact: CRITICAL, HIGH, MEDIUM, LOW.

Project context:
- Framework: [Next.js / React / Vue / etc.]
- Hosting: [Vercel / AWS / etc.]
- Database: [PostgreSQL / MongoDB / etc.]
- Key pages to audit: [homepage, dashboard, product page, etc.]

Files provided:
- package.json (for dependency audit)
- next.config.js / webpack.config.js (for build configuration)
- Lighthouse report (JSON) — if available
- Bundle analyzer output — if available
- Key page components: [list files]
- API routes: [list files]
- Database queries / ORM models: [list files]

Checklist:
[Paste the full checklist from this document]

Output format:
For each section, produce a table:
| # | Item | Status | Impact | Finding | Recommendation |
|---|------|--------|--------|---------|----------------|

End with a prioritized action plan: top 10 changes that will have the most impact,
ordered by effort-to-impact ratio.
```

### Targeted Audit Prompts

```
# Bundle size audit
Analyze the attached bundle analyzer output and package.json.
Identify the top 10 largest dependencies and suggest lighter alternatives.
Find any duplicate packages or unnecessary imports.

# Image audit
Review all <img> tags and image-related code in the provided files.
Check for missing lazy loading, missing width/height, oversized images,
and suboptimal formats. Suggest specific fixes.

# Database query audit
Review the provided ORM models and API routes.
Identify N+1 queries, missing indexes, unoptimized queries, and
missing pagination. Provide corrected query code.

# React re-render audit
Analyze the provided React components for unnecessary re-renders.
Check for missing memoization, unstable references, and oversized
context providers. Provide specific refactored code.

# Core Web Vitals audit
Given the attached Lighthouse report, identify the top causes of
poor LCP, INP, and CLS scores. For each issue, provide a specific
code or configuration fix with expected impact.
```
