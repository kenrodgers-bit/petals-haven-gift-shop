# Petals Haven Gift Shop

Created and maintained by **RgDev**.

An e-commerce platform built for Petals Haven Gift Shop.

---

## Deploying to Vercel

1. **Push your code to GitHub** (or GitLab/Bitbucket).
2. Log in to your [Vercel Dashboard](https://vercel.com/) and click **Add New > Project**.
3. Import your repository.
4. Configure the project environment variables (see below) before clicking **Deploy**.

---

## Setting Up Supabase

### 1. Create a Supabase Project
1. Go to [Supabase](https://supabase.com/) and sign in.
2. Click **New Project**, fill in your project details, and set a database password.

### 2. Retrieve API Credentials
1. In your Supabase project dashboard, navigate to **Project Settings > API**.
2. Copy your **Project URL** and your **anon / public** key (and `service_role` key if required by your backend).

### 3. Set Up Environment Variables
Create a local `.env.local` file (and add these to your **Vercel Project Settings > Environment Variables**):

```env
NEXT_PUBLIC_SUPABASE_URL=[https://your-project-ref.supabase.co](https://your-project-ref.supabase.co)
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
