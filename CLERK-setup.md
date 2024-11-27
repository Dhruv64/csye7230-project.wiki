<img width="1126" alt="image" src="https://github.com/user-attachments/assets/7047dfb0-b978-42ba-9abd-72d0601bda80">


# Setting up Clerk with Next.js and Webhooks on Render.com

## 1. Create a Clerk Account

1. Go to the Clerk website (https://clerk.com/).
2. Click on "Sign Up" or "Get Started" to create a new account.
3. Follow the registration process, providing necessary information.

## 2. Set up Clerk in Next.js

1. Install the Clerk Next.js package:
   ```bash
   npm install @clerk/nextjs



2. Create a new Clerk application in the Clerk dashboard.
3. Copy the Publishable Key and Secret Key from the Clerk dashboard.
4. Create a .env.local file in your Next.js project root and add the keys:

```bash
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_publishable_key
CLERK_SECRET_KEY=your_secret_key
