<p align="center">
  <img src="docs/screenshots/hero.png" alt="Dheu's feed, Find friends and a chat on a phone" width="100%" />
</p>

# Dheu

Dheu is a small photo community for friends, on the web and on Android. It works like early Instagram: photos from people you know, with no ads and no algorithm. *Dheu* means "wave" in Bengali.

Live site: [dheu-beige.vercel.app](https://dheu-beige.vercel.app)

## Features

- Posts with up to 10 photos, likes, comments and @mentions. Posts expire after 3 months.
- 24-hour stories, close friends, highlights and short notes.
- Real-time chat, 1-to-1 or in groups, with photos, voice messages and read receipts.
- Find friends: swipe through people in the community, and match when you both like each other.
- Public or private accounts, blocking and reporting.
- Push notifications on the web and on Android.
- Light and dark themes.
- An admin panel for invites, reports and moderation.

## Screenshots

<p align="center">
  <img src="docs/screenshots/story.png" width="32%" alt="A story" />
  <img src="docs/screenshots/match.png" width="32%" alt="A match in Find friends" />
  <img src="docs/screenshots/post.png" width="32%" alt="A post with comments and replies" />
</p>
<p align="center">
  <img src="docs/screenshots/messages.png" width="32%" alt="Messages with notes" />
  <img src="docs/screenshots/profile.png" width="32%" alt="A profile with highlights" />
  <img src="docs/screenshots/activity.png" width="32%" alt="Activity" />
</p>

<sub>The website in dark mode on a phone. Demo accounts with illustrated photos.</sub>

## Built with

- **Website:** Next.js 16, React 19, TypeScript and Tailwind CSS 4, hosted on Vercel.
- **Android app:** Kotlin and Jetpack Compose, in [`android/`](android).
- **Backend:** Supabase (Postgres, Auth, Storage and Realtime). Row Level Security in the database decides who can see what.

## Run it yourself

You need Node.js 20.9 or newer and a free [Supabase](https://supabase.com) project.

1. Clone the repo and install:
   ```bash
   git clone https://github.com/brownfishsalman/Dheu-Social-Media.git
   cd Dheu-Social-Media
   npm install
   ```
2. In your Supabase project, run the SQL files in [`supabase/migrations`](supabase/migrations) in order.
3. Copy `.env.example` to `.env.local`, then fill in your Supabase URL and keys.
4. Start the site:
   ```bash
   npm run dev
   ```
   Open http://localhost:3000. The first account you create becomes the admin.

Push notifications, email and the nightly cleanup are covered in [docs/OWNER-GUIDE.md](docs/OWNER-GUIDE.md). To build the Android app, see [android/README.md](android/README.md).

## Licence

Apache License 2.0. See [LICENSE](LICENSE).

The name *Dheu* and the logo aren't covered by the licence.
