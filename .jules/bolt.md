## 2025-07-12 - Layout Thrashing in Static Portfolios
**Learning:** Reading layout properties such as `offsetTop` or `getBoundingClientRect()` inside high-frequency DOM event listeners (like scroll and mousemove) causes forced synchronous layouts (layout thrashing) and massive performance bottlenecks.
**Action:** Always pre-calculate and cache layout properties on page load and window resize, and update elements only inside a throttled `requestAnimationFrame` callback.
