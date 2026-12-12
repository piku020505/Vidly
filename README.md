# Vidly: a video meeting app built with Next.js and Stream

A Zoom-style web app for starting, scheduling and joining video meetings. I built it to learn how a real-time product fits together: auth, a video SDK, server actions and a responsive UI.

**Stack:** Next.js 14 (App Router) · TypeScript · Clerk (sign-in) · Stream Video React SDK · Tailwind CSS + shadcn/ui

## What you can do

- **Start a meeting now** or **schedule one** for a date and time, and copy its invite link.
- **Join by link**, with a setup screen to check camera and mic first.
- **In the call:** mute, camera on/off, screen sharing, recording, grid or speaker layout, and a participant list.
- **Personal room:** a fixed link you can reuse.
- **Upcoming, previous and recordings** pages that list your meetings and saved recordings.

Video, screen sharing and recording run on Stream's infrastructure; sign-in and sessions are handled by Clerk.

## Project layout

```
app/(auth)            sign-in and sign-up pages (Clerk)
app/(root)/(home)     home, upcoming, previous, recordings, personal room
app/(root)/meeting    the meeting page: setup screen, then the call
actions/              server action that issues Stream user tokens
components/ui/        meeting cards, modals, call list, meeting room
hooks/                fetch calls and a single call from Stream
providers/            Stream video client provider
```

## Run it locally

Create `.env.local` with:

```
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
NEXT_PUBLIC_STREAM_API_KEY=
STREAM_SECRET_KEY=
NEXT_PUBLIC_BASE_URL=http://localhost:3000
```

Then:

```bash
npm install
npm run dev
```

Open http://localhost:3000.

---

*Author: Pravin Kumar Mahato · [GitHub](https://github.com/piku020505)*
