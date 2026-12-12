# FrostBites — Architecture & Technology
Version 1.0 | Client-side SPA

## 1. Stack
React + Vite + TypeScript strict; Tailwind CSS v4 via @tailwindcss/vite; React Router; Zustand tanpa persist; React Hook Form + Zod; Lucide React; Embla Carousel; Motion (optional, reduced-motion aware); Sonner; Vitest + React Testing Library + jsdom; ESLint. Gunakan versi stabil yang kompatibel, lockfile npm, Node LTS yang memenuhi requirement Vite. Tidak ada server/API/database.

## 2. Setup
```bash
npm create vite@latest frostbites -- --template react-ts
cd frostbites
npm install
npm install tailwindcss @tailwindcss/vite react-router-dom zustand react-hook-form zod @hookform/resolvers lucide-react embla-carousel-react motion sonner
npm install -D vitest @testing-library/react @testing-library/user-event @testing-library/jest-dom jsdom
```
Tambahkan plugin Tailwind ke vite.config.ts dan `@import "tailwindcss";` ke CSS utama. Atur alias @/ pada Vite dan tsconfig app secara konsisten (opsional). Tambahkan scripts test (`vitest run`), lint, build dan dev. Jangan menonaktifkan strict type checks.

## 3. Folder structure
```text
frostbites/
├── public/images/
│   ├── branding/
│   ├── banners/
│   ├── products/
│   ├── categories/
│   ├── promotions/
│   └── fallback.webp
├── src/
│   ├── app/                 # App, providers, initialization
│   ├── assets/              # Imported SVG/fonts
│   ├── components/
│   │   ├── ui/              # Button, Input, Dialog, Badge, Select
│   │   └── shared/          # ProductCard, Price, EmptyState, SafeImage
│   ├── layouts/             # StoreLayout, AuthLayout
│   ├── features/
│   │   ├── home/
│   │   ├── catalog/
│   │   ├── product/
│   │   ├── cart/
│   │   ├── checkout/
│   │   ├── wishlist/
│   │   ├── orders/
│   │   ├── promotions/
│   │   ├── reviews/
│   │   ├── auth/
│   │   └── profile/
│   ├── data/                # products, categories, bundles, users, reviews, orders, vouchers, banners JSON
│   ├── stores/              # useShopStore, selectors, slice factories
│   ├── domain/              # pricing, inventory, checkout, tracking, review rules
│   ├── hooks/               # useDebounce, useCountdown
│   ├── routes/              # Router, RequireAuth, NotFound
│   ├── types/               # Domain interfaces
│   ├── lib/                 # Shared configuration
│   ├── utils/               # formatCurrency, normalizeSearch
│   ├── styles/              # globals.css, tokens
│   ├── test/                # setup, fixtures, integration tests
│   └── main.tsx
├── PRD.md
├── ARCHITECTURE.md
├── DESIGN-SYSTEM.md
├── README.md
├── package.json
└── vite.config.ts
```
Setiap feature memiliki pages/, components/, hooks/ atau schemas/ hanya bila diperlukan. UI reusable tidak mengimpor feature. Domain pure functions tidak mengimpor React/store. Feature mengakses store melalui selector dan actions, bukan mutasi langsung. Hindari duplikasi state dan barrel circular imports.

## 4. Routing
| Route | Page | Access |
|---|---|---|
| / | Home | Public |
| /products | Catalog (q, category, min, max, sort, rating, inStock, promo, page) | Public |
| /products/:slug | Product detail | Public |
| /flash-sale | Active/ended sale | Public |
| /bundles | Bundle catalog | Public |
| /bundles/:slug | Bundle detail | Public |
| /cart | Cart | Public |
| /wishlist | Wishlist | Public |
| /login, /register | Auth | Public |
| /checkout | Checkout | Customer |
| /checkout/success/:orderId | Confirmation | Owner |
| /orders | Order history | Customer |
| /orders/:orderId | Order detail | Owner |
| /orders/:orderId/tracking | Tracking | Owner |
| /profile | Profile | Customer |
| * | Not found | Public |
RequireAuth menyimpan internal return path, bukan external URL. Owner guard wajib pada detail/success/tracking. Invalid slug/ID tampilkan not found. Scroll restoration dan route title.

## 5. Domain types (illustrative contract)
```ts
export type PaymentMethod = 'qris' | 'bank_transfer' | 'cod';
export type OrderStatus = 'confirmed' | 'packing' | 'shipped' | 'delivered';
export type PaymentStatus = 'paid' | 'unpaid';
export interface Product {
  id: string; slug: string; name: string; categoryId: string;
  price: number; salePrice?: number; stock: number; weightGrams: number;
  description: string; ingredients: string[]; allergens: string[];
  storage: string; cooking: string; images: string[];
}
export interface Bundle {
  id: string; slug: string; name: string; price: number;
  items: { productId: string; quantity: number }[];
  description: string; images: string[];
}
export interface CartLine { kind: 'product' | 'bundle'; itemId: string; quantity: number }
export interface User { id: string; name: string; email: string; phone: string; address: string }
export interface Voucher { code: string; kind: 'percent' | 'fixed'; value: number; minSubtotal: number; maxDiscount?: number }
export interface OrderLine extends CartLine { name: string; unitPrice: number; image: string; components: {productId: string; quantity: number}[] }
export interface Order {
  id: string; userId: string; lines: OrderLine[]; subtotal: number;
  discount: number; shipping: number; total: number; voucherCode?: string;
  recipient: {name: string; phone: string; address: string; note: string};
  method: PaymentMethod; paymentStatus: PaymentStatus; status: OrderStatus;
  createdAt: string; events: {status: OrderStatus; at: string}[];
}
export interface Review { id: string; productId: string; userId: string; orderId: string; rating: number; comment: string; createdAt: string }
```
Category: id, name, slug, image. Banner: id, title, subtitle, image, href. Demo credentials stored separately from public User; never use real credentials. IDs unique; use crypto.randomUUID for new entities. Dates ISO strings; currency integer.

## 6. State and data flow
JSON imports → validate seeds (Zod or typed parser) → structuredClone once at module initialization → Zustand store → selectors → UI. One root store with logical slices for catalog/inventory, auth, account/cart/wishlist, orders/reviews and promotions. Atomic checkout action across slices. Seed sale deadline = Date.now()+7200000 once per session. Keep interval in countdown hook with cleanup; compute deadline from clock rather than decrement counter. No storage middleware, cookies, service-worker data persistence or external API. URL query is navigation state only. Local component state for modal, form, carousel. Account maps keyed by user ID; guest key separate. On reload seeds restored.

Actions: login, register, logout, updateProfile, addLine, setQuantity, removeLine, toggleWishlist, applyVoucher, removeVoucher, placeOrder, advanceOrder, submitReview. Return typed success/error result. Derived selectors calculate effective prices, ratings, totals and availability; do not store duplicate totals except immutable order snapshots. Use one synchronous set transaction for successful checkout, revalidate quote and inventory inside action. Aggregate inventory by productId across all lines; bundle demand = quantity × component quantity. On failed validation return error without mutation. Order snapshot includes component list and delivery address. Track reviews against delivered order components. Use submitted request ID or UI lock plus idempotency check to prevent duplicates.

## 7. Asset strategy
Prefer locally stored optimized WebP/JPEG images in public/images; optional verified HTTPS URLs for secondary images. No image API keys. SafeImage uses local fallback on error once; preserve aspect ratio and alt. Maintain asset manifest (path, source URL, license/permission, attribution). Download only permitted images, verify HTTP success and image MIME; do not invent URLs or use random unrelated images. All 36 products and bundles require matching photos before release. See DESIGN-SYSTEM.md for shot list. No actual image files are included in this documentation package.

## 8. Testing
Unit: pricing and rounding, voucher boundaries, expiry, combined bundle inventory, auth validation, tracking transition, review eligibility. Integration: guest cart merge, filter+pagination, login redirect, checkout success/failure/COD, double submit, owner guards, logout/login, image fallback. Use fake timers for flash sale; reset store between tests. Manual: keyboard, responsive widths, no overflow, all links, refresh resets state. Run npm run lint && npm run test && npm run build.

## 9. Deployment
Static build dist/ on Vercel or Netlify. For BrowserRouter configure SPA fallback to index.html (Vercel rewrite `{"rewrites":[{"source":"/(.*)","destination":"/index.html"}]}`); verify direct route refresh and asset delivery. No env secrets. README documents demo account, reset behavior, commands and limitations. Production commerce/security is explicitly out of scope.
