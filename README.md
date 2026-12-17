# Elahi Watch House — Full-Stack Boutique & Booking Platform

A luxury dark-themed Next.js + Supabase web application for **Elahi Watch House** (Valmiki Circle, Beside Challakere Taluk, Nayakanahatty, Chitradurga District, Karnataka 577536).

## Tech Stack
- **Frontend**: Next.js (App Router, TypeScript), React, Tailwind CSS, Framer Motion
- **Backend**: Next.js Route Handlers with Zod validation, IP rate-limiting, honeypot & optional Cloudflare Turnstile
- **Database, Auth & Storage**: Supabase (PostgreSQL + Row Level Security + Storage bucket `product-images`)
- **Hosting**: Vercel

---

## 1. Local Setup

1. Copy `.env.example` to `.env.local` and fill in your Supabase keys:
   ```bash
   cp .env.example .env.local
   ```
2. Install dependencies and start the dev server:
   ```bash
   npm install
   npm run dev
   ```
3. Run database migrations & seed in Supabase SQL Editor (or via Supabase CLI/MCP):
   - `supabase/migrations/202612170001_initial_schema.sql`
   - `supabase/seed.sql`

---

## 2. Replacing Placeholder Photos & Videos

1. Manually download your real shop photos and Instagram reels (`https://www.instagram.com/elahi_watch_house`).
2. Drop photos into `/public/assets/images/` and videos into `/public/assets/videos/`.
   - Any file not prefixed with `placeholder-` automatically overrides the placeholder assets in the Hero Montage and Gallery.
3. Optimize all media automatically (converts photos to WebP, compresses videos to 720p H.264 `.mp4` + `.webm` under 8 MB, and generates `.webp` poster images in `/public/assets/posters/`):
   ```bash
   npm run media:optimize
   ```
4. Remove old `placeholder-*` files once your real media is in place.

---

## 3. Managing Products, Bookings & Reviews (`/admin`)

1. Sign in at `/admin` using an owner account created in **Supabase Auth -> Users**.
2. Authorize that email by either:
   - Adding it to `ADMIN_EMAILS` in `.env.local` / Vercel Environment Variables, **and**
   - Inserting the email into `public.admin_users`:
     ```sql
     insert into public.admin_users (email) values ('owner@elahiwatchhouse.com');
     ```
3. From `/admin` (designed for mobile phones):
   - **Bookings**: Filter by status/type/date, tap **Confirm / Complete / Cancel**, tap **Reply on WhatsApp** for a pre-filled customer chat, or **Export CSV**.
   - **Products**: Add/edit/delete items, upload photos directly to Supabase Storage, toggle **In Stock / Out of Stock**, and toggle **Featured**.
   - **Reviews**: Approve or hide customer reviews.
   - **Settings**: Update WhatsApp number, phone, address, holiday dates, and daily opening hours (including Friday half-day hours).

---

## 4. Enabling WhatsApp Phase 2 (Automated Cloud API)

Phase 1 (`wa.me` click-to-chat) is active by default. To enable automated Meta WhatsApp Business Cloud API messages to both owner and customer on new bookings:

1. Create a Meta WhatsApp Business Cloud API app and permanent access token.
2. Set these environment variables in `.env.local` and Vercel:
   ```env
   ENABLE_WHATSAPP_CLOUD_API=true
   WHATSAPP_CLOUD_ACCESS_TOKEN=your_meta_token
   WHATSAPP_CLOUD_PHONE_NUMBER_ID=your_phone_number_id
   WHATSAPP_OWNER_NOTIFY_NUMBER=+919483378123
   ```
3. Redeploy on Vercel. Logic lives in `src/lib/whatsapp.ts`.

---

## 5. Backing Up the Database

- **Supabase Dashboard**: Go to **Database -> Backups** (enable Point-in-Time Recovery on paid plans, or download scheduled logical backups).
- **Manual SQL / CLI backup**:
  ```bash
  supabase db dump -f backup-$(date +%Y%m%d).sql
  ```
- **Quick Booking Export**: Tap **Export CSV** in `/admin -> Bookings` at any time.
