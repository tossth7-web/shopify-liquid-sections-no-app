# Shopify Liquid Sections (No App, Zero Monthly Fees)

Lightweight, copy-paste **Shopify Online Store 2.0** `.liquid` sections that replace single-purpose `$7–$15/mo` storefront apps with native Liquid, CSS, and minimal vanilla JS.

![Zero-Fee Shopify Conversion Sections Preview](assets/demo-shopify-sections.gif)

No third-party scripts. No monthly SaaS fees. No bloated hydration bundles.

---

## Included in This Free Repo

| File | What it does | Replaces |
| :--- | :--- | :--- |
| [`sections/zf-countdown-announcement.liquid`](sections/zf-countdown-announcement.liquid) | Countdown & Free Shipping Announcement Bar with `tabular-nums` (zero jitter), invalid-date guard, ISO UTC (`Z` / offset) parsing, and full Theme Editor controls | `$5–$15/mo` countdown bar apps |
| [`tools/Shopify-Profit-ROAS-Calculator.xlsx`](tools/Shopify-Profit-ROAS-Calculator.xlsx) | Plug-and-play SKU profit margin, Break-Even ROAS, and monthly net profit spreadsheet | Paid Excel templates |

### Highlights of `zf-countdown-announcement.liquid`
- **Zero external requests**: inline scoped `<style>` and a tiny vanilla `<script>` that only runs when the timer is enabled.
- **Zero layout jitter**: uses `font-variant-numeric: tabular-nums` so ticking digits never shift the bar width.
- **Safe date handling**: parses ISO timestamps with explicit UTC (`Z`) or offset, and hides the timer cleanly (`isNaN(target)`) instead of freezing at `00d 00h 00m 00s`.
- **100% OS 2.0 customizable**: message, end date, expired text, colors, font size, vertical padding, and link directly in Theme Editor.

---

## 2-Minute Install Guide

1. In Shopify Admin, go to **Online Store → Themes**.
2. Click **`...`** next to your live theme → **Edit code**.
3. Under **`sections`**, click **Add a new section** → name it **`zf-countdown-announcement`** (`.liquid`).
4. Paste the contents of [`sections/zf-countdown-announcement.liquid`](sections/zf-countdown-announcement.liquid) and click **Save**.
5. Open **Themes → Customize**, click **Add section**, and select **`ZF Countdown Bar`**.

Full step-by-step instructions are in [`INSTALL-GUIDE.md`](INSTALL-GUIDE.md).

---

## Preview

| Countdown & Sticky ATC | FAQ & Comparison Slider | ROAS Calculator |
| :---: | :---: | :---: |
| ![Countdown and Sticky ATC](assets/preview-1-countdown-sticky-atc.png) | ![FAQ and Comparison Slider](assets/preview-2-faq-comparison-slider.png) | ![ROAS Calculator](assets/preview-3-roas-calculator.png) |

---

## Tutorials (Replace Shopify Apps with Pure Liquid)

1. [How I Replaced a $15/mo Shopify Countdown Bar App with 194 Lines of Pure Liquid](https://dev.to/alice_43/how-i-replaced-a-15mo-shopify-countdown-bar-app-with-194-lines-of-pure-liquid-zero-external-4p6k)
2. [How to Build a Zero-JS Shopify FAQ Accordion + Automatic FAQPage SEO Schema in Pure Liquid](https://dev.to/alice_43/how-to-build-a-zero-js-shopify-faq-accordion-automatic-faqpage-seo-schema-in-pure-liquid-4h3f)
3. [How to Build a Shopify Sticky Add-to-Cart Bar in Pure Liquid (Zero Apps, Mobile-Ready)](https://dev.to/alice_43/how-to-build-a-shopify-sticky-add-to-cart-bar-in-pure-liquid-zero-apps-mobile-ready-2ob7)

---

## Need More Sections?

The free repo gives you the **Countdown Announcement Bar** and **Profit/ROAS Calculator**.

If you want to replace the rest of your monthly UI apps with one-time, copy-paste OS 2.0 Liquid, the **Pro Pack (v1.1)** adds 5 more conversion sections:

- **Sticky Add-to-Cart Bar** (mobile & desktop, native `{% form 'product' %}` variant selector)
- **Zero-JS FAQ Accordion** (native `<details>` + clean `FAQPage` JSON-LD structured data)
- **Before & After Image Comparison Slider** (touch & mouse draggable)
- **"Us vs. Others" Comparison Table**
- **Trust Badges & Guarantee Strip**
- Plus the full `Shopify-Profit-ROAS-Calculator.xlsx` and **14-day refund guarantee**

👉 **[Get the Pro Pack on Gumroad ($9 Early-Bird, regular $29)](https://tossmith.gumroad.com/l/cclqaq?utm_source=github&utm_medium=readme&utm_campaign=v1_1)**

---

## Compatibility & License

- Compatible with Shopify **Online Store 2.0** themes (Dawn, Refresh, Sense, Impulse, Prestige, etc.).
- Released under the [MIT License](LICENSE) for the free starter section in this repository.
