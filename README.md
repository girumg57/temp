# Gemini Canvas React App

This package converts your uploaded Gemini Canvas source file into a deployable Vite + React app.

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

## Easiest deployment

### Vercel
1. Create a GitHub repo and upload this folder.
2. Import the repo into Vercel.
3. Vercel should detect Vite automatically.
4. Deploy.

### Netlify
1. Upload this folder to a GitHub repo and connect it to Netlify.
2. Build command: `npm run build`
3. Publish directory: `dist`

## Notes
- Tailwind styling is loaded through the Tailwind CDN in `index.html` to keep setup minimal.
- Your original file was React JSX source, not a directly runnable HTML page.
