# La Grange Café — Setup Guide

## Quick Start

### 1. Install Dependencies

```bash
# Install main project dependencies
cd la-grange-cafe
npm install
# or: bun install
```

### 2. Install Chat Service Dependencies

```bash
cd mini-services/chat-service
npm install
# or: bun install
cd ../..
```

### 3. Setup Database

```bash
# Push Prisma schema to create SQLite database
npx prisma db push

# (Optional) Seed the database with sample data
npx prisma db seed
```

### 4. Start Development Server

```bash
# Start the Next.js dev server (port 3000)
npm run dev
# or: bun run dev

# In a new terminal, start the chat service (port 3003)
cd mini-services/chat-service
bun run dev
```

### 5. Open in Browser

Navigate to `http://localhost:3000`

---

## Project Structure

```
la-grange-cafe/
├── src/
│   ├── app/                    # Next.js App Router pages & API routes
│   │   ├── page.tsx            # Main page (all sections)
│   │   ├── layout.tsx          # Root layout
│   │   ├── globals.css         # Global styles & theme
│   │   └── api/                # Backend API endpoints
│   │       ├── auth/           # Authentication (register/login)
│   │       ├── blog/           # Blog posts CRUD
│   │       ├── contact/        # Contact form submissions
│   │       ├── events/         # Events CRUD
│   │       ├── menu/           # Menu items CRUD
│   │       ├── orders/         # Orders CRUD
│   │       └── reservations/   # Reservations CRUD
│   ├── components/
│   │   ├── cafe/               # Café-specific components
│   │   │   ├── AdminDashboard.tsx
│   │   │   ├── HeroSection.tsx
│   │   │   ├── MenuSection.tsx
│   │   │   ├── FeaturedSection.tsx
│   │   │   ├── AboutSection.tsx
│   │   │   ├── GallerySection.tsx
│   │   │   ├── TestimonialsSection.tsx
│   │   │   ├── ReservationSection.tsx
│   │   │   ├── ContactSection.tsx
│   │   │   ├── NewsletterSection.tsx
│   │   │   ├── HoursSection.tsx
│   │   │   ├── BlogSection.tsx
│   │   │   ├── EventsSection.tsx
│   │   │   ├── CartSection.tsx
│   │   │   ├── CheckoutSection.tsx
│   │   │   ├── ProfileSection.tsx
│   │   │   ├── AuthDialog.tsx
│   │   │   ├── ChatBot.tsx
│   │   │   ├── Navigation.tsx
│   │   │   ├── Footer.tsx
│   │   │   ├── LoadingScreen.tsx
│   │   │   └── FloatingReservationButton.tsx
│   │   └── ui/                 # shadcn/ui components
│   ├── hooks/                  # Custom React hooks
│   ├── lib/                    # Utility functions & DB client
│   └── stores/                 # Zustand state stores
│       ├── auth-store.ts       # Authentication state
│       ├── cart-store.ts       # Shopping cart state
│       └── cafe-store.ts       # App navigation/UI state
├── prisma/
│   ├── schema.prisma           # Database schema
│   └── seed.ts                 # Seed data
├── public/
│   ├── logo.svg                # Café logo
│   └── images/cafe/            # Café images
├── mini-services/
│   └── chat-service/           # AI Chatbot WebSocket service
├── package.json
├── tailwind.config.ts
├── next.config.ts
└── tsconfig.json
```

---

## Features

- **Homepage**: Hero, featured items, about, testimonials, gallery, newsletter
- **Menu**: 7 categories, search, filters, dynamic pricing
- **Reservations**: Date/time/guest selection, special requests
- **Online Ordering**: Cart, checkout, order history, status tracking
- **About**: Story, baristas, philosophy, gallery, timeline
- **Contact**: Form, hours, FAQ, social links
- **Blog**: Posts with categories
- **Events**: Event booking system
- **Admin Dashboard**: Full CRUD for menu, reservations, orders, users, blog, events
- **AI Chatbot**: Real-time AI assistant (WebSocket)
- **Authentication**: Register/Login with profile management
- **Dark Mode**: Toggle between light and dark themes
- **Responsive**: Fully mobile-friendly design
- **Animations**: Framer Motion transitions and micro-interactions

---

## Tech Stack

- **Framework**: Next.js 16 (App Router)
- **Language**: TypeScript 5
- **Styling**: Tailwind CSS 4 + shadcn/ui
- **Database**: SQLite via Prisma ORM
- **State**: Zustand
- **Animations**: Framer Motion
- **Icons**: Lucide React
- **Real-time**: Socket.IO (chat service)

---

## Admin Access

Register a new account and log in. The first registered user is automatically set as admin.

---

## Notes

- The Caddyfile is for the cloud sandbox gateway and is not needed for local development.
- Images are included as placeholder PNGs — replace with your own high-quality photos.
- Payment integration (Stripe/Razorpay) is set up as a placeholder — integrate your own keys for production.
