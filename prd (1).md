# AdForge AI — Product Requirements Document
### AI-Powered UGC Ad Generator | Frontend-Only Mock SaaS Platform
**Version:** 1.0.0  
**Status:** Final Draft  
**Author:** Product Team  
**Last Updated:** April 2026  
**Classification:** Internal — Engineering & Design

---

## Table of Contents

1. [Product Overview](#1-product-overview)
2. [Target Users](#2-target-users)
3. [Problem Statement](#3-problem-statement)
4. [Solution](#4-solution)
5. [Feature Breakdown](#5-feature-breakdown)
6. [User Flow](#6-user-flow)
7. [UX Guidelines](#7-ux-guidelines)
8. [UI Design System](#8-ui-design-system)
9. [Technical Architecture](#9-technical-architecture)
10. [Mock Data Strategy](#10-mock-data-strategy)
11. [Folder Structure](#11-folder-structure)
12. [Phased Development Plan](#12-phased-development-plan)
13. [Future Scope](#13-future-scope)

---

## 1. Product Overview

**Product Name:** AdForge AI  
**Tagline:** *"Turn any product into a viral ad — in 60 seconds."*  
**Product Type:** Frontend-only mock SaaS (portfolio/demo build)  
**Core Simulation:** AI-powered UGC (User-Generated Content) video ad generation

### What Is AdForge AI?

AdForge AI is a premium-looking, fully simulated SaaS platform that appears to use AI to generate short-form video advertisements from product images and influencer photos. The system mimics a real AI pipeline — complete with multi-step processing, live status updates, progress animations, and a final video output — but runs entirely on the frontend using timers, state management, and pre-loaded local assets.

The product is designed to be indistinguishable from a real, production-grade AI tool when viewed by recruiters, investors, or non-technical stakeholders.

### Platform Summary

| Property | Value |
|---|---|
| Framework | Next.js 14 (App Router) |
| Styling | Tailwind CSS + custom CSS variables |
| Animation | Framer Motion |
| State | Zustand |
| Auth | Simulated (no real auth) |
| Backend | None |
| Database | None |
| AI | Simulated via timers + mock data |
| Payments | Fake credit system |

---

## 2. Target Users

### Primary Persona: The Recruiter / Hiring Manager

**Name:** Sarah K., Senior Technical Recruiter  
**Context:** Reviewing a portfolio for a frontend or fullstack engineering role  
**Goals:** Understand what the candidate can build; assess UI/UX taste, product thinking, and engineering depth  
**Pain Point:** Most portfolio projects look unfinished or like tutorials  
**Reaction to AdForge AI:** "This looks like a real product. How did they build this?"

### Secondary Persona: The Investor / Stakeholder

**Name:** Marcus D., Angel Investor in AI Tooling  
**Context:** Early conversation, founder shares a demo  
**Goals:** Quickly evaluate product vision and execution ability  
**Pain Point:** Too many founders pitch decks, not enough working demos  
**Reaction to AdForge AI:** "Show me the product working."

### Tertiary Persona: The Real End User (Future)

**Name:** Jamie T., DTC Brand Owner  
**Context:** Running a Shopify store, spending $3K/month on ad creative  
**Goals:** Create UGC-style ads without hiring influencers or editors  
**Pain Point:** Professional video ads are expensive and slow  
**Reaction to AdForge AI:** "I want to actually use this."

---

## 3. Problem Statement

Creating high-converting video ads is expensive, slow, and inaccessible to most brands.

**The status quo:**
- Professional UGC video production costs $500–$5,000 per video
- Turnaround time is 5–14 business days
- Brands need to source, brief, and manage influencers manually
- Most small brands simply can't afford consistent ad creative

**What's missing in the market:**
- A tool that can take a product image and instantly generate a UGC-style video ad
- An AI that understands product positioning and matches appropriate influencer styles
- A workflow fast enough for performance marketers who need to test 10+ creatives per week

**The gap:**
No tool currently offers a seamless, zero-briefing-required path from product photo → video ad. AdForge AI simulates this future product experience.

---

## 4. Solution

AdForge AI presents a 5-step simulated AI pipeline:

```
Product Image + Influencer Image + Prompt
           ↓
   [ Asset Upload & Validation ]
           ↓
   [ AI Product Analysis ]
           ↓
   [ Influencer Matching & Script Generation ]
           ↓
   [ Video Rendering ]
           ↓
   Generated Ad Video + Script + Download
```

The experience is fast, beautiful, and convincing. The user feels like they are using a real AI tool. Under the hood, all steps are timer-driven with carefully designed intermediate states that maintain the illusion of intelligence.

### Key Differentiators (Simulated)

- **Zero briefs required** — the AI "understands" the product automatically
- **60-second generation** — impressively fast (hard-coded simulation)
- **UGC-first format** — outputs feel authentic, not corporate
- **Influencer matching** — fake persona selection with real-looking profiles
- **Script preview** — shows generated ad copy before video delivery

---

## 5. Feature Breakdown

### 5.1 Landing Page

**Purpose:** Convert visitors into sign-ups by communicating value instantly.

#### Hero Section
- Full-viewport dark-mode layout
- Animated gradient background (slow-moving, purple → blue → indigo)
- Bold headline: *"Your product. An influencer. A viral ad — in 60 seconds."*
- Subheadline: *"AdForge AI turns product photos into UGC-style video ads using the world's first agentic ad rendering engine."*
- Two CTAs: `Get Started Free` (primary, gradient) + `Watch Demo` (ghost button with play icon)
- Floating product mock — animated phone frame showing a looping video ad preview
- Subtle particle animation in background (CSS-based, no library needed)

#### Social Proof Bar
- Scrolling logo ticker: "Trusted by 1,200+ DTC brands" (logos are placeholder SVGs)
- Stat counters that animate on scroll:
  - `47,000+` ads generated
  - `$2.3M` in ad spend saved
  - `3.2×` average ROAS improvement
- All numbers are fake but formatted realistically

#### How It Works Section
- 3-step visual timeline
- Step 1: Upload product + model images
- Step 2: AI generates script + matches influencer style
- Step 3: Download your 30-second video ad
- Each step has an animated icon and 1–2 sentence description

#### Features Grid (6 cards)
| Feature | Description |
|---|---|
| Agentic Script Writing | AI writes platform-native ad copy for TikTok, Reels, YouTube Shorts |
| Influencer Style Matching | Matches your product to the right influencer archetype |
| Instant Rendering | 60-second average generation time |
| Multi-Platform Export | 9:16, 1:1, and 16:9 formats |
| A/B Variant Generation | Create 3 variants per generation |
| Brand Kit Integration | Upload fonts, colors, and logo for consistent output |

*Note: Features beyond core generation flow are listed as "Coming Soon" or shown as locked UI states.*

#### Pricing Section
Three tiers displayed as cards:

**Starter — $29/month**
- 10 ad generations/month
- 720p export quality
- Watermarked output
- Email support

**Growth — $99/month** *(Most Popular badge)*
- 50 ad generations/month
- 1080p export quality
- No watermark
- Priority support
- A/B variant generation

**Scale — $299/month**
- Unlimited generations
- 4K export quality
- Brand kit integration
- Dedicated account manager
- API access (beta)

*All pricing is display-only. Clicking any plan routes to the Signup page.*

#### Footer
- Logo + tagline
- Navigation links (all route to relevant sections or auth)
- Social icons (link to `#`)
- Legal copy: "© 2026 AdForge AI Inc. All rights reserved."

---

### 5.2 Authentication (Fake)

**Purpose:** Create the illusion of a real SaaS product with user accounts.

#### Design Rules
- No real validation beyond empty-field checks
- Any valid-looking email + password (6+ chars) proceeds to dashboard
- "Continue with Google" button shows a loading spinner for 1.2s then redirects to dashboard
- No actual OAuth, no tokens, no sessions

#### Login Page
- Centered card on dark background with subtle glassmorphism
- AdForge AI logo at top
- Fields: Email, Password
- Forgot Password link (shows a toast: "Reset link sent!" — no actual email)
- CTA: `Sign In` → 800ms loading state → redirect to `/dashboard`
- Footer: "Don't have an account? Sign up"

#### Signup Page
- Fields: Full Name, Work Email, Password, Confirm Password
- Password strength meter (visual only — animates based on character count, not actual strength)
- Terms checkbox (required to proceed visually, but no validation)
- CTA: `Create Account` → 1.2s loading → redirect to `/dashboard`
- Plan selector (optional, routes to same dashboard regardless)

#### State Management
```javascript
// Zustand auth store — no real auth
const useAuthStore = create((set) => ({
  isAuthenticated: false,
  user: null,
  login: (email) => {
    set({ 
      isAuthenticated: true, 
      user: { email, name: email.split('@')[0], credits: 10 } 
    })
  },
  logout: () => set({ isAuthenticated: false, user: null })
}))
```

---

### 5.3 Dashboard

**Purpose:** Primary workspace — where users initiate ad generation.

#### Layout
- Left sidebar (collapsed on mobile)
- Top navigation bar with: logo, credit counter, user avatar dropdown
- Main content area: generation form

#### Sidebar Navigation
- Dashboard (active)
- My Ads (shows grid of past "generations" — fake history from mock data)
- Brand Kit (locked/coming soon UI state)
- Analytics (locked/coming soon UI state)
- Settings
- Upgrade (links to pricing)

#### Credit System
- Displayed as: `⚡ 8 credits remaining` in top navigation
- Starts at 10 on first login (stored in Zustand)
- Decrements by 1 on each successful generation
- At 0 credits: generation button shows "Upgrade to continue" with modal
- Credits reset to 10 on page refresh (no persistence — by design)
- Visual indicator: progress bar below credit count (green → yellow → red as credits decrease)

#### Generation Form — Input Panel

**Section 1: Upload Assets**

Product Image Upload
- Large dashed border dropzone
- Accepts: JPG, PNG, WEBP
- On file select: shows preview thumbnail with remove button
- Drag-and-drop with visual hover state (border glow, background shift)
- Fake validation: any image file is accepted, no size or format checking

Model/Influencer Image Upload
- Same UI as product image
- Label: "Upload Influencer or Model Photo"
- Helper text: "Our AI will match their style to your product"

**Section 2: Product Details**

- Product Name (text input, required)
- Product Description (textarea, 4 rows, required)
  - Placeholder: "A hydrating serum with hyaluronic acid, vitamin C, and retinol. Targets fine lines, dark spots, and dullness. Dermatologist tested."
- Target Platform (select dropdown): TikTok, Instagram Reels, YouTube Shorts, Facebook
- Ad Tone (radio group): Energetic, Educational, Emotional, Humorous
- Optional Prompt (textarea, 2 rows)
  - Placeholder: "Focus on the morning routine use case. Make it feel aspirational but relatable."

**Section 3: Generate Button**

- Full-width gradient button: `Generate Ad ✦` 
- Below button: "Uses 1 credit per generation"
- Disabled state when: no images uploaded or required fields empty
- Loading state: button pulses with spinner on click

---

### 5.4 Generation Flow (Core UX)

**Purpose:** The centerpiece experience — must feel genuinely impressive.

When the user clicks "Generate Ad," the entire form panel transitions out and the Generation Progress view replaces it with a full-screen animation sequence.

#### Step Sequence

Each step is a timed phase with its own visual treatment:

---

**Step 1 — Uploading Assets**  
*Duration: 2.0 seconds*

```
Visual: Two file icons animate upward with upload trail effects
Progress Bar: 0% → 20%
Status Text: "Securely uploading your assets to our rendering cluster..."
Sub-text: "AdForge uses end-to-end encrypted transfer for all media"
```

---

**Step 2 — AI Product Analysis**  
*Duration: 3.5 seconds*

```
Visual: Scanning animation over the product image thumbnail
  - Horizontal scan line sweeps across image repeatedly
  - Bounding boxes appear around "detected" product features
  - Tags appear: "Skincare", "Premium", "Anti-aging", "Serum"
Progress Bar: 20% → 45%
Status Text: "Analyzing product features, category, and visual identity..."
Live Output (typewriter effect):
  ✓ Category detected: Skincare / Beauty
  ✓ Visual tone: Minimalist, premium
  ✓ Key benefit: Hydration + anti-aging
  ✓ Suggested hook: Before/after transformation
```

---

**Step 3 — Influencer Matching**  
*Duration: 2.5 seconds*

```
Visual: Grid of 6 blurred influencer profile cards "loading"
  - Cards appear one by one with a shimmer effect
  - 5 cards get a subtle "X" rejection indicator
  - 1 card glows green: "Match Found"
Progress Bar: 45% → 65%
Status Text: "Searching 12,000+ creator profiles for best style match..."
Match Card Shows:
  - Influencer avatar (from mock assets)
  - Name: "Maya R."
  - Tags: "Skincare", "Wellness", "2.3M followers"
  - Match score: "94% compatibility"
```

---

**Step 4 — Generating Script**  
*Duration: 3.0 seconds*

```
Visual: Script card with typewriter animation
Progress Bar: 65% → 85%
Status Text: "Writing platform-optimized script for TikTok format..."
Script Appears (typewriter):

  [HOOK — 0:00–0:03]
  "I tested this serum every morning for 30 days and I cannot believe my skin..."

  [PROBLEM — 0:03–0:08]  
  "I was dealing with dullness and fine lines that no filter could fix..."

  [SOLUTION — 0:08–0:20]
  "This is the AdVance Serum. Hyaluronic acid, Vitamin C, retinol — all in one drop."

  [PROOF — 0:20–0:27]
  "After week two, people were asking if I got a facial. I didn't."

  [CTA — 0:27–0:30]
  "Link in bio — it's worth every penny."
```

---

**Step 5 — Rendering Video**  
*Duration: 4.0 seconds*

```
Visual: Circular render progress ring (SVG animated stroke-dashoffset)
  - "Rendering frame 1 of 900..."
  - Frame counter increments rapidly (fake)
  - GPU usage bar: "Rendering Node #7 — 94% utilization"
Progress Bar: 85% → 100%
Status Text: "Rendering your 30-second video ad in 1080p..."
Final flash: "✓ Your ad is ready!"
```

---

#### Progress Bar Design
- Single unified progress bar at the top of the screen
- Smooth easing between checkpoints (no jumps)
- Color: gradient from purple → blue → green on completion
- Each step label appears above the bar as it enters that phase

#### Error State (Optional Polish)
- 5% chance (randomized) of showing a "Retrying render node..." warning
- Resolves after 1.5 seconds and continues normally
- Adds authenticity — real systems have retries

---

### 5.5 Output Screen

**Purpose:** Deliver the final "generated" ad and encourage re-use (more credit spend).

#### Layout
- Two-column layout (video left, details right) on desktop
- Stacked on mobile

#### Left Panel — Video Player
- HTML5 `<video>` element with custom controls UI
- Plays a pre-loaded video from `/public/ads/` folder
- Video selection logic: see Mock Data Strategy
- Controls: play/pause, mute, fullscreen, timeline scrubber
- Above video: "✦ Your ad is ready" with confetti burst animation on mount

#### Right Panel — Ad Details

**Script Card**
- Full generated script (same as Step 4 preview)
- Copy-to-clipboard button

**Ad Metadata**
- Platform: TikTok
- Duration: 30 seconds
- Format: 9:16 vertical
- Resolution: 1080p
- Generated: Just now

**Action Buttons**
- `⬇ Download Ad` — triggers download of the video file
- `🔁 Generate Variant` — resets to form, decrements 1 more credit
- `📋 Copy Script` — copies script text to clipboard
- `↗ Share` — copies fake shareable URL (e.g., `adforge.ai/ads/ax7f92`)

**Feedback Row**
- "How did we do?" with 5-star rating (no submission logic)
- Thumbs up / thumbs down (shows toast on click)

#### Re-generation Prompt
- After viewing output for 8 seconds: soft toast appears
  - "Want to test a different angle? Generate a variant →"
  - Click routes back to form with data pre-filled

---

### 5.6 My Ads Library

**Purpose:** Show history of "past generations" to reinforce the illusion of a used product.

#### Display
- Masonry or 3-column grid of video thumbnail cards
- Each card: thumbnail, product name, date, platform, duration
- Thumbnail: static frame from pre-loaded videos
- Hover: play button overlay appears

#### Mock History
- Pre-populated with 6–8 fake past generations on first dashboard load
- Data pulled from `mockAdsData.js` (hardcoded array of objects)
- Sorting: Most Recent (default), Platform, Product

#### Card Actions
- View — opens output screen with that mock video
- Download — triggers download
- Delete — removes card from local state (no real deletion)

---

## 6. User Flow

### 6.1 New Visitor Flow

```
Landing Page
  ↓ Click "Get Started Free"
Signup Page
  ↓ Fill name + email + password → Click "Create Account"
  ↓ 1.2s loading spinner
Dashboard (fresh state: 10 credits, empty form)
  ↓ Upload product image + model image
  ↓ Fill product name + description
  ↓ Click "Generate Ad"
Generation Flow (15-second animated pipeline)
  ↓ Step 1: Upload → Step 2: Analysis → Step 3: Match → Step 4: Script → Step 5: Render
Output Screen
  ↓ Watch video, read script
  ↓ Download or Generate Variant
Back to Dashboard (9 credits remaining)
```

### 6.2 Returning User Flow

```
Landing Page → Click "Sign In"
Login Page → Any email + password → Dashboard
  → My Ads tab: See mock history
  → Click any past ad → Output Screen
  → Generate new ad → same pipeline
```

### 6.3 Zero Credits Flow

```
Dashboard (0 credits)
  → Click "Generate Ad"
  → Credit Exhausted Modal appears
  → Two options: "Upgrade Plan" (shows pricing page) or "Dismiss"
  → No generation occurs
```

### 6.4 Mobile Flow

Same as desktop but:
- Sidebar collapses to bottom navigation bar
- Form inputs stack vertically
- Generation flow uses full-screen overlay
- Output video plays inline (no theater mode)

---

## 7. UX Guidelines

### 7.1 Motion Principles

**Philosophy:** Every transition earns its place. Animations must feel purposeful, not decorative.

| Interaction | Motion Type | Duration | Easing |
|---|---|---|---|
| Page transitions | Fade + slide up | 300ms | easeOut |
| Button hover | Scale + glow | 150ms | spring |
| Modal open | Scale from 0.95 + fade | 250ms | easeOut |
| Progress step enter | Slide right + fade in | 400ms | easeInOut |
| Card appear | Fade + translate Y -8px | 300ms | easeOut, staggered |
| Success state | Scale pulse + confetti | 500ms | spring |
| Typing animation | Character-by-character | variable | linear |
| Scan line | Linear loop | 1.5s | linear |

### 7.2 Feedback Principles

Every action must have immediate feedback:

- **Button click:** instant visual state change (loading spinner within 100ms)
- **File drop:** instant border glow + preview render
- **Field focus:** label float + border color shift
- **Error state:** red border + shake animation + message below field
- **Success action:** green checkmark + toast notification

### 7.3 Empty States

Every section with data must have a designed empty state:

- My Ads (no history): Illustration + "Generate your first ad to see it here"
- No images uploaded: Dashed border with animated dashed-line pulse

### 7.4 Loading States

No blank screens. Every loading state has:
- Skeleton screens for content areas (not spinners alone)
- Animated placeholder cards with shimmer sweep
- Progress indication wherever user waits > 500ms

### 7.5 Toasts

Use a toast system (top-right, 3s auto-dismiss) for:
- "Script copied to clipboard"
- "Reset link sent to your email"
- "Generation complete!"
- "Variant saved to your library"
- "Download started"

### 7.6 Accessibility

Even for a portfolio project, maintain:
- All interactive elements keyboard-navigable
- Focus rings visible
- Color contrast meets WCAG AA
- Alt text on all images
- Screen reader labels on icon-only buttons

---

## 8. UI Design System

### 8.1 Color Palette

```css
/* Core Brand */
--color-brand-primary: #7C3AED;       /* Violet 600 */
--color-brand-secondary: #4F46E5;     /* Indigo 600 */
--color-brand-accent: #06B6D4;        /* Cyan 500 */

/* Gradient */
--gradient-brand: linear-gradient(135deg, #7C3AED 0%, #4F46E5 50%, #06B6D4 100%);
--gradient-hero: radial-gradient(ellipse at top, #1E1B4B 0%, #0F0A1E 60%, #000000 100%);

/* Backgrounds */
--bg-base: #0A0A0F;                   /* Near-black */
--bg-surface: #111118;                /* Cards, panels */
--bg-elevated: #1A1A2E;               /* Modals, dropdowns */
--bg-glass: rgba(255,255,255,0.04);   /* Glassmorphism */

/* Text */
--text-primary: #F8F8FF;
--text-secondary: #A1A1B5;
--text-muted: #6B6B80;
--text-inverse: #0A0A0F;

/* Borders */
--border-subtle: rgba(255,255,255,0.06);
--border-default: rgba(255,255,255,0.10);
--border-strong: rgba(255,255,255,0.16);
--border-brand: rgba(124,58,237,0.40);

/* Status */
--color-success: #10B981;
--color-warning: #F59E0B;
--color-error: #EF4444;
--color-info: #3B82F6;
```

### 8.2 Typography

```css
/* Font Families */
--font-sans: 'Inter', system-ui, -apple-system, sans-serif;
--font-mono: 'JetBrains Mono', 'Fira Code', monospace;

/* Scale */
--text-xs:   0.75rem;   /* 12px — captions, labels */
--text-sm:   0.875rem;  /* 14px — body small, form labels */
--text-base: 1rem;      /* 16px — body default */
--text-lg:   1.125rem;  /* 18px — card titles */
--text-xl:   1.25rem;   /* 20px — section labels */
--text-2xl:  1.5rem;    /* 24px — dashboard headings */
--text-3xl:  1.875rem;  /* 30px — section headings */
--text-4xl:  2.25rem;   /* 36px — page headings */
--text-5xl:  3rem;      /* 48px — hero headline */
--text-6xl:  3.75rem;   /* 60px — hero hero */
--text-7xl:  4.5rem;    /* 72px — maximum hero size */

/* Weights */
--font-normal:   400;
--font-medium:   500;
--font-semibold: 600;
--font-bold:     700;
--font-black:    900;

/* Line Heights */
--leading-tight:  1.1;   /* Display text */
--leading-snug:   1.3;   /* Headings */
--leading-normal: 1.5;   /* Body */
--leading-relaxed:1.65;  /* Long-form */
```

### 8.3 Spacing System

Based on an 8px base unit:

```
4px  — xs  — tight spacing within components
8px  — sm  — padding inside small elements
12px — md  — gaps between related items
16px — lg  — standard component padding
24px — xl  — section internal spacing
32px — 2xl — between components
48px — 3xl — section gaps
64px — 4xl — major section breaks
96px — 5xl — hero section padding
128px— 6xl — between landing sections
```

### 8.4 Border Radius

```
--radius-sm: 6px;    /* Buttons, inputs, badges */
--radius-md: 10px;   /* Cards, panels */
--radius-lg: 16px;   /* Modals, large cards */
--radius-xl: 24px;   /* Feature cards, glass panels */
--radius-full: 9999px; /* Pills, avatars */
```

### 8.5 Shadow & Glow System

```css
/* Shadows */
--shadow-sm: 0 1px 2px rgba(0,0,0,0.4);
--shadow-md: 0 4px 16px rgba(0,0,0,0.5);
--shadow-lg: 0 8px 32px rgba(0,0,0,0.6);
--shadow-xl: 0 16px 64px rgba(0,0,0,0.7);

/* Glow Effects */
--glow-brand: 0 0 20px rgba(124,58,237,0.4), 0 0 60px rgba(124,58,237,0.15);
--glow-success: 0 0 20px rgba(16,185,129,0.4);
--glow-cyan: 0 0 20px rgba(6,182,212,0.4);
```

### 8.6 Glassmorphism Card

```css
.glass-card {
  background: rgba(255, 255, 255, 0.04);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: var(--radius-xl);
}
```

### 8.7 Component Tokens

**Primary Button:**
```css
background: var(--gradient-brand);
color: white;
border-radius: var(--radius-sm);
padding: 12px 24px;
font-weight: var(--font-semibold);
font-size: var(--text-sm);
letter-spacing: 0.01em;
box-shadow: var(--glow-brand);
transition: all 200ms ease;

:hover {
  opacity: 0.9;
  transform: translateY(-1px);
  box-shadow: var(--glow-brand), 0 8px 24px rgba(0,0,0,0.4);
}

:active {
  transform: translateY(0);
}
```

**Ghost Button:**
```css
background: transparent;
color: var(--text-primary);
border: 1px solid var(--border-default);
border-radius: var(--radius-sm);
padding: 12px 24px;

:hover {
  border-color: var(--border-brand);
  background: var(--bg-glass);
}
```

**Input Field:**
```css
background: var(--bg-surface);
border: 1px solid var(--border-subtle);
border-radius: var(--radius-sm);
padding: 12px 16px;
color: var(--text-primary);
font-size: var(--text-sm);

:focus {
  outline: none;
  border-color: var(--color-brand-primary);
  box-shadow: 0 0 0 3px rgba(124,58,237,0.15);
}
```

---

## 9. Technical Architecture

### 9.1 Stack Overview

```
AdForge AI (Frontend Only)
├── Next.js 14 (App Router)
│   ├── /app — page routing
│   ├── /components — reusable UI
│   └── /lib — utilities, hooks, mock logic
├── Tailwind CSS — utility-first styling
├── Framer Motion — animations
├── Zustand — global state
├── React Dropzone — file upload UI
└── /public — static assets (mock videos, images)
```

### 9.2 State Architecture (Zustand)

```javascript
// stores/useAppStore.js

const useAppStore = create((set, get) => ({
  // --- Auth State ---
  user: null,
  isAuthenticated: false,
  login: (email, name) => set({ 
    isAuthenticated: true, 
    user: { email, name, credits: 10, avatar: generateAvatar(email) } 
  }),
  logout: () => set({ isAuthenticated: false, user: null }),

  // --- Credits ---
  credits: 10,
  spendCredit: () => set((state) => ({ credits: Math.max(0, state.credits - 1) })),

  // --- Generation Form ---
  formData: {
    productImage: null,
    modelImage: null,
    productName: '',
    description: '',
    platform: 'tiktok',
    tone: 'energetic',
    prompt: '',
  },
  setFormData: (updates) => set((state) => ({ 
    formData: { ...state.formData, ...updates } 
  })),
  resetForm: () => set({ formData: initialFormData }),

  // --- Generation Flow ---
  generationStatus: 'idle', // idle | generating | complete | error
  currentStep: 0,
  stepProgress: 0,
  setGenerationStatus: (status) => set({ generationStatus: status }),
  setStep: (step) => set({ currentStep: step }),

  // --- Output ---
  output: null, // { videoFile, script, metadata }
  setOutput: (output) => set({ output }),

  // --- Ads Library ---
  adsLibrary: mockAdsData, // pre-populated
  addAd: (ad) => set((state) => ({ adsLibrary: [ad, ...state.adsLibrary] })),
}))
```

### 9.3 Generation Pipeline Simulation

```javascript
// lib/generateAd.js

const STEPS = [
  { id: 1, label: 'Uploading Assets',          duration: 2000, endProgress: 20 },
  { id: 2, label: 'Analyzing Product',          duration: 3500, endProgress: 45 },
  { id: 3, label: 'Matching Influencer',        duration: 2500, endProgress: 65 },
  { id: 4, label: 'Generating Script',          duration: 3000, endProgress: 85 },
  { id: 5, label: 'Rendering Video',            duration: 4000, endProgress: 100 },
]

export async function runGenerationPipeline(formData, callbacks) {
  const { onStepChange, onProgressUpdate, onComplete } = callbacks

  let overallProgress = 0
  const previousEnd = 0

  for (let i = 0; i < STEPS.length; i++) {
    const step = STEPS[i]
    onStepChange(step)

    const startProgress = i === 0 ? 0 : STEPS[i - 1].endProgress
    const endProgress = step.endProgress

    // Smooth progress animation within each step
    await animateProgress(startProgress, endProgress, step.duration, onProgressUpdate)
  }

  // Select output video
  const selectedVideo = selectVideo(formData)
  const script = generateScript(formData)

  onComplete({ video: selectedVideo, script, metadata: buildMetadata(formData) })
}

async function animateProgress(from, to, duration, onUpdate) {
  return new Promise((resolve) => {
    const startTime = Date.now()
    const tick = () => {
      const elapsed = Date.now() - startTime
      const t = Math.min(elapsed / duration, 1)
      const eased = easeInOutCubic(t)
      const current = from + (to - from) * eased
      onUpdate(current)
      if (t < 1) requestAnimationFrame(tick)
      else resolve()
    }
    requestAnimationFrame(tick)
  })
}

function easeInOutCubic(t) {
  return t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2
}
```

### 9.4 Video Selection Logic

```javascript
// lib/selectVideo.js

const VIDEO_MAP = {
  skincare: ['/ads/skincare-01.mp4', '/ads/skincare-02.mp4'],
  fashion:  ['/ads/fashion-01.mp4', '/ads/fashion-02.mp4'],
  food:     ['/ads/food-01.mp4'],
  fitness:  ['/ads/fitness-01.mp4', '/ads/fitness-02.mp4'],
  tech:     ['/ads/tech-01.mp4'],
  default:  ['/ads/default-01.mp4', '/ads/default-02.mp4'],
}

const CATEGORY_KEYWORDS = {
  skincare: ['serum', 'skin', 'face', 'moisturizer', 'spf', 'retinol', 'hyaluronic'],
  fashion:  ['shirt', 'dress', 'jeans', 'outfit', 'wear', 'style', 'clothing'],
  food:     ['food', 'snack', 'drink', 'protein', 'supplement', 'nutrition'],
  fitness:  ['gym', 'workout', 'fitness', 'yoga', 'run', 'training', 'exercise'],
  tech:     ['app', 'device', 'gadget', 'tech', 'software', 'platform', 'tool'],
}

export function selectVideo(formData) {
  const text = `${formData.productName} ${formData.description}`.toLowerCase()
  
  for (const [category, keywords] of Object.entries(CATEGORY_KEYWORDS)) {
    if (keywords.some((kw) => text.includes(kw))) {
      const videos = VIDEO_MAP[category]
      return videos[Math.floor(Math.random() * videos.length)]
    }
  }

  // Fallback: random from default pool
  const defaults = VIDEO_MAP.default
  return defaults[Math.floor(Math.random() * defaults.length)]
}
```

### 9.5 Script Generation

```javascript
// lib/generateScript.js

const HOOKS = [
  "I tested this for 30 days straight and I cannot go back...",
  "This is the one product that actually delivered what it promised.",
  "Okay, real talk — I was skeptical but now I'm obsessed.",
  "No filter. No editing. This is what {product} did to my {benefit} in 3 weeks.",
]

const CTAS = {
  tiktok: "Link in bio — I've got a discount code just for you.",
  instagram: "Save this post and grab the link in my bio.",
  youtube: "Check the description for 20% off your first order.",
  facebook: "Click the link below — limited stock available.",
}

export function generateScript(formData) {
  const hook = pickRandom(HOOKS).replace('{product}', formData.productName)
  const cta = CTAS[formData.platform] || CTAS.tiktok

  return {
    hook,
    problem: `Before I found ${formData.productName}, I was dealing with the kind of problem that no amount of searching seemed to solve.`,
    solution: `Then I tried ${formData.productName}. ${formData.description.split('.')[0]}.`,
    proof: `Within the first two weeks, I noticed a real difference. Other people started asking what I was doing differently.`,
    cta,
  }
}
```

### 9.6 Routing Structure (Next.js App Router)

```
/app
├── page.jsx                    ← Landing page
├── layout.jsx                  ← Root layout
├── (auth)/
│   ├── login/page.jsx          ← Login screen
│   └── signup/page.jsx         ← Signup screen
├── (dashboard)/
│   ├── layout.jsx              ← Dashboard shell (sidebar + nav)
│   ├── dashboard/page.jsx      ← Main generation form
│   ├── generate/page.jsx       ← Generation flow (full-screen)
│   ├── output/page.jsx         ← Output / result screen
│   ├── ads/page.jsx            ← My Ads library
│   └── settings/page.jsx       ← Settings (mostly static)
└── not-found.jsx               ← 404 page
```

---

## 10. Mock Data Strategy

### 10.1 Pre-loaded Video Assets

Store 5–8 short videos (15–30 seconds each) in `/public/ads/`. 

**Sourcing options:**
- Use royalty-free stock footage from Pexels or Pixabay (free for portfolio use)
- Use Mixkit.co for free ad-style clips
- Compress with HandBrake or FFmpeg to keep file sizes under 5MB each

**Recommended categories to cover:**
- 2x skincare / beauty ads
- 1x fashion / lifestyle
- 1x fitness / wellness  
- 1x tech / app demo
- 2x generic / unboxing style

**File naming convention:**
```
/public/ads/
  skincare-01.mp4
  skincare-02.mp4
  fashion-01.mp4
  fitness-01.mp4
  fitness-02.mp4
  tech-01.mp4
  default-01.mp4
  default-02.mp4
```

### 10.2 Mock Ads Library Data

```javascript
// lib/mockAdsData.js

export const mockAdsData = [
  {
    id: 'ad-001',
    productName: 'GlowUp Serum',
    platform: 'tiktok',
    thumbnail: '/thumbnails/serum-thumb.jpg',
    video: '/ads/skincare-01.mp4',
    createdAt: '2 hours ago',
    duration: '0:30',
    status: 'complete',
  },
  {
    id: 'ad-002',
    productName: 'FlexCore Leggings',
    platform: 'instagram',
    thumbnail: '/thumbnails/leggings-thumb.jpg',
    video: '/ads/fashion-01.mp4',
    createdAt: '1 day ago',
    duration: '0:28',
    status: 'complete',
  },
  {
    id: 'ad-003',
    productName: 'ZenFocus App',
    platform: 'youtube',
    thumbnail: '/thumbnails/app-thumb.jpg',
    video: '/ads/tech-01.mp4',
    createdAt: '3 days ago',
    duration: '0:25',
    status: 'complete',
  },
  // ... 4–5 more entries
]
```

### 10.3 Mock Influencer Profiles

Used in Step 3 of the generation flow:

```javascript
export const mockInfluencers = [
  { id: 1, name: 'Maya R.', niche: 'Skincare', followers: '2.3M', match: 94, avatar: '/influencers/maya.jpg' },
  { id: 2, name: 'Jordan T.', niche: 'Fitness', followers: '890K', match: 88, avatar: '/influencers/jordan.jpg' },
  { id: 3, name: 'Priya S.', niche: 'Wellness', followers: '1.1M', match: 91, avatar: '/influencers/priya.jpg' },
  { id: 4, name: 'Alex M.', niche: 'Lifestyle', followers: '3.4M', match: 76, avatar: '/influencers/alex.jpg' },
  { id: 5, name: 'Casey B.', niche: 'Fashion', followers: '560K', match: 82, avatar: '/influencers/casey.jpg' },
  { id: 6, name: 'Dana W.', niche: 'Tech', followers: '720K', match: 79, avatar: '/influencers/dana.jpg' },
]
// The "winning" influencer is selected based on highest match score for simplicity
```

### 10.4 Maintaining the Illusion of Intelligence

These techniques sustain the impression of real AI:

| Technique | Implementation |
|---|---|
| Variable timing | Each step has slightly randomized duration (±200ms jitter) |
| Typewriter output | Script text appears character by character, mimicking generation |
| "Detected" tags | Product feature tags appear with a staggered animation after image upload |
| Frame counter | Fake frame counter increments rapidly during render step |
| GPU utilization | Animated bar showing "render node" usage (random 87–96%) |
| Retry behavior | 5% random chance of showing "Retrying node..." then auto-resuming |
| Real-time timestamps | "Generated 2 minutes ago" using actual Date.now() |
| Varied output | Script hooks are randomized from a pool so repeat uses feel different |

---

## 11. Folder Structure

```
adforge-ai/
├── public/
│   ├── ads/                      ← Mock video files (mp4)
│   ├── thumbnails/               ← Video poster frames (jpg)
│   ├── influencers/              ← Mock influencer avatars (jpg)
│   ├── logos/                    ← Client logo SVGs (for landing page ticker)
│   └── favicon.ico
│
├── app/
│   ├── page.jsx                  ← Landing page
│   ├── layout.jsx                ← Root layout (fonts, metadata)
│   ├── globals.css               ← Global styles, CSS variables
│   ├── (auth)/
│   │   ├── login/page.jsx
│   │   └── signup/page.jsx
│   └── (dashboard)/
│       ├── layout.jsx            ← Dashboard shell
│       ├── dashboard/page.jsx
│       ├── generate/page.jsx
│       ├── output/page.jsx
│       ├── ads/page.jsx
│       └── settings/page.jsx
│
├── components/
│   ├── ui/                       ← Base UI components
│   │   ├── Button.jsx
│   │   ├── Input.jsx
│   │   ├── Card.jsx
│   │   ├── Badge.jsx
│   │   ├── Toast.jsx
│   │   ├── Modal.jsx
│   │   ├── Progress.jsx
│   │   └── Skeleton.jsx
│   ├── landing/
│   │   ├── Hero.jsx
│   │   ├── Features.jsx
│   │   ├── HowItWorks.jsx
│   │   ├── Pricing.jsx
│   │   ├── SocialProof.jsx
│   │   └── Footer.jsx
│   ├── auth/
│   │   ├── LoginForm.jsx
│   │   └── SignupForm.jsx
│   ├── dashboard/
│   │   ├── Sidebar.jsx
│   │   ├── TopNav.jsx
│   │   ├── CreditBadge.jsx
│   │   ├── GenerationForm.jsx
│   │   ├── ImageUploader.jsx
│   │   └── NoCreditModal.jsx
│   ├── generation/
│   │   ├── GenerationFlow.jsx    ← Master container
│   │   ├── StepUpload.jsx
│   │   ├── StepAnalysis.jsx
│   │   ├── StepMatching.jsx
│   │   ├── StepScript.jsx
│   │   ├── StepRender.jsx
│   │   └── ProgressBar.jsx
│   └── output/
│       ├── VideoPlayer.jsx
│       ├── ScriptCard.jsx
│       ├── AdMetadata.jsx
│       └── ActionButtons.jsx
│
├── lib/
│   ├── generateAd.js             ← Pipeline orchestrator
│   ├── selectVideo.js            ← Video selection logic
│   ├── generateScript.js         ← Script generation
│   ├── mockAdsData.js            ← Seeded library data
│   ├── mockInfluencers.js        ← Influencer profiles
│   └── utils.js                  ← Helpers (clsx, formatters)
│
├── stores/
│   └── useAppStore.js            ← Zustand store
│
├── hooks/
│   ├── useGeneration.js          ← Pipeline hook
│   ├── useCredits.js             ← Credit management
│   └── useToast.js               ← Toast notifications
│
├── tailwind.config.js
├── next.config.js
└── package.json
```

---

## 12. Phased Development Plan

Total estimated time: **3–4 weeks** for a solo developer

---

### Phase 1 — Foundation & Landing Page
**Duration:** 4–5 days  
**Goal:** Fully polished marketing site that impresses on first visit

**Tasks:**
- [ ] Initialize Next.js 14 project with Tailwind + Framer Motion
- [ ] Set up CSS variables and design token system in `globals.css`
- [ ] Build `Button`, `Card`, `Badge` base components
- [ ] Build `Hero` section — animated gradient, headline, CTAs, mock phone
- [ ] Build `SocialProof` ticker bar with stat counters (scroll-triggered)
- [ ] Build `HowItWorks` section with animated step timeline
- [ ] Build `Features` grid (6 cards with icons)
- [ ] Build `Pricing` section (3-tier cards)
- [ ] Build `Footer`
- [ ] Wire all CTA buttons to auth routes
- [ ] Add page-level scroll animations (Framer Motion `useInView`)

**Acceptance Criteria:**
- Landing page renders on all viewport sizes
- Animations are smooth (60fps)
- All sections complete and visually polished
- CTAs navigate to correct routes

---

### Phase 2 — Auth UI
**Duration:** 2–3 days  
**Goal:** Convincing login/signup flow with fake auth state

**Tasks:**
- [ ] Set up Zustand store with auth state
- [ ] Build `LoginForm` with email/password fields, Google button
- [ ] Build `SignupForm` with name, email, password, confirm, plan selector
- [ ] Add loading states (spinner, button disabled)
- [ ] Add password strength meter (visual only)
- [ ] Wire form submit → loading state → redirect to dashboard
- [ ] Add "Continue with Google" → 1.2s spinner → dashboard
- [ ] Protect dashboard routes (redirect to login if not authenticated)
- [ ] Build `ForgotPassword` flow → toast "Email sent"

**Acceptance Criteria:**
- Any email/password routes to dashboard
- Google OAuth simulation feels real
- No validation errors block a determined user
- Animated transitions between auth screens

---

### Phase 3 — Dashboard & Form
**Duration:** 4–5 days  
**Goal:** Professional workspace with complete generation form

**Tasks:**
- [ ] Build dashboard shell layout (sidebar + topnav)
- [ ] Build `Sidebar` with navigation items and active states
- [ ] Build `TopNav` with credit badge, avatar dropdown
- [ ] Build `CreditBadge` with visual progress bar
- [ ] Build `ImageUploader` with drag-and-drop, preview, remove
- [ ] Build `GenerationForm` with all input sections
- [ ] Add form validation (require images + name + description)
- [ ] Build `NoCreditModal` for zero-credit state
- [ ] Build `My Ads` page with mock library grid
- [ ] Build `Settings` page (mostly static display)
- [ ] Wire sidebar navigation

**Acceptance Criteria:**
- Dashboard loads with 10 credits in topnav
- Image upload shows preview and remove button
- Generate button disabled until required fields filled
- My Ads page shows mock history

---

### Phase 4 — Generation Flow & Output
**Duration:** 5–6 days  
**Goal:** The centerpiece experience — convincing AI simulation

**Tasks:**
- [ ] Build `GenerationFlow` container (full-screen takeover)
- [ ] Build `ProgressBar` component (smooth animated fill)
- [ ] Build `StepUpload` — file icon animations, upload trail effect
- [ ] Build `StepAnalysis` — scan line over image, tag appearance
- [ ] Build `StepMatching` — influencer card grid, rejection + selection
- [ ] Build `StepScript` — typewriter script output
- [ ] Build `StepRender` — SVG ring, frame counter, GPU bar
- [ ] Implement `generateAd.js` pipeline orchestrator with timing
- [ ] Implement `selectVideo.js` keyword → video mapping
- [ ] Implement `generateScript.js` template engine
- [ ] Build `Output` page — video player, script card, action buttons
- [ ] Add confetti burst on output mount
- [ ] Wire "Download" button (actual download of the video file)
- [ ] Wire "Generate Variant" (reset form, decrement credit)
- [ ] Add new ad to library after generation

**Acceptance Criteria:**
- Full pipeline runs in ~15 seconds without interruption
- Each step has distinct visual identity
- Video plays correctly on output page
- Download button works
- Credits decrement correctly

---

### Phase 5 — Polish, Animations & QA
**Duration:** 3–4 days  
**Goal:** Production-level feel, zero rough edges

**Tasks:**
- [ ] Audit all animations — ensure 60fps, no jank
- [ ] Add page transition animations (all route changes)
- [ ] Add micro-interactions on all buttons, inputs, cards
- [ ] Add `Toast` system — wire to all action feedback points
- [ ] Test all flows on mobile (375px, 390px, 414px)
- [ ] Test on tablet (768px, 1024px)
- [ ] Cross-browser test: Chrome, Safari, Firefox
- [ ] Add loading skeleton screens to Ads library
- [ ] Add empty state illustrations
- [ ] Optimize video files (compress to < 5MB each)
- [ ] Add `<head>` metadata (og:image, title, description)
- [ ] Add subtle noise texture to dark backgrounds
- [ ] Final accessibility pass (keyboard nav, focus rings, aria labels)
- [ ] Write README with setup instructions and product overview

**Acceptance Criteria:**
- No janky transitions anywhere
- Fully functional on mobile Safari
- All toast notifications fire at correct moments
- Loading states feel polished, never blank
- Performance: LCP < 2.5s on landing page

---

## 13. Future Scope

When this product is built for real, the following would be integrated:

### Real AI Stack

| Component | Technology |
|---|---|
| Image analysis | GPT-4 Vision or Claude 3 Haiku |
| Script generation | Claude 3.5 Sonnet / GPT-4o |
| Voice synthesis | ElevenLabs or PlayHT |
| Video rendering | Runway ML Gen-3 or Kling AI API |
| Avatar / influencer | HeyGen API or Tavus |
| Asset storage | AWS S3 + CloudFront |
| Video transcoding | AWS MediaConvert |

### Real Infrastructure

- **Auth:** Clerk or Supabase Auth (OAuth + magic link)
- **Database:** Supabase (PostgreSQL) or PlanetScale
- **Payments:** Stripe Billing with subscription tiers
- **Job Queue:** BullMQ or Inngest for async video generation
- **Storage:** Cloudflare R2 for video/image storage
- **CDN:** Cloudflare for global video delivery
- **Analytics:** PostHog for product analytics
- **Monitoring:** Sentry + Datadog

### Real Features to Unlock

- **Multi-variant generation** — A/B test 3 versions at once
- **Brand kit** — Upload fonts, colors, logo; applied to all outputs
- **Custom influencer upload** — Use your own team/spokesperson
- **Platform publishing** — Direct push to TikTok Ads Manager, Meta Ads
- **Performance tracking** — Track CTR, ROAS of generated ads
- **Collaboration** — Team workspaces, commenting, approval flow
- **API access** — Webhook-based generation for enterprise customers
- **White-label** — Agencies can rebrand AdForge for their clients

### Monetization Strategy (Real)

- **Freemium:** 2 free generations, then paywall
- **Starter $29/month:** 10 generations/month
- **Growth $99/month:** 50 generations + analytics
- **Scale $299/month:** Unlimited + API + white-label
- **Enterprise:** Custom pricing + SLA + dedicated support

---

## Appendix A — Dependencies

```json
{
  "dependencies": {
    "next": "^14.2.0",
    "react": "^18.3.0",
    "react-dom": "^18.3.0",
    "framer-motion": "^11.0.0",
    "zustand": "^4.5.0",
    "react-dropzone": "^14.2.0",
    "clsx": "^2.1.0",
    "tailwind-merge": "^2.3.0"
  },
  "devDependencies": {
    "tailwindcss": "^3.4.0",
    "autoprefixer": "^10.4.0",
    "postcss": "^8.4.0"
  }
}
```

---

## Appendix B — Environment Setup

```bash
# Create project
npx create-next-app@latest adforge-ai --typescript --tailwind --app

# Install dependencies
cd adforge-ai
npm install framer-motion zustand react-dropzone clsx tailwind-merge

# Create folder structure
mkdir -p public/{ads,thumbnails,influencers,logos}
mkdir -p components/{ui,landing,auth,dashboard,generation,output}
mkdir -p lib stores hooks

# Start dev server
npm run dev
```

---

*This PRD is complete and build-ready. Each phase is independently shippable. Start with Phase 1 to get a live, impressive landing page within 4 days.*

---

**Document End**  
AdForge AI PRD v1.0.0 — Confidential
