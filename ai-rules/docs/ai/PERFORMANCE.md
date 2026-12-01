# PERFORMANCE.md — Performance Rules

> **Status:** Generic template. Applies to any stack. Platform sections apply only if the project has them.
> Deep audit: `checklists/performance.md`.

**Correct first, then fast.** Don't optimize without a reason, and don't ship obvious slowness.

---

## 1. Hard Rules

1. **Measure before optimizing.** State what is slow, how you measured it, and the number before and after. No "this should be faster" without evidence.
2. **No premature optimization.** Don't add caching, memoization, workers or complex structures to code that isn't proven slow (`CODE_REVIEW.md` §1).
3. **Never trade correctness or security for speed** (e.g. skipping validation, caching per-user data publicly).
4. **No new performance libraries** (caching layers, CDNs, workers, etc.) without approval (`AGENTS.md` §3 rule 10).
5. **Every cache has an invalidation rule**, written next to it. If you can't say when it expires, don't add it.

---

## 2. Always Avoid (any stack)

- Network or database calls inside loops (batch them; no N+1, `DATABASE.md` §4)
- Loading whole datasets when a page or a count is enough
- Repeated work that could run once (outside the loop, at startup, or memoized when proven hot)
- Blocking the main/UI thread with heavy work (move it off-thread or async)
- Unbounded growth: lists, caches, listeners, timers, subscriptions that are never cleaned up (memory leaks)
- Re-fetching data that hasn't changed

---

## 3. Platform Targets (apply only if the project has them)

**Web:** Core Web Vitals in the green: LCP < 2.5 s · INP < 200 ms · CLS < 0.1. Compressed modern images with width/height set · lazy-load below-the-fold media · code-split large routes · limit third-party scripts · cache static assets with long lifetimes and hashed file names.

**Mobile:** fast cold start · smooth scrolling (virtualized lists) · images sized for the screen · minimal background work · works on slow networks and older devices.

**Desktop / games:** stable frame rate on the minimum supported hardware · no work on the render thread that could be done elsewhere · assets loaded/unloaded per scene.

**Backend / API:** set a response-time target with the user (record it below) · timeouts on every outgoing call · pagination everywhere · indexes for frequent queries · connection pooling.

Project targets: `{{e.g. API p95 < 300 ms, app cold start < 2 s}}`

---

## 4. Performance Change Checklist

- [ ] Problem measured; before / after numbers reported
- [ ] Simplest fix that works
- [ ] Behavior unchanged (tests pass)
- [ ] Any cache has a written invalidation rule
- [ ] No new dependency without approval

---

## 5. Project-Specific Rules

<!-- rules:start -->
<!-- rules:end -->
