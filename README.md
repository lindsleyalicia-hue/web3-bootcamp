# Web3 Bootcamp 🔗

**The Future of the Internet, Explained Simply.**

A free, jargon-free, single-page web bootcamp that teaches blockchain, cryptocurrency, and Web3 from absolute scratch — no coding knowledge, no finance background, no prior exposure needed.

---

## What Is This?

Most explainers about Web3 assume you already know half of the vocabulary. This bootcamp doesn't. Every concept is introduced using plain English and everyday analogies — blockchain is a "shared notebook nobody can secretly edit," a crypto wallet is like holding the deed to your home, and a seed phrase is compared to a master key you must never lose.

It's designed for the person who nods along at dinner conversations about crypto, then quietly Googles everything later.

---

## Live Demo

Deployed at: [https://www.perplexity.ai/computer/a/web3-bootcamp-bLlF477ZQsWVS3kpp4tDQg](https://www.perplexity.ai/computer/a/web3-bootcamp-bLlF477ZQsWVS3kpp4tDQg)

---

## Project Structure

```
web3-bootcamp/
├── index.html      # All content, layout, quiz logic, and scripts
├── base.css        # CSS reset and foundational defaults
├── style.css       # Design tokens, component styles, theming
└── README.md       # This file
```

The project is intentionally zero-dependency — no build tools, no npm, no bundler. Open `index.html` directly in a browser or serve with any static file server.

---

## Sections

### 1. Hero
Introduces the bootcamp with a bold headline, a short "what even is this?" paragraph, and CTAs to start learning.

### 2. Plain-Language Explainers ("Start Here")
Four explainer cards covering:
- What the regular internet (Web2) is and who controls it
- What Web3 is trying to fix
- What blockchain actually means (with the bulletin board analogy)
- What cryptocurrency is and how it differs from regular payments

Each card includes a **"Think of it like…"** analogy box.

### 3. How a Transaction Works
A 5-step visual flow showing exactly what happens when you send crypto — without a single technical term. Steps walk through: initiating, network verification, consensus, blockchain recording, and final delivery.

### 4. Course Modules (6 total)

| Module | Title | Time |
|--------|-------|------|
| 01 | How the Internet Actually Works | ~15 min |
| 02 | Blockchain: The Shared Notebook | ~20 min |
| 03 | Crypto: Digital Money Explained | ~25 min |
| 04 | Smart Contracts: Rules Without Lawyers | ~20 min |
| 05 | NFTs, DeFi & the Web3 World | ~25 min |
| 06 | What to Do With This Knowledge | ~20 min |

Each module card lists specific topics covered and links to the lesson.

### 5. Testimonials
Three fictional-but-realistic testimonials grounding the tone: a retired teacher, a marketing manager, and a small business owner — all non-technical learners.

### 6. Interactive Quiz (5 Questions)
A fully client-side JavaScript quiz covering:
- What blockchain is
- What "decentralized" means
- What a crypto wallet actually holds
- What a seed phrase is
- What an NFT is

Features: per-question feedback with explanations, a live score counter, a progress bar, and a results screen with score-based messages. Fully restartable.

### 7. Plain English Glossary (16 terms)
Every piece of jargon explained without jargon:

> Blockchain, Cryptocurrency, Bitcoin, Ethereum, Wallet, Smart Contract, NFT, DeFi, DAO, Mining, Gas Fee, Seed Phrase, Decentralized, Web3, HODL, Altcoin

### 8. Call-to-Action Banner
Full-width gradient banner encouraging users to begin Module 1.

---

## Design System

The site uses a custom design system built entirely in vanilla CSS custom properties (no Tailwind, no framework).

### Color Palette
| Token | Light Mode | Dark Mode | Purpose |
|-------|-----------|-----------|---------|
| `--color-bg` | `#f4f2ff` | `#0d0b1a` | Page background |
| `--color-surface` | `#ffffff` | `#13102a` | Cards, panels |
| `--color-primary` | `#5b21b6` | `#a78bfa` | Electric indigo — CTAs, accents |
| `--color-accent` | `#d97706` | `#fbbf24` | Warm gold — highlights |
| `--color-text` | `#1a1330` | `#e8e4ff` | Body copy |
| `--color-text-muted` | `#6b5e8a` | `#9d94cc` | Secondary text |

### Typography
- **Display / Headings:** [Chillax](https://www.fontshare.com/fonts/chillax) — playful, bold, approachable (loaded from Fontshare CDN)
- **Body:** [General Sans](https://www.fontshare.com/fonts/general-sans) — clean, readable, professional (loaded from Fontshare CDN)

### Dark Mode
Fully supported via `[data-theme]` attribute. Toggle button in the navigation switches modes. Respects `prefers-color-scheme` on first load.

### Responsive Design
Mobile-first. Breakpoints at 768px. The navigation collapses to a hamburger menu on small screens, grid layouts shift to single columns.

### Animations
Scroll-reveal animations via `IntersectionObserver` on `.reveal` elements. Hover lift effects on cards. All animations respect `prefers-reduced-motion`.

---

## Running Locally

### Option 1 — Open directly (simplest)
```bash
# Clone the repo
git clone https://github.com/<your-username>/web3-bootcamp.git
cd web3-bootcamp

# Just open the file in your browser
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

### Option 2 — Local dev server (recommended, avoids any CORS quirks)

Using Python (pre-installed on most systems):
```bash
cd web3-bootcamp
python3 -m http.server 8080
# Then open http://localhost:8080 in your browser
```

Using Node.js:
```bash
cd web3-bootcamp
npx serve .
# Then open the URL shown in your terminal
```

Using VS Code:
Install the **Live Server** extension, right-click `index.html`, and select "Open with Live Server."

---

## Customization

### Adding Real Module Content
Each module card has a `<a class="module-card__link">` pointing to `#`. Replace `href="#"` with a link to your actual lesson page (another HTML file, a hosted video, a PDF, etc.).

### Changing Colors
All colors are CSS custom properties in `style.css` under `:root` (light mode) and `[data-theme='dark']`. Change `--color-primary` and `--color-accent` to retheme the entire site instantly.

### Adding Quiz Questions
The quiz is driven by the `quizData` array in `index.html`. Each entry follows this shape:
```js
{
  question: "Your question here?",
  options: ["Option A", "Option B", "Option C", "Option D"],
  correct: 1,           // zero-based index of the correct option
  explanation: "Why this answer is correct, explained plainly."
}
```

### Adding Glossary Terms
Find the `.glossary-grid` div in `index.html` and add a new `.glossary-item` block:
```html
<div class="glossary-item reveal">
  <div class="glossary-item__term">Your Term</div>
  <p class="glossary-item__def">Plain-English definition here.</p>
</div>
```

---

## Browser Support

Works in all modern browsers (Chrome, Firefox, Safari, Edge). No polyfills needed. Uses:
- CSS custom properties (variables)
- CSS `color-mix()` — Safari 16.2+, Chrome 111+, Firefox 113+
- `IntersectionObserver` — all modern browsers
- `matchMedia` for dark mode detection

---

## Philosophy

This project is built on one idea: **complexity is usually a failure of explanation, not a failure of the audience.**

Blockchain isn't hard. The jargon is hard. Strip the jargon, use the right analogy, and anyone can understand this stuff.

---

## License

MIT — free to use, modify, and redistribute. A link back to this repo is appreciated but not required.
