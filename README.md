# 🥘 Kitchen Companion

A personal kitchen management app — track your pantry, build grocery lists, get recipe suggestions, and never forget your HelloFresh order.

## Features

- **Pantry Tracker** — Add items with quantity, unit, category, and low-stock thresholds. Status indicators (green/yellow/red) at a glance.
- **Smart Alerts** — Automatically flags items running low or out of stock, with one-click "Add to Grocery List."
- **Grocery List** — Check off items as you shop. Smart suggestions based on recipe needs.
- **Recipe Ideas** — Pantry-matched recipes built in. Hit **✨ Generate AI Recipes** for Claude-powered suggestions from your actual inventory.
- **HelloFresh Reminder** — Set a weekly browser notification to remind you to place your order.

All data saves to `localStorage` — no backend, no login, no accounts.

---

## Deploy to Vercel

### Option 1 — Vercel CLI (fastest)

```bash
npm i -g vercel
vercel
```

Follow the prompts. Done.

### Option 2 — GitHub + Vercel Dashboard

1. Push this repo to GitHub
2. Go to [vercel.com](https://vercel.com) → **New Project**
3. Import your GitHub repo
4. Framework preset: **Other**
5. Root directory: `/` (default)
6. Click **Deploy**

No build step required — it's a single static HTML file.

---

## Deploy to GitHub Pages (alternative)

1. Push to GitHub
2. Go to **Settings → Pages**
3. Source: **Deploy from a branch → main → / (root)**
4. Your app will be live at `https://yourusername.github.io/kitchen-companion`

---

## AI Recipe Generation

The **✨ Generate AI Recipes** button calls the Anthropic Claude API directly from your browser using the built-in API proxy on claude.ai. This works automatically when used inside Claude — no API key setup needed.

If you're hosting this outside of Claude.ai and want AI recipes to work, you'll need to add your Anthropic API key. Open `index.html` and find this line near the top of the `<script>` block:

```js
// Replace the fetch headers with:
headers: {
  "Content-Type": "application/json",
  "x-api-key": "YOUR_ANTHROPIC_API_KEY",
  "anthropic-version": "2023-06-01",
  "anthropic-dangerous-direct-browser-access": "true"
}
```

> ⚠️ Never commit your API key to GitHub. Use an environment variable or a lightweight serverless proxy if you need this in production.

---

## File Structure

```
kitchen-companion/
├── index.html      # The entire app — self-contained
├── vercel.json     # Vercel routing config
├── .gitignore
└── README.md
```

---

Built with vanilla HTML/CSS/JS. No frameworks, no build step, no dependencies.
