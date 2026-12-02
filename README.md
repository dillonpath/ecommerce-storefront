# E-Commerce Storefront

The customer-facing online shop for my full-stack e-commerce platform, built with **Next.js 15 (App Router)**, **React 19**, **TypeScript**, and **Tailwind CSS**. Shoppers can browse categories, filter products by size and color, preview items in a modal, build a cart that survives page reloads, and pay through **Stripe Checkout**.

The storefront has no database of its own. All of its data comes from the REST API exposed by the companion admin dashboard: **[ecommerce (Admin Dashboard & API)](https://github.com/dillonpath/ecommerce)**.

<!-- Add a live demo link and screenshots here, e.g.:
**Live demo:** https://your-store.vercel.app
![Home page](./docs/home.png)
-->

---

## Highlights

- **Decoupled, headless frontend.** The storefront talks to the admin API only through `NEXT_PUBLIC_API_URL`, so you can point it at any store just by changing that one variable. Products, categories, and billboards edited in the admin appear here immediately.
- **Server-rendered pages.** Home, category, and product pages are async React Server Components that fetch data on the server (`revalidate = 0`), so content is always current and arrives already rendered.
- **URL-driven filtering.** Size and color filters live in the query string (`?sizeId=…&colorId=…`). That makes filtered views shareable and bookmarkable, and the filtering itself happens on the server. Clicking an active filter turns it off. On mobile the filters open in a slide-in dialog.
- **Persistent cart.** The cart is a Zustand store with `persist` middleware backed by `localStorage`. It blocks duplicate items and shows toast feedback, and a mount guard keeps the cart badge from causing hydration mismatches.
- **Stripe checkout.** Checkout sends the cart's product IDs to the admin's `/checkout` endpoint and redirects to the Stripe-hosted payment page. When Stripe returns the shopper with `?success=1`, the cart is cleared; with `?canceled=1`, an error toast appears.
- **Product browsing UX.** Hover actions on product cards (quick-view and add to cart), a quick-view modal, an image gallery built with Headless UI tabs, a "Related Items" list from the same category, and a responsive layout.

---

## Tech Stack

| Layer | Tools |
|---|---|
| Framework | Next.js 15 (App Router, Server Components), React 19, TypeScript |
| Styling | Tailwind CSS v4, Urbanist font via `next/font` |
| UI | Headless UI (dialogs, tabs), lucide-react icons, react-hot-toast |
| State | Zustand (cart with localStorage persistence, preview modal) |
| Data | Native `fetch` in Server Components, axios for checkout, `query-string` for URL building |
| Images | `next/image` with Cloudinary-hosted assets |

---

## How It Fits Together

```mermaid
flowchart LR
    Shopper(["Shopper"]) --> Store["Storefront<br/>(this repo)"]
    Store -->|"GET billboards, categories,<br/>products, sizes, colors"| API["Admin API<br/>/api/{storeId}"]
    Store -->|"POST /checkout { productIds }"| API
    API -->|session URL| Store
    Store -->|redirect| Stripe[[Stripe Checkout]]
    Stripe -->|"/cart?success=1"| Store
    Stripe -.->|webhook| API
```

---

## Pages

| Route | What it does |
|---|---|
| `/` | Hero billboard and a grid of featured products |
| `/category/[categoryId]` | The category's billboard, size and color filters (sidebar on desktop, dialog on mobile), and the filtered product grid with an empty state |
| `/product/[productId]` | Image gallery, price, size, color swatch, and related items from the same category |
| `/cart` | Cart items with remove buttons, order total, and checkout; handles the Stripe success and cancel redirects |

---

## Project Structure

```
├── actions/            # Data fetchers for the admin API (products, categories, billboards, sizes, colors)
├── app/
│   ├── (routes)/
│   │   ├── page.tsx                  # Home
│   │   ├── category/[categoryId]/    # Category page with filter components
│   │   ├── product/[productId]/      # Product detail page
│   │   └── cart/                     # Cart page, cart items, order summary and checkout
│   └── layout.tsx      # Navbar, footer, modal and toast providers
├── components/
│   ├── ui/             # Product card, billboard, currency, modal, button, container, no-results
│   ├── gallery/        # Tabbed image gallery
│   └── navbar, main-nav (categories), navbar-actions (cart badge), preview-modal, product-list, info
├── hooks/              # Zustand stores: use-cart (persisted), use-preview-modal
├── providers/          # Modal and toast providers
└── types.ts            # Shared types: Product, Category, Billboard, Size, Color, Image
```

---

## Running Locally

The storefront needs the [admin dashboard](https://github.com/dillonpath/ecommerce) running, with at least one store, billboard, category, and product created.

```bash
git clone https://github.com/dillonpath/ecommerce-storefront.git
cd ecommerce-storefront
npm install
```

Create a `.env` file:

```env
# Copy this from the admin's Settings page for your store
NEXT_PUBLIC_API_URL=http://localhost:3000/api/<your-store-id>
```

The home page loads a specific billboard by ID. In `app/(routes)/page.tsx`, replace the ID passed to `getBillboard(...)` with one of your own billboard IDs from the admin.

Start the dev server on a different port from the admin:

```bash
npm run dev -- -p 3001   # http://localhost:3001
```

Set `FRONTEND_STORE_URL=http://localhost:3001` in the admin's `.env` so Stripe sends shoppers back here after checkout.

---

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |

---

## Possible Next Steps

- Item quantities in the cart
- Search and sorting (by price, newest)
- Choosing the home-page billboard from the admin instead of hardcoding its ID
- Loading skeletons and error boundaries for API failures
