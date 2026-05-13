# MenuFlow — Production Deployment & Architecture Guide

This document outlines the production architecture and step-by-step deployment instructions for the MenuFlow SaaS platform.

## 🏗 Architecture Overview

MenuFlow is a modern, serverless SaaS application built with a robust multi-tenant architecture:

*   **Frontend:** Next.js 16 (App Router), React, TypeScript, TailwindCSS, shadcn/ui.
*   **Backend:** Supabase (PostgreSQL, Go true-serverless API, Storage, Auth).
*   **Authentication:** Supabase Auth (Email/Password) with SSR cookie management.
*   **Multi-tenancy:** Handled at the database level via PostgreSQL Row-Level Security (RLS). Every restaurant owner is strictly isolated to their own data.
*   **Routing:** Slug-based dynamic routing (`/menu/[slug]`) for public access to each tenant's digital menu.
*   **File Storage:** Supabase Storage for food images and restaurant assets, optimized via Next.js `next/image`.

## 🚀 Deployment Instructions

### 1. Supabase Setup

1.  Create a new project on [Supabase](https://supabase.com).
2.  Navigate to the **SQL Editor** in your Supabase dashboard.
3.  Copy the contents of `supabase/schema.sql` and run it. This will:
    *   Create all necessary tables (`restaurants`, `categories`, `menu_items`).
    *   Set up foreign key constraints and cascades.
    *   Enable Row-Level Security (RLS) on all tables.
    *   Create access policies ensuring multi-tenant security.
    *   Create auto-updating `updated_at` triggers.
4.  Navigate to **Storage** in the Supabase dashboard.
5.  Create a new bucket named `menu-images`.
    *   Make sure it is set to **Public**.
    *   You can set a file size limit (e.g., 5MB) and allow only `image/jpeg, image/png, image/webp` MIME types.
    *   Run the storage policies part of `schema.sql` if you haven't already.

### 2. Environment Variables

Create a production `.env` file or configure these in your hosting provider (e.g., Vercel):

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
NEXT_PUBLIC_APP_URL=https://your-production-domain.com
```

> **Security Note:** Never expose the `SUPABASE_SERVICE_ROLE_KEY` to the browser. It is strictly for server-side operations that require bypassing RLS (if needed in the future).

### 3. Deploying to Vercel (Recommended)

Next.js apps are best hosted on Vercel for optimal edge caching and performance.

1.  Push your code to a GitHub repository.
2.  Log in to [Vercel](https://vercel.com) and click **Add New... -> Project**.
3.  Import your GitHub repository.
4.  Configure the **Environment Variables** using the keys from step 2.
5.  Click **Deploy**.

Vercel will automatically detect the Next.js framework, install dependencies, build the application, and deploy it to a global edge network.

## 🔐 Security Best Practices Implemented

*   **Row-Level Security (RLS):** Policies are enforced at the database layer. Even if the frontend API is compromised, users can never read or modify data belonging to other restaurants.
*   **Server-Side Auth Validation:** Dashboard routes are protected via Next.js Proxy (`proxy.ts`) using secure HTTP-only cookies.
*   **Image Validation:** File types and sizes are restricted both on the client side and at the Supabase Storage level to prevent malicious uploads.
*   **Optimistic UI with Server Validation:** The dashboard uses optimistic updates for a fast UX, but relies on true server responses to confirm state changes.

## 📈 Scaling Considerations

As the platform grows, consider the following optimizations:

1.  **CDN Caching for Public Menus:** Vercel automatically caches Next.js server components. Since public menus change less frequently than dashboard data, consider increasing the caching `revalidate` time for the `/menu/[slug]` routes.
2.  **Supabase Connection Pooling:** If you experience high traffic spikes, enable Supavisor (Supabase's built-in connection pooler) in your Supabase database settings.
3.  **Image Optimization:** The current setup uses standard `<img>` tags for raw speed and simplicity. For massive scaling, consider integrating Next.js `<Image>` component coupled with a dedicated image optimization proxy if Supabase storage transformations become costly.
