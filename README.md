# Perro Bendito Estudio

Full-stack website for **Perro Bendito Estudio**, a studio offering classes and marketing services, with a public site and a custom admin CMS. Built with Next.js (App Router), React, TypeScript, Prisma and PostgreSQL, and deployed on Vercel.

**Live demo:** https://perrobendito.vercel.app

## Features

- **Public site:** home, classes (`/clases` and `/clases/[slug]`), marketing services (`/marketing` and `/marketing/[slug]`), about (`/quienes-somos`) and contact (`/contacto`).
- **Contact form:** validated with Zod in a Server Action and stored in the database.
- **Admin CMS (`/admin`):**
  - Manage classes, teachers, marketing services and FAQs (create, edit, delete).
  - Review contact messages.
  - "Personalizar" screens to edit the content of the home, classes, marketing, about and contact pages.
  - Upload images and videos from the admin straight to Vercel Blob (client uploads; only logged-in admins can get an upload token).
- **Admin authentication:** login checks the password against a bcrypt hash, and the session is a signed JWT (jose) stored in an httpOnly cookie. `proxy.ts` redirects unauthenticated requests to `/admin/*` to the login page.

## Stack

- Next.js 16, React 19, TypeScript
- Tailwind CSS 4
- Prisma 6 with PostgreSQL (models: `AdminUser`, `Teacher`, `ClassItem`, `ServiceItem`, `Faq`, `ContentBlock`, `ContactSubmission`)
- Vercel Blob (`@vercel/blob`)
- Server Actions, jose, bcryptjs, Zod

## Getting started

1. Install dependencies:

   ```bash
   npm install
   ```

2. Copy `.env.example` to `.env` and fill in the variables:

   ```
   DATABASE_URL, DIRECT_URL, AUTH_SECRET, ADMIN_EMAIL, ADMIN_PASSWORD, BLOB_READ_WRITE_TOKEN
   ```

3. Apply migrations and seed the database:

   ```bash
   npx prisma migrate deploy
   npm run db:seed
   ```

4. Run the development server:

   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000). The admin is at [http://localhost:3000/admin](http://localhost:3000/admin).
