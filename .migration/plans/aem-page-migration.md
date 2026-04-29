# Copenhagen Products Page Migration Plan

## Source Page
**URL:** `https://c9df-108-6-175-67.ngrok-free.app/Copenhagen_Products.html`

## Page Analysis

The page is a product listing for Copenhagen smokeless tobacco with:
- **Health warning banner** at the top
- **Category filter tabs** (Wintergreen, Mint, Natural, Straight, Original, Other) with clear-all functionality
- **Product grid** — cards showing product image + name, organized by category
- **16 total products** across 6 categories
- **Footer** with legal links and copyright

## Block Mapping

| Page Section | EDS Block | Notes |
|---|---|---|
| Health warning banner | Default content or hero (warning variant) | Bold warning text at top |
| Category filter tabs | Tabs | 6 tabs filtering product visibility |
| Product cards grid | Cards | Image + title per card, linked to detail pages |
| Footer links | Default content (footer fragment) | Legal/copyright |

## Approach

1. **Scrape** — Download images and extract full content structure
2. **Structure** — Map to EDS sections: warning section → tabs section with cards inside each tab
3. **Block choice** — Use **tabs** block for category filters + **cards** block for product grids within each tab (or a single filterable cards block depending on complexity)
4. **Generate HTML** — Create import-ready HTML with block tables
5. **Preview** — Validate rendering in local dev server

## Key Decisions Needed

- **Tabs + Cards vs. Single Cards block**: Should each category be a separate tab with its own cards block, or one unified cards block with filter logic?
- **Filter interactivity**: Tabs block provides static tab switching; if dynamic filtering (multi-select, clear all) is needed, custom JS may be required

## Checklist

- [ ] Scrape page content and download all 16 product images
- [ ] Analyze full DOM structure and section boundaries
- [ ] Decide on tabs+cards vs. custom filter approach
- [ ] Map content to EDS blocks (tabs, cards)
- [ ] Generate structured import HTML with block tables
- [ ] Create/verify cards block supports image+title+link layout
- [ ] Preview imported page locally
- [ ] Validate product grid layout and tab switching
- [ ] Apply CSS styling to match original design
- [ ] Verify all product images render correctly

---

*Ready for execution. Switch to Execute mode to begin the migration.*
