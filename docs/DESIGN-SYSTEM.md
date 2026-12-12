# FrostBites — Design System
Version 1.0 | Premium Fresh

## 1. Creative direction
Modern premium grocery with editorial food photography, forest green, warm cream and fresh orange. Freshness in Every Bite. Friendly, trustworthy, appetizing; no generic dashboard appearance. Use asymmetric hero, generous whitespace, varied section composition, subtle shadows and organic rounded corners. Avoid excessive gradients, boxes and animation. UI copy Indonesian.

## 2. Design tokens
| Token | Value | Usage |
|---|---|---|
| primary | #164C38 | CTA, nav, headings |
| primary-hover | #103B2B | hover |
| accent | #F28C28 | promo accent, decorative highlights |
| background | #F7F8F2 | canvas |
| mint | #DDEBDD | category backgrounds |
| surface | #FFFFFF | cards |
| text | #17251E | body |
| muted | #526357 | secondary text |
| border | #D5DED5 | separators |
| error | #B42318 | errors |
| success | #17633D | success |
| focus | #226B52 | focus outline |
Use dark text on orange; white text on forest green. Verify contrast for all combinations (AA target). Status never conveyed by color alone.

Typography: Plus Jakarta Sans headings (700–800), Manrope body (400–600), fallback system sans. Self-host licensed fonts if possible; fallback if unavailable. Desktop hero 56/64, mobile 36/42; H1 40/48, H2 32/40, H3 22/30, body 16/24, small 14/20, caption 12/16. Use tabular numerals for prices/countdown. Spacing scale 4,8,12,16,24,32,48,64,80 px. Radius 8 input, 12 button, 16 card, 24 hero, pill badges. Shadow card 0 4px 16px rgba(23,37,30,.07); hover 0 8px 24px rgba(23,37,30,.12). Focus ring 2px with 2px offset.

## 3. Layout
Max content 1280px centered; desktop gutters 32, tablet 24, mobile 16. Breakpoints 640,768,1024,1280. Product grid 2 columns mobile (1 if needed below 360), 3 tablet, 4 desktop. Category row horizontal scroll mobile; 9 categories wrap desktop. Section gaps 64 desktop/40 mobile. Header sticky with brand snowflake wordmark, search, catalog, wishlist/cart count, account; mobile compact header and bottom nav Home/Katalog/Wishlist/Keranjang/Akun. Bottom nav must not overlap content or checkout sticky CTA. Footer includes category links, demo notice, contact illustration (no fake working contact).

## 4. Components
| Component | Specification |
|---|---|
| Button | Primary forest, secondary outline, accent orange with dark text; 44–48px height; hover/focus/disabled/loading; icon-only aria-label. |
| ProductCard | 4:3 image, wishlist top right, promo badge top left, name max 2 lines, weight, rating, price and struck regular price when relevant, add button. Sold out disabled. |
| CategoryTile | Circular or rounded image on mint, label below; entire tile links to filtered catalog. |
| QuantityStepper | Minus/value/plus, 44px targets, disabled boundaries, accessible name. |
| SearchInput | Leading search icon, clear control, visible label or accessible name. |
| FilterPanel | Desktop sidebar 240px, mobile modal drawer with apply/reset and focus trap. |
| Carousel | Prev/next, dots, swipe, keyboard, pause control if autoplay; no autoplay reduced motion. |
| PriceSummary | Subtotal, voucher, shipping, total, aligned numbers; discount text and minus sign. |
| PaymentOption | Radio card with icon, method, demo label, selected outline. |
| Timeline | Vertical steps, status text and timestamp, completed check/current marker. |
| FormField | Label, helper/error text, required indicator, autocomplete where appropriate; no placeholder-only labels. |
| Toast/Dialog | Success/error announcements; destructive confirmation; Escape close, restore focus. |
| Empty/Error | Relevant icon or illustration, helpful text, recovery CTA. |
| SafeImage | Fixed aspect ratio, object-fit cover, meaningful alt, local fallback; lazy nonhero. |

## 5. Page-by-page art direction
### Home (/)
Slim promo strip, header, split hero with cream text panel and abundant food photography. Headline “Stok lezat, kapan saja.” CTA “Belanja sekarang” and secondary “Lihat promo”. Three slides (everyday meals, dimsum, BBQ). Trust strip: pilihan praktis, pengemasan dingin (demo concept), belanja mudah. Category tiles, flash sale with countdown on forest green panel, bestseller grid, wide bundle banner, bundle cards, footer. Mobile stacks hero image and text; maintain visible CTA.
### Catalog (/products)
Breadcrumb, editorial heading, search results count, filter sidebar, sort dropdown and active chips. Grid and pagination; mobile filter drawer. No results illustration with reset button. Preserve query when returning from detail.
### Product detail (/products/:slug)
Desktop 55/45 split: gallery with thumbnails, detail and purchase panel. Show weight, rating, price, stock, quantity, wishlist and add to cart. Tabs or accordion for ingredients, allergens, storage, cooking; review section and related products. Mobile sticky add CTA with price; no overlap with nav.
### Flash sale (/flash-sale)
Forest hero, orange countdown accents, promo grid and original prices. Expired state clearly labeled, CTA to regular catalog; no fake urgency.
### Bundles (/bundles, /bundles/:slug)
Editorial bundle photography, savings and included products. Detail includes component quantities, stock and price. Use same cart controls and related bundle suggestions.
### Cart (/cart)
Desktop item list + sticky summary; thumbnail, name, price, quantity, remove, stock warning. Voucher field, subtotal and total. Mobile stacked cards, sticky checkout CTA. Empty state links catalog.
### Checkout (/checkout)
Step indicator Alamat → Pembayaran → Konfirmasi; two-column form and summary, mobile single column. Address, delivery note, radio methods. QRIS illustration non-scannable; bank transfer fictitious; COD explanation. Simulate success/failure with explicit controls. Show updated quote confirmation if price changes. Disable submit during action.
### Success (/checkout/success/:orderId)
Centered success illustration, order ID, total, payment state, CTA Lihat pesanan and Belanja lagi. COD copy distinguishes order received from payment received.
### Wishlist (/wishlist)
Product grid with remove toggle and add to cart; empty heart illustration and browse CTA.
### Orders (/orders, /orders/:orderId)
Filter status tabs, order cards with date, ID, status, item thumbnails, total and detail/tracking links. Detail uses receipt-style summary and delivery snapshot. Review CTA only when eligible.
### Tracking (/orders/:orderId/tracking)
Vertical timeline with confirmed, packing, shipped, delivered; current step highlighted, timestamps, order summary. Clearly labeled demo advance button; no fake map/live courier.
### Login/Register (/login, /register)
Split layout with food image and form on desktop; compact centered form mobile. Demo account hint, show/hide password, inline validation, switch auth links. Explicit dummy data notice.
### Profile (/profile)
Avatar initials, name/email, editable phone/address, save and logout. No payment card settings. Mobile stacked.
### Not found and errors
Friendly illustration, concise explanation, home/catalog CTA; no dead ends.

## 6. Image asset production brief
Use realistic, appetizing photos with natural side lighting, clean cream or mint backgrounds, visible food texture, no watermarks or unrelated branding. Food images can show serving suggestions; label them accordingly. Do not represent photos as verified actual inventory. Prefer local assets; optional external HTTPS links must be verified and licensed. Suggested filenames below are planned paths, not existing files.

| Asset | Target path | Size / composition |
|---|---|---|
| Main hero | banners/hero-everyday.webp | 1600×900, assorted nuggets, fries, dimsum, negative space |
| Dimsum hero | banners/hero-dimsum.webp | 1600×900, bamboo steamer, warm lighting |
| BBQ hero | banners/hero-bbq.webp | 1600×900, sausages, beef slices, vegetables |
| Promo | promotions/flash-sale.webp | 1200×600, frozen snack assortment |
| Bundle | promotions/bundle-family.webp | 1200×600, assorted family meal |
| Auth | banners/auth-food.webp | 900×1200, premium food flat lay |
| Categories | categories/{category-slug}.webp | 400×400, nine distinct representative foods |
| Products | products/{product-slug}-01.webp | 800×600, one matching photo for each of 36 products |
| Detail | products/{product-slug}-02.webp | 800×600, second view/serving where available |
| Bundles | products/{bundle-slug}-01.webp | 800×600, all included items visible |
| Fallback | fallback.webp | 800×600, neutral branded illustration |
| Logo | branding/logo.svg | snowflake + FrostBites wordmark |

Image source workflow: search permitted stock libraries or use original/generated imagery; verify license and URL; download and optimize to WebP; record source/credit in manifest; map JSON images to `/images/...` or verified HTTPS URLs; test all images. Target hero under 350KB and product under 150KB where quality permits. Do not ship unverified links. Documentation does not contain actual image binaries or licensed URL selections; implementation must supply them.

## 7. Motion and accessibility
Hover lift max 3px, transitions 150–250ms, drawer 250ms; avoid layout shifts. Respect prefers-reduced-motion. Keyboard operable carousel, dialog and filters. Semantic landmarks, skip link, focus visible, aria-live for cart/checkout updates, minimum 44px targets. Test contrast, zoom 200%, screen reader labels and mobile overflow.

## 8. Implementation acceptance
Match palette and typography; all pages have consistent navigation, meaningful imagery, responsive layout and complete empty/error/success states. No placeholder images in normal catalog, no broken assets, no nonfunctional buttons. Use real data-driven UI, not static mockups. Verify 360/768/1024/1440 widths, keyboard and production build. This is a design specification, not a rendered or tested application.
