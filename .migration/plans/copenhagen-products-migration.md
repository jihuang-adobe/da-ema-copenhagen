# Copenhagen Products Page Migration Plan

## Source Page
**URL:** `https://c9df-108-6-175-67.ngrok-free.app/Copenhagen_Products.html`

## Page Analysis

A product listing page for Copenhagen smokeless tobacco featuring:

- **Header/Navigation** — Logo, nav links (Rewards, Coupons, Products, About Us, Shop), user greeting, Store Finder
- **Health warning banner** — "This product can cause gum disease and tooth loss"
- **Category filters** — 6 filter buttons: Wintergreen, Mint, Natural, Straight, Original, Other
- **Product grid** — 16 products organized by category, each with image + name + link to detail page
- **Category descriptions** — Each category has a tagline (e.g., "Premium tobacco with a bold-tasting, timeless wintergreen flavor")
- **Footer** — Help, Contact Us, Terms, Privacy, Responsibility links + copyright

## Block Mapping

| Page Section | EDS Block | Rationale |
|---|---|---|
| Navigation/Header | Header (fragment) | Standard EDS header pattern |
| Health warning | Default content | Simple text banner, styled with section metadata |
| Category filters + product grid | **Tabs** + **Cards** | Tabs for categories; Cards for product grid within each tab |
| Category descriptions | Default content (within tabs) | Tagline text above cards in each tab |
| Footer | Footer (fragment) | Standard EDS footer pattern |

## Architecture Decision

**Tabs + Cards approach:**
- Each category becomes a tab
- Each tab contains a category description (default content) + a cards block with that category's products
- Cards show: product image, product name, link to detail page
- This preserves the filtering UX using the native EDS tabs block

## Products Inventory (16 total)

| Category | Products |
|---|---|
| Wintergreen (4) | Long Cut, Pouches, Packs, Fine Cut |
| Mint (4) | Long Cut, Pouches, SPITFREE Green, SPITFREE Blue |
| Natural (1) | Extra Long Cut Natural |
| Straight (1) | Long Cut Straight |
| Original (3) | Snuff, Long Cut, Pouches |
| Other (3) | Southern Blend, Weyman's Reserve Black, Reserve |

## Checklist

- [ ] Scrape page and download all 16 product images
- [ ] Create page HTML structure with sections
- [ ] Build tabs block with 6 category tabs
- [ ] Build cards block for each category's products (image + name + link)
- [ ] Add health warning as styled default content
- [ ] Add category tagline descriptions within each tab
- [ ] Set up page metadata (title, description, og:image)
- [ ] Preview imported page in local dev server
- [ ] Validate tab switching and card grid layout
- [ ] Verify all product images render correctly
- [ ] Apply CSS styling to match original grid layout
- [ ] Compare visual fidelity with original page

---

*Ready for execution. Switch to Execute mode to begin the migration using the `page-import` skill.*
