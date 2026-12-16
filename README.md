# KryonBD — Flagship Electronics Storefront (Vercel Ready)

Developed by Syed Alauddin Shamim.

## Hidden Admin Portal (`/admin`)
- The Admin link is completely hidden from the public storefront.
- **On Vercel**: Visit `https://your-site.vercel.app/admin` (preconfigured via `vercel.json`).
- **On VS Code Live Server / Local**: Visit `http://127.0.0.1:5500/#/admin` (or `?admin`).
- On your first visit, create your own **Admin ID** and **Password** (SHA-256 hashed). You can update your ID/Password anytime inside the **Admin ID & Password** tab.

## Run Locally in VS Code + Chrome
1. Open `kryonbd-website` in VS Code.
2. Install **Live Server** (Ritwick Dey) and click **Go Live** on `index.html`.

## Deploy to Vercel
- **GitHub Desktop → Vercel**: Publish `kryonbd-website` to GitHub, then import into Vercel with **Framework Preset: Other** and click **Deploy**.
- **Vercel CLI**: Run `npx vercel --prod` inside `kryonbd-website`.
