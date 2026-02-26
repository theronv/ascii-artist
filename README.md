# ASCII Artisan PWA

A mobile-optimized Progressive Web App that generates ASCII art from text prompts using Claude AI.

## Features

- 🎨 Generate detailed ASCII art from any text prompt
- 📱 Mobile-first design with pinch-to-zoom on art output
- 💾 Caches last generated art for offline viewing
- 📋 One-tap copy to clipboard
- 📲 Installable as a PWA (add to home screen)
- 🌙 Retro terminal aesthetic with amber glow and CRT effects

## Setup & Deployment

This app calls the Anthropic API **directly from the browser**. For this to work:

### Option A: Local Dev with Proxy (Recommended)
Use a proxy server that injects your API key. The app sends requests to `/api/proxy` which forwards to Anthropic with your key.

### Option B: Simple Static Deploy (for personal use)
Since the app calls `https://api.anthropic.com/v1/messages` directly, you'll need to configure CORS or use a simple proxy.

**Quick deploy with Netlify:**
1. Drop this folder into [netlify.com/drop](https://netlify.com/drop)
2. Add a `netlify.toml` with a redirect/proxy rule injecting your API key
3. Done — share the URL!

**For a full proxy setup**, add this Netlify function (`netlify/functions/claude.js`):
```js
const ANTHROPIC_API_KEY = process.env.ANTHROPIC_API_KEY;
exports.handler = async (event) => {
  const body = JSON.parse(event.body);
  const res = await fetch('https://api.anthropic.com/v1/messages', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': ANTHROPIC_API_KEY,
      'anthropic-version': '2023-06-01'
    },
    body: JSON.stringify(body)
  });
  const data = await res.json();
  return { statusCode: 200, body: JSON.stringify(data) };
};
```
Then update `API_URL` in `index.html` to `/.netlify/functions/claude`.

## Files

- `index.html` — Main app (single file, self-contained)
- `manifest.json` — PWA manifest for installability
- `sw.js` — Service worker for offline caching
- `icon-192.png` / `icon-512.png` — App icons (add your own)

## Usage

1. Type a prompt like *"a samurai warrior"* or *"a rocket launching"*
2. Tap **Generate Art** (or Cmd+Enter on desktop)
3. Watch the ASCII magic appear!
4. Pinch to zoom on mobile, copy with one tap

---

Built with Claude AI · Retro terminal aesthetic
