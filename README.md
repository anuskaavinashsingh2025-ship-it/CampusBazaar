# CampusBazaar

**A marketplace for VIT students to buy, sell and rent things on campus: second-hand products, rentals, study notes and food.**

[![Live site](https://img.shields.io/badge/Live_site-f07a22?style=for-the-badge)](https://campusbaazaaar.netlify.app/)
![React 19](https://img.shields.io/badge/React_19-20232a?style=for-the-badge&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?style=for-the-badge&logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-1c1c1c?style=for-the-badge&logo=supabase)

Sign-up is limited to `@vitstudent.ac.in` email addresses, so buyers and sellers are fellow students.

## Features

- **Marketplace**: list products with multiple photos, browse by category, see similar listings and recently viewed items
- **Rentals**: rent items out for a set period, with request, approval and return tracking
- **Notes**: sell or rent study notes
- **Food**: post food listings and food requests within hostels
- **Requests**: ask for something that isn't listed yet
- **Chat**: message sellers directly from a listing; inactive chats are archived automatically
- **Seller profiles**: ratings and completed-deal stats for each seller
- **Wishlist and notifications**: save listings and get realtime updates on requests and transactions
- **Moderation**: report listings or users with evidence; an admin panel handles reports, feedback and bans

## Tech stack

- [TanStack Start](https://tanstack.com/start) (React 19, file-based routing, server functions)
- TypeScript, Vite
- Tailwind CSS v4 and Radix UI components
- [Supabase](https://supabase.com) for auth, Postgres (with row-level security), storage and realtime
- Cloudinary for image uploads
- Deployed on Netlify

## How it works

- **Access rules live in the database.** Postgres row-level security decides who can read or change each row, so the rules don't depend on the browser.
- **Sign-up is checked twice.** The app checks the email domain, and a database trigger rejects other domains.
- **Bans apply to writes.** Database policies stop banned users from creating or editing listings.
- **Chat and notifications are live**, using Supabase Realtime.

## Getting started

You need Node.js 22, a [Supabase](https://supabase.com) project and a [Cloudinary](https://cloudinary.com) account.

1. Clone the repo and install the packages:

   ```bash
   git clone https://github.com/anuskaavinashsingh2025-ship-it/CampusBazaar.git
   cd CampusBazaar
   npm install
   ```

2. Copy the example settings, then fill in your Supabase values:

   ```bash
   cp .env.example .env
   ```

3. Run the SQL files in `supabase/migrations` against your Supabase project, in filename order.

4. In `src/lib/cloudinary-upload.ts`, set `CLOUD_NAME` and `UPLOAD_PRESET` to your own Cloudinary cloud and unsigned upload preset.

5. Start the app:

   ```bash
   npm run dev
   ```

## Scripts

| Command           | Description                       |
| ----------------- | --------------------------------- |
| `npm run dev`     | Start the development server      |
| `npm run build`   | Build for production              |
| `npm run preview` | Serve the production build on :8080 |

## Project structure

```
src/
  routes/          Pages (file-based routing)
  components/      UI and feature components
  lib/             Data access and business logic
  integrations/    Supabase clients and auth middleware
supabase/
  migrations/      Database schema, RLS policies and triggers
```

## Authors

- [Anuska Singh](https://github.com/anuskaavinashsingh2025-ship-it)
- Alok
