# 🚀 Animated Portfolio - Setup Guide

## 1. Install Dependencies

```bash
npm install framer-motion
```

> Next.js, React, and Tailwind CSS should already be in your project.

---

## 2. File Structure

Copy these files into your project:

```
app/
  layout.tsx          ← Wraps everything (cursor, loader, scroll-to-top)
  page.tsx            ← Main page (assembles all sections)
  globals.css         ← CSS variables + Tailwind + custom styles

components/
  AnimatedCursor.tsx  ← Custom animated cursor
  PageLoader.tsx      ← Loading screen with progress bar
  Navbar.tsx          ← Sticky animated navbar with active section tracking
  Hero.tsx            ← Hero section with floating blobs + typing roles
  About.tsx           ← About section with animated stats
  Projects.tsx        ← Projects grid with filter + hover effects
  Skills.tsx          ← Skill bars + tech marquee
  Contact.tsx         ← Contact form with animations
  ScrollToTop.tsx     ← Floating scroll-to-top button

lib/
  animations.ts       ← Reusable framer-motion variants
```

---

## 3. Customize

### 🎨 Change accent color
In `app/globals.css`:
```css
:root {
  --accent: #00ff87;       /* ← Change this to your color */
  --accent-rgb: 0, 255, 135; /* ← Same color in RGB */
  --background: #060608;   /* ← Background color */
}
```

### 👤 Personal Info
- `components/Navbar.tsx` — Change `YourName`
- `components/Hero.tsx` — Change name, roles, description
- `components/About.tsx` — Change bio, stats, tech tags
- `components/Projects.tsx` — Replace `projects` array with your real projects
- `components/Skills.tsx` — Update skills and percentages
- `components/Contact.tsx` — Update email, location, socials

### 📷 Profile Photo (About section)
In `About.tsx`, find the image placeholder and replace with:
```tsx
import Image from "next/image";
// ...
<Image src="/your-photo.jpg" alt="Your Name" fill className="object-cover" />
```

### 📧 Form Submission (Contact section)
In `Contact.tsx`, replace the fake delay with your service:
```tsx
// Option A: Formspree
const res = await fetch("https://formspree.io/f/YOUR_ID", {
  method: "POST",
  body: JSON.stringify(formState),
  headers: { "Content-Type": "application/json" },
});

// Option B: EmailJS
// npm install emailjs-com
```

---

## 4. Animations Overview

| Component | Animation |
|-----------|-----------|
| Page | Loading screen with progress counter |
| Cursor | Custom magnetic cursor with mix-blend-difference |
| Navbar | Slides in from top, active section highlight |
| Hero | Staggered reveal, floating blobs, cycling roles |
| About | Left/right slide in on scroll, animated stats |
| Projects | Scale in cards with hover shimmer effect |
| Skills | Animated progress bars on scroll enter |
| Contact | Fade in form with success state animation |
| All sections | IntersectionObserver-based reveal animations |

---

## 5. Optional Enhancements

- **Dark/Light toggle** — Add a theme toggle to Navbar
- **Blog section** — Add MDX blog posts
- **Resume** — Add your PDF to `public/resume.pdf`
- **OG image** — Add social preview in `app/layout.tsx`
