# Property Listings

A property site where people can search homes for sale or rent on a map and post their own listings.

## Features

- Listings beside a Google map, for sale and for rent
- Search by address, and filter by bedrooms, bathrooms, parking and property type
- Listing page with photos, details and the agent's contact card
- Add a listing, edit it, upload photos and publish it
- Page for managing your own listings
- Sign-up and sign-in with Clerk

## Built with

- Next.js 15 (App Router) and React 18
- Tailwind CSS with Radix UI components
- Supabase for the database and photo storage
- Clerk for authentication
- Google Maps and Places
- Formik for forms

## Run it locally

You need Node.js, and Supabase, Clerk and Google Maps Platform accounts.

```bash
git clone https://github.com/itohansan/realEstate.git
cd realEstate
npm install
```

Create a `.env.local` file in the project root:

```bash
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_API_KEY=
NEXT_PUBLIC_IMAGE_URL=

NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=
NEXT_PUBLIC_GOOGLE_PLACE_API_KEY=
```

`NEXT_PUBLIC_IMAGE_URL` is the public address of the Supabase storage bucket. The app expects two tables, `listing` and `listing-images`, and a storage bucket named `listing-images`.

```bash
npm run dev
```

Open http://localhost:3000.

## Known issues

- The database tables have to be created by hand. There is no setup script yet.
- There are no automated tests.
