<img width="800" alt="image" src="https://github.com/user-attachments/assets/7047dfb0-b978-42ba-9abd-72d0601bda80">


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
```



## Create a middleware file src/middleware.ts:
```typescript
import { authMiddleware } from "@clerk/nextjs";

export default authMiddleware();

export const config = {
  matcher: ["/((?!.*\\..*|_next).*)", "/", "/(api|trpc)(.*)"],
};


## Set up Webhook Endpoint

1. Install necessary packages:

```bash
npm install svix @clerk/nextjs
```

2. Create a webhook handler route in src/app/api/webhooks/clerk/route.ts:

```typescript
import { Webhook } from 'svix'
import { headers } from 'next/headers'
import { WebhookEvent } from '@clerk/nextjs/server'

export async function POST(req: Request) {
  const WEBHOOK_SECRET = process.env.WEBHOOK_SECRET

  if (!WEBHOOK_SECRET) {
    throw new Error('Please add WEBHOOK_SECRET from Clerk Dashboard to .env or .env.local')
  }

  const headerPayload = headers();
  const svix_id = headerPayload.get("svix-id");
  const svix_timestamp = headerPayload.get("svix-timestamp");
  const svix_signature = headerPayload.get("svix-signature");

  if (!svix_id || !svix_timestamp || !svix_signature) {
    return new Response('Error occurred -- no svix headers', {
      status: 400
    })
  }

  const payload = await req.json()
  const body = JSON.stringify(payload);

  const wh = new Webhook(WEBHOOK_SECRET);

  let evt: WebhookEvent

  try {
    evt = wh.verify(body, {
      "svix-id": svix_id,
      "svix-timestamp": svix_timestamp,
      "svix-signature": svix_signature,
    }) as WebhookEvent
  } catch (err) {
    console.error('Error verifying webhook:', err);
    return new Response('Error occurred', {
      status: 400
    })
  }

  // Handle the webhook
  const eventType = evt.type;
  if (eventType === 'user.created') {
    console.log('New user created:', evt.data);
    // Add your logic here
  }

  return new Response('', { status: 200 })
}
```


## Configure Clerk Webhooks

- In the Clerk Dashboard, go to the "Webhooks" section.
- Click "Add Endpoint".
- Enter your webhook URL (e.g., https://your-app.onrender.com/api/webhooks/clerk).
<img width="700" alt="image" src="https://github.com/user-attachments/assets/7070e3f6-dfbc-4d43-b755-b0bd50800a28">

- Select the events you want to subscribe to (e.g., user.created).
- Save the webhook configuration.


## Deploy to Render.com

<img width="700" alt="image" src="https://github.com/user-attachments/assets/3883486e-129c-45ec-a620-14e87f748fbc">

- Create a new Web Service on Render.com.
- Connect your GitHub repository.
- Configure the build settings:
- Build Command: npm run build
- Start Command: npm start


## Add environment variables:

- NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY
- CLERK_SECRET_KEY
- WEBHOOK_SECRET (from Clerk Dashboard)

**Deploy your application.**


## Test the Webhook
- In the Clerk Dashboard, go to the webhook settings.
- Use the "Send example" feature to test your webhook.
- Check your Render.com logs to confirm the webhook was received and processed.


