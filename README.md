# Pakistan E-Commerce COD, AEO & Core Web Vitals Engineering Blueprint

Production engineering checklist for high-converting Pakistani Shopify stores, sub-second custom WordPress architectures, and entity-first Answer Engine Optimization (AEO / GEO).

---

## 1. Unified JSON-LD `@graph` + `/llms.txt` for AEO & GEO

AI search engines (ChatGPT Search, Perplexity, Google AI Overviews) resolve brand authority from connected entity graphs rather than isolated schema blocks. Pair a plain-text `/llms.txt` route at your root domain with a unified JSON-LD `@graph` linking `ProfessionalService`, `LocalBusiness`, and verified `sameAs` profiles:

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": ["ProfessionalService", "LocalBusiness"],
      "@id": "https://scaleforgemedia.net/#organization",
      "name": "ScaleForge Media",
      "url": "https://scaleforgemedia.net/",
      "areaServed": ["Pakistan", "Lahore", "Sheikhupura"],
      "sameAs": [
        "https://www.linkedin.com/company/scale-forge-media/",
        "https://github.com/Awan1997"
      ]
    }
  ]
}
```

Keep your `/llms.txt` concise: expose canonical service URLs, pricing/scope summaries, and primary technical guides in clean Markdown without HTML noise.

---

## 2. 90+ Mobile Core Web Vitals Checklist for Custom WordPress

Page builders add heavy DOM depth and unused CSS/JS payloads that throttle 4G mobile devices across Pakistan. Use a lean custom theme stack:

- **Preload the LCP hero image** in `<head>` with `fetchpriority="high"` and explicit `width`/`height` attributes to hold CLS near `0.00`.
- **Serve next-gen WebP/AVIF assets** with responsive `srcset` breakpoints; avoid lazy-loading above-the-fold hero media.
- **Eliminate render-blocking bloat**: dequeue unused WordPress block styles, emoji scripts, and third-party trackers; defer non-critical scripts and inline critical CSS (<14 KB).
- **Deterministic heading anchors**: inject clean `id` slugs on `<h2>` tags server-side for sticky Table of Contents navigation and Google jump-to-section links.

---

## 3. Pakistani Shopify Cash-on-Delivery (COD) RTO Engineering

Unverified COD orders drive 25–35% Return-to-Origin (RTO) rates that erode Meta Ads ROAS. Harden your checkout and dispatch pipeline:

- **Automated WhatsApp order verification**: hold AWB generation until customers confirm via a 1-tap WhatsApp reply, tagging orders `cod-verified` vs `cod-unconfirmed`.
- **Structured local address fields**: enforce separate inputs for **House / Flat No.**, **Street / Phase / Sector**, **Block / Mohalla**, and **Nearest Landmark** alongside normalized `+92 3XX` phone validation.
- **Prepaid conversion incentives & smart courier routing**: offer instant 5–10% or free-shipping perks via **Safepay**, **PayFast**, or **XPay** while routing verified COD parcels through **PostEx**, **TCS**, and **Leopards** APIs based on city-level delivery SLA and historical RTO rates.

---

## 4. Production Reference & Deep-Dive Guides

- [Shopify Development & COD Storefront Engineering](https://scaleforgemedia.net/services/shopify-development/)
- [Custom WordPress & Core Web Vitals Development](https://scaleforgemedia.net/services/wordpress-development/)
- [Technical SEO Services](https://scaleforgemedia.net/services/seo-services/)
- [AEO & GEO AI Search Optimization](https://scaleforgemedia.net/services/aeo-and-geo-optimization/)
- [How to Reduce COD Returns (RTO) on Shopify in Pakistan (2027 Guide)](https://scaleforgemedia.net/how-to-reduce-cod-returns-shopify-pakistan-2027/)
- [Answer Engine Optimization (AEO) & GEO in Pakistan (2027 Guide)](https://scaleforgemedia.net/answer-engine-optimization-aeo-geo-pakistan-2027-guide/)

Maintained by **ScaleForge Media** ([Sheikhupura Hub](https://scaleforgemedia.net/locations/sheikhupura/) · [Lahore Hub](https://scaleforgemedia.net/locations/lahore/))
