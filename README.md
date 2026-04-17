<h1 align="center">Remote Interview App</h1>

A full-stack interview platform built with Next.js 14, featuring video calling, screen sharing, screen recording, code collaboration, and role-based scheduling.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Data Model](#data-model)
- [Authentication & User Sync Flow](#authentication--user-sync-flow)
- [Prerequisites](#prerequisites)
- [Setup Guide](#setup-guide)
- [Environment Variables](#environment-variables)
- [Running the App](#running-the-app)
- [Using the App](#using-the-app)
- [Troubleshooting](#troubleshooting)
- [Project Structure](#project-structure)

---

## Features

- Video calls with multiple participants
- Screen sharing
- Screen recording
- Authentication and role-based authorization (candidate / interviewer)
- Interview scheduling
- Monaco code editor for collaborative coding
- Post-interview comments and ratings
- Server components, layouts, and server actions
- Real-time data sync via Convex
- Tailwind CSS + shadcn/ui styling

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript |
| Auth | Clerk |
| Database / Backend | Convex |
| Video / Calling | Stream Video SDK |
| Styling | Tailwind CSS + shadcn/ui |
| Code Editor | Monaco |
| Webhook verification | Svix |

---

## Architecture

High-level picture of how the four services work together:

```mermaid
flowchart LR
    B["Browser (Next.js)"] -->|Sign in| C["Clerk"]
    B -->|queries / mutations| X["Convex"]
    B -->|WebRTC / RTMP| S["Stream Video"]
    C -->|JWT template 'convex'| X
    C -->|webhook user.created| X
    X -->|stores interview| DB[("users / interviews / comments")]
    B -.->|SSR| N["Next.js Server"]
    N -->|token for call| S
```

Notes:

- Clerk issues a JWT (using a template named `convex`) so Convex can identify the signed-in user.
- A Clerk webhook (`user.created`) hits a Convex HTTP action which inserts the user into the `users` table with role `candidate`.
- Stream video tokens are minted by a Next.js server action using the signed-in Clerk user.

---

## Data Model

Convex tables defined in [convex/schema.ts](convex/schema.ts):

```mermaid
erDiagram
    USERS ||--o{ INTERVIEWS : "candidate"
    USERS ||--o{ INTERVIEWS : "interviewers"
    INTERVIEWS ||--o{ COMMENTS : "has"
    USERS ||--o{ COMMENTS : "writes"

    USERS {
        string name
        string email
        string image
        string role "candidate or interviewer"
        string clerkId "unique Clerk user id"
    }
    INTERVIEWS {
        string title
        string description
        number startTime
        number endTime
        string status
        string streamCallId
        string candidateId
        stringArr interviewerIds
    }
    COMMENTS {
        string content
        number rating
        string interviewerId
        id interviewId
    }
```

---

## Authentication & User Sync Flow

When a new user signs up through Clerk, they are automatically added to the Convex `users` table with the default role `candidate`:

```mermaid
sequenceDiagram
    participant U as New User
    participant App as Next.js App
    participant Clerk
    participant Convex as Convex HTTP Action
    participant DB as users table

    U->>App: Sign up
    App->>Clerk: Create account
    Clerk-->>App: Session established
    Clerk->>Convex: POST /clerk-webhook (user.created)
    Convex->>Convex: Verify Svix signature (CLERK_WEBHOOK_SECRET)
    Convex->>DB: insert user { role: "candidate" }
    DB-->>App: user available via getUserByClerkId
```

After sync, an admin promotes a user to `interviewer` by editing the row in the Convex dashboard.

---

## Prerequisites

- Node.js 18+ and npm
- A free account on each of:
  - [Clerk](https://clerk.com)
  - [Convex](https://convex.dev)
  - [Stream](https://getstream.io) (Video & Audio product)

---

## Setup Guide

The end-to-end setup has five phases. Do them in order:

```mermaid
flowchart TD
    A[1. Install dependencies] --> B[2. Create Clerk app]
    B --> C[3. Create Convex project]
    C --> D[4. Configure Clerk ↔ Convex]
    D --> E[5. Create Stream app]
    E --> F[6. Run the app]
    D --> G[Optional: Clerk webhook for auto user sync]
```

### 1. Install dependencies

```shell
npm install
```

### 2. Create a Clerk application

1. Go to https://dashboard.clerk.com and create a new application.
2. Pick the sign-in methods you want (Email + Google is fine).
3. From the **API Keys** page, copy:
   - `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` (starts with `pk_test_...`)
   - `CLERK_SECRET_KEY` (starts with `sk_test_...`)

### 3. Create a Convex project

In the project directory, run:

```shell
npx convex dev
```

Follow the prompts:
- Device name: press Enter
- Log in in the opened browser
- Choose **create a new project** or pick an existing one

This command writes `CONVEX_DEPLOYMENT` and `NEXT_PUBLIC_CONVEX_URL` into `.env` automatically and pushes the code in [convex/](convex/) to your deployment. Leave it running in its own terminal.

### 4. Configure Clerk ↔ Convex

Two things are required for Convex to trust JWTs issued by your Clerk instance.

**4a. Create the `convex` JWT template in Clerk**

1. In the Clerk dashboard → **Configure** → **JWT Templates** → **+ New template**
2. Pick the **Convex** preset
3. Leave the name as `convex`
4. Click **Save**

**4b. Point Convex at your Clerk domain**

Edit [convex/auth.config.ts](convex/auth.config.ts) and replace the `domain` value with the Issuer URL shown on the JWT template page (something like `https://<your-slug>.clerk.accounts.dev`):

```ts
export default {
  providers: [
    {
      domain: "https://<your-slug>.clerk.accounts.dev",
      applicationID: "convex",
    },
  ],
};
```

The `npx convex dev` process will redeploy automatically when it detects the change.

### 5. Create a Stream Video app

1. Go to https://getstream.io/dashboard and create an app (product: **Video & Audio**).
2. Copy:
   - `NEXT_PUBLIC_STREAM_API_KEY` (public API key)
   - `STREAM_SECRET_KEY` (secret)

### 6. (Optional) Configure the Clerk webhook for auto user sync

Without this step, every new sign-up must be inserted into the Convex `users` table manually.

```mermaid
flowchart LR
    Clerk[Clerk user.created] -->|POST| URL["<deployment>.convex.site/clerk-webhook"]
    URL --> Verify[Verify Svix signature]
    Verify -->|CLERK_WEBHOOK_SECRET| Mutation[syncUser mutation]
    Mutation --> Users[(users table)]
```

1. In Clerk → **Configure** → **Webhooks** → **Add Endpoint**.
2. Endpoint URL: `https://<your-deployment>.convex.site/clerk-webhook`
   - Use the **HTTP Actions URL** from the Convex dashboard (ends in `.convex.site`, NOT `.convex.cloud`).
3. Subscribe to the **`user.created`** event.
4. Save. Clerk shows a **Signing Secret** (starts with `whsec_...`). Copy it.
5. In the Convex dashboard → **Settings** → **Environment Variables** → add:
   - Name: `CLERK_WEBHOOK_SECRET`
   - Value: `whsec_...`
6. Save. Future sign-ups will appear automatically in the `users` table.

---

## Environment Variables

Create a `.env` file in the project root:

```
# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...

# Convex (npx convex dev will fill these in)
CONVEX_DEPLOYMENT=dev:<your-deployment>
NEXT_PUBLIC_CONVEX_URL=https://<your-deployment>.convex.cloud

# Stream
NEXT_PUBLIC_STREAM_API_KEY=...
STREAM_SECRET_KEY=...
```

`CLERK_WEBHOOK_SECRET` is NOT set in `.env` — it lives in the Convex environment, not the Next.js environment.

---

## Running the App

You need **two terminals** running at the same time:

**Terminal 1 — Convex backend:**

```shell
npx convex dev
```

**Terminal 2 — Next.js frontend:**

```shell
npm run dev
```

Open http://localhost:3000.

---

## Using the App

### Roles

- **candidate** — default role. Can join interviews they are invited to.
- **interviewer** — can schedule interviews and post ratings/comments.

New users land in the `users` table with `role: "candidate"`. To promote yourself to interviewer:

1. Convex dashboard → **Data** → `users` table
2. Find your row, double-click the `role` cell
3. Change to `"interviewer"` and press Enter to save

### Scheduling an interview

Once you are an interviewer, a **Schedule** link appears in the navbar (or visit `/schedule`). The form lets you:

- Enter title and description
- Pick date and time
- Choose a candidate from the registered users
- Pick one or more interviewers
- Submit — creates a Stream call and an `interviews` row

To have a candidate to invite, sign up a second user (different email or incognito window).

### Joining a call

Participants open the interview card → **Join** → they land in a call with:

- Stream video/audio
- Screen share
- Screen recording
- A Monaco code editor panel for live coding

After the call, interviewers can leave comments and a rating.

---

## Troubleshooting

**`auth() was called but Clerk can't detect usage of clerkMiddleware()`**
Clear the build cache and restart:
```shell
rm -rf .next
npm run dev
```
Make sure `src/middleware.ts` exists and `.env` has both Clerk keys.

**`404 on /v1/client/sessions/.../tokens/convex`**
The `convex` JWT template isn't created in Clerk yet. See step 4a.

**Convex throws "no auth provider matches"**
The domain in [convex/auth.config.ts](convex/auth.config.ts) doesn't match your Clerk instance. Update it and save — `npx convex dev` will redeploy.

**Signed-in user isn't in the `users` table**
You either signed up before configuring the webhook, or the webhook isn't configured. Either:
- Add a row manually via the Convex **Data** tab, OR
- Finish step 6 and sign up a fresh user.

**Firebase 404s in console**
`GET /firebase-messaging-sw.js 404` comes from a browser extension, not the app. Ignore or test in incognito.

---

## Project Structure

```
.
├── convex/                 # Convex backend (DB + server functions)
│   ├── schema.ts           # Tables: users, interviews, comments
│   ├── auth.config.ts      # Clerk trust config
│   ├── http.ts             # Clerk webhook receiver
│   ├── users.ts            # syncUser, getUsers, getUserByClerkId
│   ├── interviews.ts       # interview CRUD
│   └── comments.ts         # comments / ratings
├── src/
│   ├── middleware.ts       # Clerk middleware
│   ├── actions/            # Server actions (e.g. Stream token)
│   ├── app/
│   │   ├── (root)/         # Authenticated pages: home, schedule, meeting, recordings
│   │   ├── (admin)/        # Admin dashboard
│   │   └── layout.tsx      # Clerk + Convex + theme providers
│   ├── components/         # UI components (Navbar, providers, etc.)
│   ├── constants/
│   ├── hooks/
│   └── lib/
├── public/
├── .env                    # Local secrets (gitignored)
├── next.config.mjs
├── tailwind.config.ts
└── tsconfig.json
```
