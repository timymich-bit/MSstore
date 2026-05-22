# MyStore Zimbabwe — Premium E-Commerce Marketplace

A world-class, production-ready e-commerce platform built for Zimbabwe that rivals SHEIN, Amazon, AliExpress, Temu, and TikTok in design quality and user experience.

## Tech Stack

- **Next.js 15** — App Router, React Server Components, Static Export
- **React 19** — Latest React with concurrent features
- **TypeScript** — Full type safety across the codebase
- **Tailwind CSS** — Utility-first styling with custom design system
- **Framer Motion** — Advanced animations and transitions
- **Supabase** — Backend, auth, database, real-time subscriptions
- **Zustand** — Lightweight state management
- **Recharts** — Data visualization for seller analytics
- **Lucide React** — Beautiful icon system
- **next-pwa** — Progressive Web App support

## Project Structure

```
mystore/
├── app/
│   ├── (auth)/           # Auth pages (login, register, forgot-password)
│   ├── (buyer)/           # Buyer-facing pages
│   │   ├── home/          # Homepage with hero, flash sales, products
│   │   ├── categories/    # Category browsing with filters
│   │   ├── product/[id]/  # Product detail with zoom, reviews
│   │   ├── cart/          # Shopping cart with coupons
│   │   ├── checkout/      # Multi-step checkout (shipping, payment, review)
│   │   ├── orders/        # Order history and tracking
│   │   ├── wishlist/      # Saved items
│   │   ├── profile/       # User profile, loyalty, stats
│   │   ├── notifications/ # Notification center
│   │   ├── messages/      # Chat with sellers
│   │   ├── settings/      # Account settings
│   │   └── search/        # Search results
│   ├── (seller)/          # Seller dashboard pages
│   │   ├── dashboard/     # Analytics overview with charts
│   │   ├── products/      # Product management
│   │   ├── analytics/     # Detailed analytics
│   │   ├── wallet/        # Seller wallet
│   │   ├── orders/        # Order management
│   │   ├── marketing/     # Marketing tools
│   │   └── store/         # Store customization
│   ├── (admin)/           # Admin panel pages
│   │   ├── panel/         # Admin dashboard
│   │   ├── users/         # User management
│   │   ├── sellers/       # Seller moderation
│   │   ├── revenue/       # Revenue reports
│   │   └── moderation/    # Content moderation
│   ├── (public)/          # Public pages
│   │   ├── about/         # About us
│   │   ├── contact/       # Contact form
│   │   ├── help/          # Help center with FAQs
│   │   ├── terms/         # Terms of service
│   │   └── privacy/       # Privacy policy
│   ├── layout.tsx         # Root layout with fonts, providers
│   ├── globals.css        # Global styles, animations
│   └── page.tsx           # Landing redirect
├── components/
│   ├── ui/                # Reusable UI components
│   │   ├── Button.tsx     # Animated button with variants
│   │   ├── Input.tsx      # Form input with icons
│   │   ├── Card.tsx       # Card with hover effects
│   │   ├── Badge.tsx      # Status badges
│   │   ├── Skeleton.tsx   # Loading skeletons
│   │   └── Modal.tsx      # Animated modal
│   ├── layout/            # Layout components
│   │   ├── Navbar.tsx     # Sticky nav with search, cart
│   │   ├── Footer.tsx     # Modern footer with newsletter
│   │   └── BottomNav.tsx  # Mobile bottom navigation
│   ├── product/           # Product components
│   │   ├── ProductCard.tsx    # Interactive product card
│   │   ├── ProductGrid.tsx    # Responsive product grid
│   │   ├── FlashSaleCard.tsx  # Flash sale with countdown
│   │   └── CategoryCard.tsx   # Category card
│   ├── seller/            # Seller components
│   └── admin/             # Admin components
├── contexts/
│   ├── AuthContext.tsx    # Authentication state
│   ├── CartContext.tsx    # Shopping cart state
│   └── ThemeContext.tsx   # Dark/light mode
├── hooks/
│   ├── useScrollAnimation.ts  # Intersection observer hook
│   ├── useLocalStorage.ts     # Local storage hook
│   ├── useDebounce.ts         # Debounce hook
│   └── useWishlist.ts         # Wishlist hook
├── lib/
│   ├── utils.ts           # Utility functions
│   └── supabase.ts        # Supabase client
├── types/
│   └── index.ts           # TypeScript types
├── public/
│   ├── manifest.json      # PWA manifest
│   ├── robots.txt         # SEO robots
│   └── images/            # Static images
└── package.json
```

## Features

### Buyer Features
- Multi-method auth (Email, Google, Apple, Phone OTP)
- Personalized homepage with AI recommendations
- Flash sales with countdown timers
- Advanced search with voice search
- Product zoom, video previews, image gallery
- Wishlist with quick add
- Shopping cart with coupon system
- Multi-step checkout (EcoCash, OneMoney, Visa, Mastercard, COD)
- Order tracking and history
- Push notifications
- Reviews and ratings with photos
- Follow sellers
- Share to WhatsApp/TikTok
- Loyalty rewards and coins
- Dark/light mode

### Seller Features
- Comprehensive dashboard with analytics charts
- Product management with bulk upload
- Inventory tracking with low stock alerts
- Order management system
- Revenue analytics with Recharts
- Wallet system with withdrawal
- Marketing tools and coupon creator
- Store customization
- Subscription plans

### Admin Features
- User and seller management
- Content moderation
- Revenue tracking
- Commission settings
- Platform analytics

## Design System

### Colors
- Primary: Deep Blue (#1a56db)
- Electric Blue (#3b82f6)
- Success: Emerald (#10b981)
- Warning: Amber (#f59e0b)
- Danger: Red (#ef4444)
- Surface: Light (#f8fafc) / Dark (#0f172a)

### Typography
- Display: Poppins (headings)
- Body: Inter (UI text)
- Scale: 10px to 6xl with consistent hierarchy

### Animations
- Fade-in on scroll
- Slide-up transitions
- Scale on hover
- Floating elements
- Shimmer loading
- Pulse glow effects
- Smooth page transitions

## Getting Started

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Start production server
npm start
```

## Environment Variables

Create `.env.local`:

```
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

## Supabase Setup

1. Create a new Supabase project
2. Enable Email, Google, Apple, and Phone auth providers
3. Create tables: users, sellers, products, categories, orders, reviews, etc.
4. Set up Row Level Security (RLS) policies
5. Configure storage buckets for images

## Deployment

The project is configured for static export with `output: "export"`. Deploy to:
- Vercel
- Netlify
- GitHub Pages
- Any static hosting

## License

Private — MyStore Zimbabwe
