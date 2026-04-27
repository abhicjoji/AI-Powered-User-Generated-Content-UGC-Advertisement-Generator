# AdForge AI

AdForge AI is a frontend-only mock SaaS product built from the supplied PRD. It simulates an AI-powered UGC ad generator with a polished landing page, fake auth, a credit-based dashboard, a multi-step animated generation pipeline, and a playable output/library experience.

## Stack

- Next.js 14 App Router
- React 18
- Tailwind CSS
- Framer Motion
- Zustand
- Lucide React

## Local Run

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

## Included Demo Assets

- Product image: `images/watch.png`
- Influencer image: `images/athlete.png`
- Mock ad video: `videos/Cinematic_Product_Ad_Generation.mp4`

These are copied into `public/` and reused across the landing demo, influencer matching cards, mock ads library, and generated output views.

## Auto Video Matching

Predetermined videos are now matched from filename conventions.

- Put videos in `public/ads/`
- Name them like `<category>--<variant>.mp4`
- Type that category in the dashboard `Category` field
- Run `npm run sync:videos` if needed, or just restart `npm run dev`

See [VIDEO_MATCHING_NOTE.md](/E:/adgen/VIDEO_MATCHING_NOTE.md:1) for the quick guide.

## Implemented Flow

- Marketing landing page with hero, social proof, feature cards, pricing, and footer
- Fake login/signup with simulated loading states and Google sign-in
- Dashboard with credit counter, image uploads, product brief form, and no-credit modal
- 5-step animated generation pipeline
- Output view with video playback, metadata, script copy, download, share, and feedback actions
- My Ads library with seeded history plus newly generated items
- Settings page with static product-style panels
