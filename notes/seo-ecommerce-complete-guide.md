# SEO for Indexable eCommerce Sites — Complete Guide

> **Source:** [Gemini Chat — SEO for Indexable eCommerce Sites](https://gemini.google.com/share/74b73b46ac35)
> **Created:** February 24, 2026 | **Published:** February 24, 2026

---

## Table of Contents

1. [Building a Search-Engine-Friendly eCommerce Site](#1-building-a-search-engine-friendly-ecommerce-site)
2. [SEO-Friendly Health & Beauty Category Structure](#2-seo-friendly-health--beauty-category-structure)
3. [Best Tech Stacks for Health & Beauty](#3-best-tech-stacks-for-health--beauty)
4. [Free & Non-Opinionated Open-Source Stacks](#4-free--non-opinionated-open-source-stacks)
5. [Building From Scratch vs. Headless — The Weighting](#5-building-from-scratch-vs-headless--the-weighting)
6. [What "Headless" Really Means](#6-what-headless-really-means)
7. [Why MedusaJS Over Pure Scratch](#7-why-medusajs-over-pure-scratch)
8. [MedusaJS Deep Dive — Examples, Learning Curve, Cost & Vibe Coding](#8-medusajs-deep-dive--examples-learning-curve-cost--vibe-coding)
9. [Zero-Budget Blueprint](#9-zero-budget-blueprint)

---

## 1. Building a Search-Engine-Friendly eCommerce Site

eCommerce sites face unique challenges — massive duplicate content from product filters, JavaScript-heavy pages that crawlers can't read, and thin product descriptions copied from manufacturers. Getting the technical SEO right from the start is crucial.

### 1.1 Master the Site Architecture

Search engines send "crawlers" to navigate your site. If your site is a maze, crawlers will get lost and leave before indexing all your products. You need a **flat site architecture**, meaning any product should be reachable within 3 clicks from the homepage.

- **Logical Hierarchy:** `Homepage > Category > Sub-category > Product`
- **Breadcrumb Navigation:** Always implement breadcrumbs (e.g., `Home > Men's Clothing > Shoes > Sneakers`). This helps users navigate and gives search engines clear contextual clues about your site's structure. Use `BreadcrumbList` schema markup.
- **Internal Linking:** Link to related products or top-selling items from your product pages. This distributes "link juice" and encourages crawlers to discover more pages.

### 1.2 Tame Faceted Navigation & Duplicate Content

This is the **number one reason eCommerce sites fail at indexing.** Features that allow users to sort or filter products (by color, size, price, etc.) generate thousands of unique URLs for the exact same content. This wastes your "crawl budget."

- **Canonical Tags (`rel="canonical"`):** Tell search engines which version of a URL is the "master" copy. If a red shirt can be reached via `site.com/shirts?color=red` and `site.com/red-shirts`, canonicalize one to the other.
- **Parameter Handling:** In Google Search Console, specify how Google should handle specific URL parameters (like `?sort=price`) so it doesn't waste time crawling identical pages.
- **`robots.txt`:** Block search engines from crawling low-value pages like customer shopping carts, checkout pages, and internal search result pages.

### 1.3 Build a Strong Technical Foundation

Search engines prioritize sites that offer a great user experience.

- **Mobile-First Indexing:** Google indexes the mobile version of your site first. Ensure your theme is fully responsive, buttons are easy to tap, and text is readable without zooming.
- **Page Speed (Core Web Vitals):** Compress product images, use a Content Delivery Network (CDN), and minify CSS/JavaScript. Slow eCommerce sites suffer in rankings and conversion rates.
- **XML Sitemaps:** Generate a dynamic XML sitemap that updates automatically when you add or remove products. Submit this directly to search engines.
- **SSL Certificate:** Ensure your site uses HTTPS. Security is a ranking factor and non-negotiable for stores handling payment data.

### 1.4 Optimize On-Page Content

Do **not** copy and paste manufacturer descriptions. If you do, your site will have the exact same text as hundreds of other retailers, and search engines will likely ignore your page.

- **Unique Product Descriptions:** Write original, engaging descriptions that highlight benefits, not just features.
- **Keyword-Rich URLs:** Keep URLs clean and readable. Use `site.com/category/mens-running-shoes` instead of `site.com/cat123/prod456`.
- **Title Tags & Meta Descriptions:** Every category and product page needs a unique title and description. Include primary keywords and clear calls to action (e.g., "Buy," "Free Shipping").
- **Image Alt Text:** Search engines cannot "see" images. Use descriptive alt text for every product photo (e.g., `alt="Men's black Nike running shoe side view"`) to rank in Google Images.

### 1.5 Implement Structured Data (Schema Markup)

Schema markup is code you add to your site to help search engines understand your content. For eCommerce, **Product Schema is absolutely essential.**

- **Rich Snippets:** Adding Schema allows your products to appear as "Rich Results" in Google, displaying the price, star ratings, and stock availability right on the search results page. This drastically improves click-through rates.
- **Types to Include:** `Product`, `Offer`, `AggregateRating`, and `BreadcrumbList`.

### 1.6 Submit and Monitor

Once your site is built, invite the search engines in and monitor their activity.

- **Google Search Console (GSC):** Verify your site. Submit your XML sitemap. Use the "Page Indexing" report to see which pages Google has found but chosen not to index, and fix the errors it reports.
- **Bing Webmaster Tools:** Do the same for Bing. It holds a significant market share and offers excellent diagnostic tools.

---

## 2. SEO-Friendly Health & Beauty Category Structure

The health and beauty industry is fiercely competitive. Shoppers don't just search for "face wash" — they search by skin type, specific concerns, and ingredients. To capture that traffic, your store needs a structure that mirrors how people actually search.

### 2.1 The Three SEO Pathways

Standard eCommerce sites organize strictly by product type. For beauty, you must create distinct SEO pathways for **Product Type**, **Skin/Hair Concern**, and **Key Ingredients**.

### 2.2 Category Hierarchy

#### Level 1: Primary Categories (Main Navigation)

| Category | URL |
|---|---|
| Skincare | `/skincare` |
| Haircare | `/haircare` |
| Makeup | `/makeup` |
| Bath & Body | `/bath-body` |
| Brands | `/brands` |

#### Level 2: Sub-Categories (By Product Type)

| Parent | Sub-Categories | Example URL |
|---|---|---|
| Skincare | Cleansers, Moisturizers, Serums, Masks, Sunscreen | `yoursite.com/skincare/serums` |
| Haircare | Shampoo, Conditioner, Treatments, Styling | `yoursite.com/haircare/treatments` |

#### Level 3: "Shop By" Collections (The SEO Goldmine)

This is where beauty brands **win or lose on Google**. Create dedicated landing pages for specific problems and ingredients. Do not rely solely on URL parameters.

| Collection Type | Examples | Example URL |
|---|---|---|
| **Shop By Concern** | Acne & Blemishes, Anti-Aging, Dry Skin, Frizz Control, Color Protection | `yoursite.com/concern/acne-treatments` |
| **Shop By Ingredient** | Vitamin C, Hyaluronic Acid, Retinol, Niacinamide, Salicylic Acid | `yoursite.com/ingredients/vitamin-c` |

---

## 3. Best Tech Stacks for Health & Beauty

Visuals, reviews, and site speed are the lifeblood of a beauty brand. Your tech stack should prioritize lightning-fast load times (for high-res texture and swatch photos) and robust integrations for user-generated content.

### Option A: The Lean & Agile Stack (Startups to Mid-Market)

Best for going to market quickly without hiring a team of developers.

| Component | Recommendation | Why |
|---|---|---|
| **eCommerce Platform** | Shopify or BigCommerce | Handles hosting, security, and checkout compliance natively |
| **Email & SMS Marketing** | Klaviyo | Industry standard for beauty — abandoned cart flows, replenishment reminders |
| **Reviews & UGC** | Yotpo or Okendo | Customers upload photos, filter reviews by skin type or age |
| **Customer Support** | Gorgias | Answers ingredient questions across email, Instagram, live chat |
| **Loyalty & Rewards** | Smile.io | Encourages repeat purchases |

### Option B: The Headless Commerce Stack (Scaling & Enterprise)

Best for sub-second page loads and merging rich editorial content with your storefront.

| Component | Recommendation | Why |
|---|---|---|
| **Frontend Framework** | Next.js or Shopify Hydrogen | Blazing-fast, app-like mobile experience |
| **Backend Commerce Engine** | Shopify Plus or Swell | Enterprise-grade commerce logic |
| **CMS** | Sanity or Contentful | Blog posts, ingredient glossaries, how-to guides alongside products |
| **Search & Discovery** | Algolia | Interprets queries like "vegan hydrating serum for sensitive skin" |
| **PIM** | Akeneo | Manages complex attributes (shades, sizes, ingredient lists) across hundreds of SKUs |

---

## 4. Free & Non-Opinionated Open-Source Stacks

"Non-opinionated" means the tech stack doesn't force you into a specific way of handling your data, frontend, or business logic. You aren't stuck with a pre-built "theme" or a proprietary plugin ecosystem.

### Stack 1: "JavaScript Composable" Stack (Most Flexible)

The gold standard for non-opinionated development. Swap parts of your store without rebuilding the whole thing.

| Component | Tool | License |
|---|---|---|
| **Backend (Commerce Engine)** | MedusaJS | Open Source (MIT) |
| **CMS** | Payload CMS | Open Source / Self-hosted |
| **Frontend** | Next.js (React) | Open Source |
| **Deployment** | Vercel (Free tier) or Railway | Free tier available |

**Why for Health & Beauty:** Build a "Routine Builder" quiz or an "Ingredient Dictionary" as part of your site's core code, rather than using a clunky third-party app that slows down the page.

### Stack 2: "Python/GraphQL Enterprise" Stack (Best for Data)

Best for thousands of SKUs with complex variants (e.g., 50 shades of foundation).

| Component | Tool | License |
|---|---|---|
| **Backend** | Saleor | Open Source |
| **API** | GraphQL (Native) | — |
| **Frontend** | Next.js or Remix | Open Source |
| **Storage** | PostgreSQL & S3 | Open Source / Pay-per-use |

**Why for Health & Beauty:** Perfect for "Shade Finders." Query complex color data across hundreds of SKUs without page stuttering.

### Stack 3: "Modern PHP/Laravel" Stack (Best for Rapid Scale)

Developer-friendly while staying out of your way. Best if you prefer a PHP-based environment.

| Component | Tool | License |
|---|---|---|
| **Backend** | Bagisto or Shopware (Community Edition) | Open Source |
| **Framework** | Laravel | Open Source |
| **Frontend** | Blade or Vue.js | Open Source |

**Why for Health & Beauty:** Excellent for "Subscription Boxes." Bagisto's modular nature makes recurring billing logic easier to implement for free.

### Cost Comparison

While the software for all stacks is $0 (Open Source), hosting costs vary:

| Stack | Software Cost | Minimum Hosting Cost | Best Free Option |
|---|---|---|---|
| MedusaJS + Next.js | $0 | $0 (Vercel free + Railway free) | Vercel + Home Server |
| Saleor + Next.js | $0 | ~$7/mo (needs more RAM) | Self-hosted |
| Bagisto + Laravel | $0 | ~$5/mo (standard PHP hosting) | Self-hosted |

### How These Ensure Google Indexing

- **SSR/ISR:** Using Next.js (Stacks 1 & 2) generates static HTML files for every product. Google's bot reads the price, title, and "In Stock" status in milliseconds.
- **Schema Injection:** Inject JSON-LD structured data directly into the `<head>` of your pages based on custom database fields.
- **Clean Slugs:** Unlike "opinionated" platforms that add `/products/` or `/collections/` to every URL, these stacks let you define the URL structure exactly as you want: `site.com/retinol-serum`.

---

## 5. Building From Scratch vs. Headless — The Weighting

Building an eCommerce site from scratch in 2026 is a "high-risk, high-reward" move. It's the difference between buying a high-end suit (SaaS) and weaving the fabric yourself.

### 5.1 "From Scratch" vs. "Headless" in 2026

"From scratch" rarely means writing raw SQL and vanilla PHP. It usually means choosing between:
- **Pure Custom:** Node/Python/Go backend + Custom DB
- **Headless/Composable:** MedusaJS, Saleor — open-source frameworks that give you building blocks

### 5.2 The Pros (The "Reward")

- **Performance & SEO:** Achieve near-perfect Core Web Vitals. In health/beauty, where mobile speed and high-res imagery are non-negotiable, a custom Next.js frontend can outperform a bloated SaaS theme every time.
- **Unique Logic:** Complex clinical "prescription" flows, custom quiz-based product builders, or multi-vendor health-practitioner models — "scratch" allows features that apps can't replicate.
- **Data Sovereignty:** You own your customer data entirely, vital for privacy compliance (GDPR/CCPA) in the health sector.

### 5.3 The Cons (The "Risk")

- **The "Compliance Trap":** Unless you use a provider like Stripe Elements or Embedded Checkout, you are responsible for PCI DSS compliance. Handling credit card data directly is a legal and security nightmare.
- **The Maintenance Tax:** Every time a browser updates or a security vulnerability is found in a library, you have to fix it. SaaS users sleep while you patch.
- **Integration Hell:** Building your own inventory management, tax calculation (Avalara/TaxJar), and shipping (ShipStation) integrations from zero is a massive time sink.

### 5.4 The "2026 Middle Ground" (Recommended)

If you want the "from scratch" feel without the "from scratch" suicide mission, the **MedusaJS** stack is the professional choice.

**The "Semi-Scratch" Stack:**

| Component | Tool | Role |
|---|---|---|
| **Frontend** | Next.js | SEO and speed |
| **Backend Engine** | MedusaJS | "The Shopify for developers" |
| **Database** | PostgreSQL (via Prisma) | Data layer |
| **Payments** | Stripe (Embedded Checkout) | Keeps user on your site without security risk |
| **Hosting** | Vercel or AWS | Deployment |

### 5.5 Special Considerations for Health & Beauty

- **Clinical Trust:** Use your custom build to integrate "Clinical Validation" badges and lab results directly into the product schema for better SEO.
- **Subscription Models:** Don't build the billing engine yourself. Use Stripe Billing or Recharge APIs — subscription logic is famously buggy when home-grown.
- **UGC/Video:** A custom build allows high-performance, "TikTok-style" video reviews that don't slow down page load (a major issue with Shopify apps).

### 5.6 Final Verdict

| Scenario | Choice |
|---|---|
| Unique business model (subscriptions + clinical quizzes + multi-vendor) AND $50K–$100K budget | **Build from scratch** |
| Bespoke brand experience + top-tier SEO without reinventing "Add to Cart" or security protocols | **Go Headless (Medusa/Saleor)** |

---

## 6. What "Headless" Really Means

### The Restaurant Analogy

**Traditional (Monolithic) Setup:**
The kitchen and the dining room are the same room. The chef is also the waiter. If you want to change the decor, you have to shut down the kitchen. Everything is tightly coupled.

**Headless Setup:**
The Kitchen (Backend) is completely separate from the Dining Room (Frontend). They communicate via a Waiter (API).

- **The Kitchen** doesn't care if the food is being served in a fancy dining room, a mobile app, or a smart mirror in a beauty salon. It just prepares the "data" (the food).
- **The Dining Room** doesn't care how the stove works. It just asks the Waiter for "Product #101" and displays it beautifully.

### Why Headless is the "Cheat Code" for SEO

Traditional platforms (like Shopify or WooCommerce) often force you into a specific URL structure or load heavy code you don't need.

| Advantage | Description |
|---|---|
| **Speed** | Build a frontend 100% optimized for Google's Core Web Vitals |
| **Control** | Put your "Ingredients" list exactly where Google wants to see it for rich snippets |
| **Flexibility** | Blog on `yoursite.com/blog` (CMS) feels identical to your store at `yoursite.com/shop` |

### Technical Architecture — Health & Beauty Stack

For Health & Beauty, you need to handle **high-res imagery**, **complex product relations** (like "Skin Type" filters), and **educational content**.

```
┌─────────────────────────────────────────────────────────┐
│                    ADMIN SIDE                            │
│  ┌──────────────┐         ┌──────────────────────────┐  │
│  │  MedusaJS     │         │  Payload CMS             │  │
│  │  (Products,   │         │  (Blog posts, ingredient │  │
│  │   Inventory,  │         │   glossaries, how-to     │  │
│  │   Orders)     │         │   guides)                │  │
│  └──────┬───────┘         └──────────┬───────────────┘  │
│         │                            │                   │
│         └────────────┬───────────────┘                   │
│                      │                                   │
│                  REST / GraphQL API                       │
│                      │                                   │
└──────────────────────┼───────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────────────┐
│                  FRONTEND (Next.js)                       │
│                                                          │
│  • Static HTML pages (pre-built at deploy time)          │
│  • Product pages with JSON-LD Schema                     │
│  • "Shop by Ingredient" landing pages                    │
│  • Blog/Editorial content                                │
│  • Mobile-first, Core Web Vitals optimized               │
│                                                          │
└──────────────────────────────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────────────┐
│                 GOOGLE'S CRAWLER                          │
│                                                          │
│  Sees pre-built static HTML instantly — no waiting for   │
│  JavaScript to load. Reads price, title, "In Stock"      │
│  status in milliseconds.                                 │
└──────────────────────────────────────────────────────────┘
```

**The Workflow:**
1. **Admin Side:** Upload a new "Organic Rosehip Oil" to MedusaJS (Price/Inventory) and add a deep-dive article about its benefits in Payload CMS.
2. **The API:** Both platforms "publish" this data to a central API.
3. **The Frontend:** Next.js grabs that data and builds a static HTML page.
4. **Google's Result:** Because the page is pre-built (static), Google's crawler sees the text and images instantly.

**Pro Tip for Beauty SEO:** Use the Headless CMS layer to create an "Ingredient Database." Every time you mention "Hyaluronic Acid" on a product page, it can automatically link to a dedicated SEO landing page for that ingredient — building a web of internal links that Google loves.

---

## 7. Why MedusaJS Over Pure Scratch

Choosing between MedusaJS and building from scratch is a "Buy vs. Build" debate with a twist: Medusa is a **framework**, not a finished product. It gives you the "bricks" so you don't have to fire them in a kiln yourself.

### 7.1 The "Goldilocks" Zone

Building from scratch leads to **"The Developer's Paradox"**: you spend 80% of your time building things that already exist (carts, password resets, tax logic) and only 20% on the unique features that differentiate your brand.

**What Medusa gives you out of the box:**

- **Pre-Solved Hard Problems:** Order State Machines (the logic of what happens when an item is "Paid" but "Unfulfilled") and Multi-Regionality (selling in USD and EUR with different tax rules). Building these correctly from scratch takes months.
- **Extensible Core:** Unlike Shopify (a black box), Medusa is open-source. Want to change how a "Discount" is calculated based on a user's skin-type quiz result? Write a "Subscriber" and hook into the existing discount logic — no forking needed.
- **Built-in Admin:** A professional dashboard for your warehouse/marketing team for free. Building a custom admin panel from scratch usually takes as long as building the store itself.

### 7.2 Medusa vs. Pure Scratch Comparison

| Factor | MedusaJS | Pure Scratch |
|---|---|---|
| **Time to MVP** | 2–4 weeks | 3–6 months |
| **Cart/Checkout Logic** | Built-in, battle-tested | You build & test everything |
| **Payment Integration** | Stripe/PayPal plugins ready | Write your own webhook handlers |
| **Admin Dashboard** | Included (React-based) | Build from zero (another 1-2 months) |
| **Multi-currency/Region** | Native support | Extremely complex to build correctly |
| **Customization** | Extend via Subscribers/Workflows | Unlimited (you own everything) |
| **Security (PCI-DSS)** | Tokenized workflow, battle-tested | Your responsibility entirely |
| **Community & Ecosystem** | Growing, official plugins | None — you maintain everything |

### 7.3 The "Scratch" Danger: Security & PCI-DSS 4.0

In 2026, compliance standards like PCI-DSS 4.0 are stricter than ever.

- **The Risk:** A small mistake in your "payment-complete" webhook could expose your store to massive fines or data breaches.
- **The Medusa Solution:** Medusa doesn't store credit card data. It uses a tokenized workflow with providers like Stripe or PayPal. The logic is already battle-tested by thousands of stores.

### 7.4 Ease of Deployment

#### Medusa Deployment (The "Git-Push" Workflow)

Deployed as three separate parts (Headless):

| Part | Deployment | Managed Options |
|---|---|---|
| **Backend (Node.js)** | One-click deploy | Railway, DigitalOcean, AWS Fargate |
| **Databases (PostgreSQL + Redis)** | Managed services | Supabase, Upstash |
| **Frontend (Next.js)** | GitHub auto-deploy | Vercel, Netlify |

#### Scratch Deployment (The "Manual" Workflow)

- Write your own Dockerfiles and CI/CD pipelines
- Manage environment variables and secrets without a pre-built framework to guide you
- Scaling is harder because you haven't built the backend to be "stateless" (Medusa is stateless by default)

### 7.5 Summary: Which One to Pick?

| Scenario | Recommendation |
|---|---|
| Want a custom, high-performance, SEO-friendly store but don't want to spend 3 months writing "Reset Password" and "Stock Management" | **Pick MedusaJS** |
| Building something that isn't a standard store (e.g., complex SaaS with a "buy" button) or want to learn every detail of commerce engineering | **Pick Scratch** |

---

## 8. MedusaJS Deep Dive — Examples, Learning Curve, Cost & Vibe Coding

### 8.1 Real-World Sites Built with Medusa

Medusa has moved beyond "indie" status and now powers serious scale.

| Brand | Description |
|---|---|
| **VeVe** | Massive digital collectibles (NFT) marketplace |
| **Matt Sleeps** | Popular European mattress brand — complex logistics |
| **Patyna** | High-end vintage furniture marketplace |
| **GoodChef** | Meal-kit service using Medusa's subscription capabilities |
| **Tekit** | Tech-focused marketplace leveraging multi-vendor potential |

### 8.2 The Learning Curve

If you know **TypeScript and Node.js**, you're 70% of the way there. Medusa v2 (the standard in 2026) introduced **Workflows**, which requires a mental shift.

| Experience Level | Difficulty | Notes |
|---|---|---|
| **Beginner** | Steep | You're orchestrating a backend, not editing a template |
| **JavaScript Developer** | Very Intuitive | Top-tier docs, modular architecture — learn only what you need |
| **The "Aha!" Moment** | — | Medusa doesn't tell you how to build your frontend — you just consume an API and build whatever UI you want (Next.js, Remix, or even a CLI) |

### 8.3 The Cost Breakdown (Monthly Estimates)

Medusa is Open Source (MIT), so the software is $0. But "free" is never actually free in production.

| Tier | Monthly Cost | What You Get |
|---|---|---|
| **Hobby / MVP** | $0 – $7/mo | Vercel free + Railway free + Supabase free |
| **Growing Business** | $25 – $50/mo | Dedicated hosting, managed DB, CDN |
| **Scaling / Enterprise** | $100 – $500+/mo | AWS/GCP, dedicated Redis, multiple regions |

### 8.4 Vibe Coding with Medusa

"Vibe coding" refers to using AI agents (like **Cursor**, Windsurf, or Bolt) to build features by describing the "vibe" rather than writing every line of boilerplate.

- **Medusa Agent Skills:** Medusa released official **MCP (Model Context Protocol) servers**. Point Cursor at your Medusa project and the AI "understands" the core commerce modules (Products, Carts, Orders) and can generate code that plugs in seamlessly.
- **The Workflow:** Instead of reading docs for 2 hours on how to create a "Buy One Get One" promotion, just tell Cursor: *"Create a Medusa workflow that applies a 100% discount to the cheapest item if the cart has 2+ items."* It generates the TypeScript, the tests, and the API route.
- **Why It Works:** Because Medusa is **strictly typed and modular**, AI agents are incredibly good at navigating its codebase without "hallucinating" as much as they do with messy, monolithic systems.

---

## 9. Zero-Budget Blueprint

If you are starting with zero dollars, you have to trade **time and technical effort** for capital. The headless ecosystem is very generous to developers starting out.

### 9.1 The $0 Tech Stack

| Component | Provider | Cost | Notes |
|---|---|---|---|
| **Commerce Backend** | MedusaJS | $0 | Open Source (MIT) |
| **Database** | Supabase | $0 | Free tier: 500MB PostgreSQL |
| **Cache** | Upstash | $0 | Free tier: Redis |
| **Frontend** | Next.js on Vercel | $0 | Free tier: generous for small stores |
| **CMS** | Payload CMS (self-hosted) | $0 | Open Source |
| **Search** | Meilisearch (self-hosted) | $0 | Open Source alternative to Algolia |
| **Payments** | Stripe | $0 base | Only pay per-transaction fees |
| **Email** | Resend or Postmark | $0 | Free tier available |
| **AI/Coding** | Cursor (Free Tier) | $0 | Your "developer" |

### 9.2 Strategy: How to Build for $0

#### Step 1: The Domain (The Only "Hidden" Cost)

You can use `yourbrand.vercel.app` for free, but Google hates subdomains for eCommerce — it looks untrustworthy.

- **The Hack:** Search for "Free .pp.ua domain" or use a **GitHub Student Pack** if you're a student.
- If you can find **$10**, buy a `.com`. It is the **only "non-negotiable" for SEO**.

#### Step 2: Vibe Coding with Cursor

Since you aren't paying a developer, use **Cursor (Free Tier)**.

1. Install Cursor
2. Open the terminal and run: `npx create-medusa-app@latest`
3. Use the Composer (`Cmd+I`) and tell it: *"I am building a beauty store. Set up a Next.js storefront that uses Tailwind CSS and includes a 'Shop by Skin Type' filter."*

#### Step 3: Content-Led SEO (Your Secret Weapon)

Since you can't pay for ads, you **must** win on Google.

- **Ingredient Pages:** Create a "Headless" page for every ingredient you sell (e.g., "What is Niacinamide?"). Link these to your products.
- **Schema Markup:** Use AI to ensure every product page has JSON-LD Structured Data. This makes your star ratings and prices appear directly in Google search results — for free.

### 9.3 The Deployment Reality Check

"Free" hosting (like Render or Fly.io free tiers) often has a "sleep" mode where the site takes 30 seconds to wake up. **This kills SEO.**

**The Pro Move for $0:**

| Component | Where to Host | Why |
|---|---|---|
| **Frontend** | Vercel | Always fast, always free |
| **Backend** | Home Server / Old Laptop + Cloudflare Tunnels | "Infinite" RAM/CPU for $0 while keeping public-facing speed via Cloudflare's global network |

### 9.4 Why Medusa Over Alternatives at $0

| Platform | Problem at $0 |
|---|---|
| **Shopify** | After the 3-month trial, it's $39/mo + app fees. You will go broke before ranking on Google. |
| **WooCommerce** | You need hosting ($5–$10/mo) immediately, or the site will be too slow for Google to rank. |
| **Medusa** | Develop the entire thing locally on your computer for $0 and only "deploy" when ready to launch. |

### 9.5 Success Checklist

- [ ] **Develop Locally:** Get the store perfect on your laptop first
- [ ] **Focus on Mobile:** 80% of beauty shoppers are on phones. Use Google's Lighthouse tool (free) to ensure a 90+ performance score
- [ ] **Self-Generate Content:** Use AI to write 50+ blog posts about skincare routines — this is how you get indexed without spending a dime
- [ ] **Schema on Every Page:** JSON-LD structured data for rich snippets
- [ ] **Submit Sitemap:** To Google Search Console and Bing Webmaster Tools
- [ ] **Monitor & Iterate:** Use GSC's "Page Indexing" report weekly

---

## Key Resources

| Resource | Link |
|---|---|
| MedusaJS Documentation | [docs.medusajs.com](https://docs.medusajs.com) |
| Next.js Documentation | [nextjs.org/docs](https://nextjs.org/docs) |
| Google Search Console | [search.google.com/search-console](https://search.google.com/search-console) |
| Schema.org Product Markup | [schema.org/Product](https://schema.org/Product) |
| Google Core Web Vitals | [web.dev/vitals](https://web.dev/vitals) |
| Payload CMS | [payloadcms.com](https://payloadcms.com) |
| Cursor IDE | [cursor.com](https://cursor.com) |

---

*Notes compiled from Gemini AI conversation (February 24, 2026). Always verify recommendations against the latest documentation and your specific use case.*  
*Compiled with **Composer** (Cursor AI)*
