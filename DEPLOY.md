# Deploying Karmamitra (free tier)

End-to-end guide for running the whole stack without paying anything.

## Architecture

| Piece | Host | Free-tier behavior |
|---|---|---|
| API (Express) | Render **Web Service** `karmamitra-api` | sleeps after ~15 min idle |
| Web (Vite React) | Vercel `your-app.vercel.app` | never sleeps |
| Database | MongoDB **Atlas M0** | 512 MB storage |
| Mobile | **Expo EAS Build** → Android APK | limited free builds/month |

The Render API is declared in [`render.yaml`](render.yaml) at the repo root
(a Render *Blueprint*). The Vite web app is deployed separately to Vercel.

Expected URLs:

- API: `https://karmamitra-api.onrender.com` (verify the assigned URL in the
  Render dashboard; use the actual assigned URL if it differs)
- Web: the Vercel domain assigned to your project, for example
  `https://your-app.vercel.app`

Use the API URL with `/api` appended in the web build variable and both EAS
profiles. `CLIENT_ORIGINS` is different: it must contain the Vercel web origin
only (no `/api` and no trailing slash).

## 1. Push to GitHub

The repo already has `origin` → `https://github.com/sreerakshaksamala13/karmamitra.git`:

```bash
git push origin main
```

## 2. Create the MongoDB Atlas database (one-time)

1. https://cloud.mongodb.com → **Build a Database** → **M0 (Free)** → pick a region.
2. **Database Access** → **Add New Database User** → username/password → grant
   `readWrite` on the `karmamitra` database only.
3. **Network Access** → **Add IP Address** → `0.0.0.0/0`
   (Render's outbound IPs aren't fixed on the free plan; open access is the
   standard free-tier trade-off — use a strong password.)
4. **Connect** → **Drivers** → Node → copy the connection string and append
   the database name:

```
mongodb+srv://USER:PASS@cluster0.xxxxx.mongodb.net/karmamitra?retryWrites=true&w=majority
```

Keep this string — Render prompts for it next.

## 3. Deploy the API (Render)

1. https://dashboard.render.com → **New +** → **Blueprint**.
2. Connect GitHub → select the `karmamitra` repo. Render reads `render.yaml`
   and shows the API service (Node.js + Express).
3. When prompted, fill in:
   - **MONGO_URI** — the Atlas string from step 2
   - **JWT_SECRET** — a long random string, e.g. `openssl rand -hex 32`
4. Click **Apply / Create Blueprint** and wait for the build to finish.

> `render.yaml` now declares **only the API**. The web app is deployed to
> Vercel in the next section.

## 4. Deploy the web app (Vercel)

1. Import the GitHub repo in Vercel.
2. Set **Root Directory** to `web` and leave framework detection on
   **Vite**. The SPA fallback is configured in [`web/vercel.json`](web/vercel.json).
3. In **Settings → Environment Variables**, set `VITE_API_URL` to the actual
   API URL with `/api`, for example
   `https://karmamitra-api.onrender.com/api`. Add it to the environments you
   deploy (Production, and Preview if needed).
4. Deploy and note the assigned Vercel domain.
5. In Render, set the API's `CLIENT_ORIGINS` to that exact Vercel origin, such
   as `https://your-app.vercel.app` (not the API URL and without a trailing
   slash), then redeploy the API if needed.

Vite embeds `VITE_API_URL` at build time. Any change to it requires a new
Vercel deployment.

## 5. Verify

```bash
curl https://karmamitra-api.onrender.com/api/health
# -> {"status":"ok","time":"..."}
```

Open your Vercel domain, register, log in, and create a worker. In DevTools →
Network, requests should go to your Render API's `/api/...` endpoints.

> **Cold starts:** the free API may sleep after inactivity; its first request
> after idle can take 30–60 seconds. Static web hosting does not sleep.

## 6. Seed demo data (optional; local or throwaway database only)

**Do not run the seed command against production or an Atlas database that
contains real data.** The seed script deletes all users, sites, workers,
attendance, and payments before inserting demo data. Only run it when
`MONGO_URI` points to a local or disposable database, and verify that value
before proceeding. To seed locally, start MongoDB with `npm run db:up`, set
`MONGO_URI=mongodb://127.0.0.1:27017/karmamitra` in `server/.env`, then run
`npm run seed` from the repository root.

## 7. Mobile app (Expo EAS)

`mobile/eas.json` bakes `EXPO_PUBLIC_API_URL` into the `preview` and
`production` build profiles (it's a build-time variable — the URL is inlined
into the JS bundle).

```bash
cd mobile
npx eas-cli login          # once per machine
npm run build:apk          # = eas build -p android --profile preview
```

When the build finishes, EAS emails a link to the **APK** — sideload it on any
Android device (also available at https://expo.dev under your account → Builds).

Notes:

- Free EAS quota allows a limited number of cloud builds/month. If you run out,
  build locally instead: `npx eas build -p android --profile preview --local`
  (requires Android SDK/NDK installed).
- The `production` profile builds an `.aab` for Google Play submission.

## 8. How the pieces fit together

```
Browser ──► your-app.vercel.app (Vite SPA)
                │
                └─ axios ──► karmamitra-api.onrender.com/api/... ──► Atlas
                                ▲
Phone app (EAS APK) ────────────┘   (EXPO_PUBLIC_API_URL)
```

- In Vercel, set **Root Directory** to `web` and define
  `VITE_API_URL=https://karmamitra-api.onrender.com/api` in project environment
  variables. The value is applied during the Vite build.
- The API's `CLIENT_ORIGINS` must contain the exact Vercel web origin, not the
  API URL. The SPA rewrite for deep links such as `/login` is in
  [`web/vercel.json`](web/vercel.json).

## Troubleshooting

| Symptom | Fix |
|---|---|
| Web app loads, every request fails with a CORS error | `CLIENT_ORIGINS` on the API must be exactly `https://<web-subdomain>` (no trailing slash). Update the env var → **Manual Deploy → Clear build cache & deploy**. |
| Refreshing `/login` returns 404 | Confirm Vercel Root Directory is `web` so it uses [`web/vercel.json`](web/vercel.json), which rewrites routes to `/index.html`. |
| API health check fails / won't start | Dashboard → *karmamitra-api* → **Logs**. Usual causes: malformed `MONGO_URI` (must include the `/karmamitra` DB name) or Atlas **Network Access** not allowing `0.0.0.0/0`. |
| Changing `VITE_API_URL` has no effect | It's **build-time** — trigger a new Vercel deployment after changing the environment variable. |
| Edited `render.yaml` but nothing changed | Blueprint files apply when the repo is connected. For day-to-day changes, edit env vars in the Render Dashboard directly. |
| First load after idle is slow | Expected free-plan behavior (see cold starts above). |

## Costs

Everything above can run on free tiers: Render free web service, Vercel,
MongoDB Atlas M0, and Expo EAS free plan. Free tiers change over time — check each
provider's pricing page if something in this doc goes stale.
