# Shopify Speed Optimization Checklist

The checklist I run on every Shopify store before I change any code. It takes about 15 minutes and shows what is slowing a store down and what to fix first.

## Targets (Core Web Vitals, "good" range)
- LCP (main content loads): 2.5 seconds or less
- INP (response to taps): 200 milliseconds or less
- CLS (layout jumping): 0.1 or less

## The checklist
1. **Apps:** count installed apps and flag any that are unused
2. **Leftover code:** check `theme.liquid` and snippets for code from uninstalled apps
3. **Script weight:** list third-party scripts in DevTools (Network tab) and note the heaviest
4. **Render-blocking code:** find CSS and JavaScript that delay the first paint
5. **Hero image:** make sure the first big image is not lazy loaded and is sized correctly
6. **Image size:** no image should be much larger than the space it fills
7. **Lazy loading:** images below the fold lazy load, with width and height set
8. **Fonts:** limit families and weights, and use `font-display: swap`
9. **Layout shift:** reserve space for images, banners, embeds and app widgets
10. **Server response (TTFB):** note how long the store takes to start responding
11. **Third-party widgets:** chat, reviews and popups should load late
12. **Duplicate libraries:** check for the same library loaded more than once, such as jQuery

## How to test
- Run [PageSpeed Insights](https://pagespeed.web.dev/) on mobile first, then desktop
- Run Lighthouse in Chrome DevTools
- Test before and after every change

## Safe workflow
1. Duplicate your live theme
2. Make every change on the copy
3. Test, compare before and after, and publish only when you approve

## Need help?
Want this run on your store? [Message me on Upwork](https://www.upwork.com/freelancers/~0146d6116bf5ce755f) and send your store link.
