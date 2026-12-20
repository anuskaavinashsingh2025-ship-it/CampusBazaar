# CampusBazaar

A marketplace for VIT students to buy, sell and rent things within campus: second-hand products, rentals, study notes and food. Sign-up is limited to `@vitstudent.ac.in` and `@vit.ac.in` email addresses, so everyone you deal with is a verified student.

Live demo: https://campusbaazaaar.netlify.app/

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

## Getting started

Requirements: Node.js 22 and a Supabase project.

```bash
git clone https://github.com/anuskaavinashsingh2025-ship-it/CampusBazaar.git
cd CampusBazaar
npm install
```

Create a `.env` file in the project root:

```env
VITE_SUPABASE_URL=
VITE_SUPABASE_PUBLISHABLE_KEY=
VITE_SUPABASE_PROJECT_ID=
SUPABASE_URL=
SUPABASE_PUBLISHABLE_KEY=
SUPABASE_SERVICE_ROLE_KEY=
```

Apply the database migrations in `supabase/migrations` to your project (for example with `supabase db push`), then start the dev server:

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

- Anuska Singh
- Alok
