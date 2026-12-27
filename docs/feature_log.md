# FlexFlow Agency Portfolio - Feature Log & Dependency Graph

## Visual Architecture & Dependency Graph

```mermaid
flowchart TD
    subgraph CoreEngine["Core Client Engine"]
        NAV["FEAT-002: Navigation & Header"]
        TRANSIT["FEAT-001: Kinetic Telemetry Transit (SPA Engine)"]
        LENIS["FEAT-003: Lenis Smooth Scroll"]
        SPELLS["FEAT-007: Design Spells Micro-interactions"]
    end

    subgraph Pages["Client Product Surfaces"]
        HOME["Homepage (index.html)"]
        ABOUT["Entity & Founders (/about)"]
        WORK["Portfolio & Standalone Cases (/work/*)"]
        SERVICES["Services (services.html)"]
        SERVICE_PAGES["Individual Service Deep Dives"]
        BLOG["Blog Hub & GEO Cluster (4 Live Posts)"]
        CONTACT["Contact & Cal.com Booking"]
    end

    subgraph GEOInfra["AI Search & Indexing Pipeline"]
        GEO["FEAT-012: OAI-SearchBot, IndexNow, Schema & llms.txt"]
        PARETO["FEAT-013: Pareto 20/80 SEO & WebP LCP Optimization"]
    end

    subgraph ShowcaseComponents["Showcase & Interactive Modules"]
        SHOWCASE["FEAT-004: Wispr Flow Case Showcase"]
        HERO_SCAN["FEAT-005: Interactive Hero Scanner"]
        CALC["FEAT-006: Budget & Sprint Calculators"]
        PORTFOLIO_GRID["FEAT-009: Work Portfolio Filter & Cards"]
    end

    TRANSIT --> NAV
    TRANSIT --> HOME
    TRANSIT --> ABOUT
    TRANSIT --> WORK
    TRANSIT --> SERVICES
    TRANSIT --> SERVICE_PAGES
    TRANSIT --> BLOG
    TRANSIT --> CONTACT
    GEO -.->|Indexes & Exposes Clean Entities| HOME
    GEO -.->|Indexes & Exposes Clean Entities| ABOUT
    GEO -.->|Indexes & Exposes Clean Entities| WORK
    GEO -.->|Indexes & Exposes Clean Entities| BLOG
    PARETO -.->|Tightens Titles, Clean /contact & /about Links, WebP LCP| HOME
    PARETO -.->|Contextual Proof & Guide Links| SERVICE_PAGES

    HOME --> SHOWCASE
    HOME --> HERO_SCAN
    HOME --> CALC
    WORK --> PORTFOLIO_GRID

    TRANSIT -.->|Rehydrates on DOM Swap with Clean Datasets| SPELLS
    TRANSIT -.->|Rehydrates on DOM Swap with Clean Datasets| SHOWCASE
    TRANSIT -.->|Smooth Scroll Sync on Hash Change| LENIS
```

## Feature Changelog & Status Tracking

| Feature ID | Feature Name | Status | Last Modified | Impact / Summary of Changes |
| :--- | :--- | :--- | :--- | :--- |
| **FEAT-001** | Kinetic Telemetry Page Transition | Resolved / Fixed | 2026-11-13 | Fixed `popstate` history resolution by adding `currentRenderedPath` state tracking and `cleanInitDatasets()` to rehydrate interactive spells on back/forward navigation. |
| **FEAT-004** | Wispr Flow Case Showcase | Updated | 2026-11-13 | Slide 0 (ABC Group) excised; Slide 1 (Voyage India) promoted to active Slide 0; Zara Salon shifted to Slide 1. |
| **FEAT-008** | Case Study Content (ABC Tile) | Removed | 2026-11-13 | ABC Tile completely removed from `index.html`, `work.html`, `performance-marketing.html`, `llms.txt`, `llms-full.txt`, and `vercel.json`. |
| **FEAT-009** | Work Portfolio Grid | Updated | 2026-11-13 | Removed `#abc-tile-ads` card; Voyage India promoted to lead performance case study. |
| **FEAT-011** | Blog Hub & GEO Content Cluster | Updated | 2026-11-20 | Published 3 passage-optimized GEO/Entity/LCP articles, updated `Blog` JSON-LD, and added `noindex` to `blog/template.html`. |
| **FEAT-012** | GEO/AEO Crawler, IndexNow & Entity Architecture | Active | 2026-11-20 | Added `OAI-SearchBot`/`Perplexity-User`/`Bingbot` rules, IndexNow key & script, standalone `/about`, `/work/travel-agency-ads`, `/work/salon-ads`, repaired `index.html`/`work.html` JSON-LD, fixed canonicals & OG images, synced `llms.txt`/`llms-full.txt`/`sitemap.xml`, and added `docs/offsite-geo-checklist.md`. |
| **FEAT-013** | Pareto 20/80 Technical & On-Page SEO Sprint | Active | 2026-12-27 | Tightened all 20 `<title>` tags under 58 chars with commercial keywords; aligned `/` & `/services` headings; eliminated 40 dead `/contact?...` links and JS query builders; fixed 43 `/#about` links to `/about`; added contextual service → case study/blog links; converted 6 oversized JPEGs (2,996 KB) to WebP (193 KB, -93.6%); wired verified LinkedIn Company, Clutch, and Crunchbase URLs into `Organization.sameAs` on `index.html` and `about.html`. |
| **FEAT-008** | Case Study Replacement (Millennium Advisory) | Updated | 2026-12-27 | Removed Zara Salon & Spa (`/work/salon-ads`) across all pages, `sitemap.xml`, `llms.txt`, and `llms-full.txt`; published `/work/millennium-advisory-ads` (Dubai UAE, AED 3.35 winning CPL, 341 qualified leads, 99.7% CRM contact rate) with cropped Meta Ads Manager WebP proof + `301` redirect in `vercel.json`. |
