# Family Health Checkup Portal

Static HTML portal for tracking long-term lab trends for **Darunee T.** (`mama/`) and **Sanchai** (`papa/`).

## Structure

```text
health-check-web/
├── index.html          # Family landing page
├── mama/
│   └── index.html      # 8-year blood test report (Darunee T.)
├── papa/
│   └── index.html      # 13-year health checkup report (Sanchai)
├── vercel.json         # Vercel static config & privacy headers
├── robots.txt          # Blocks search engine indexing
└── .gitignore
```

## Deploy to GitHub + Vercel

> **Privacy tip:** Because these files contain personal medical records, create a **Private** GitHub repository (Vercel supports deploying from private repos on the free Hobby plan).

### 1. Push this folder to GitHub

```bash
cd health-check-web
git init
git add .
git commit -m "Initial family health checkup portal"
git branch -M main
git remote add origin https://github.com/<YOUR_USERNAME>/<YOUR_REPO>.git
git push -u origin main
```

### 2. Deploy on Vercel

1. Go to [vercel.com/new](https://vercel.com/new) and sign in with GitHub.
2. Import your repository (`<YOUR_REPO>`).
3. Leave **Framework Preset** as **Other** and **Build Command** empty (static HTML needs no build step).
4. Click **Deploy** — Vercel will serve:
   - `/` → Landing page
   - `/mama` → Darunee's report
   - `/papa` → Sanchai's report
