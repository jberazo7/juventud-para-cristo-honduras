# Juventud para Cristo Honduras

One-page static site for Juventud para Cristo Honduras.

## Project structure

- `index.html` - main page
- `logo-jpc-honduras.png` - footer logo
- `netlify.toml` - Netlify deploy config
- `vercel.json` - Vercel deploy config

## Auto-deploy with GitHub

### 1) Push this project to GitHub

```bash
git add .
git commit -m "Set up static site and deployment config"
git branch -M main
git remote add origin https://github.com/<your-user>/<your-repo>.git
git push -u origin main
```

### 2) Connect to Vercel (auto deploy on every push)

1. Go to https://vercel.com/new
2. Import your GitHub repo
3. Framework preset: `Other`
4. Build command: leave empty
5. Output directory: leave empty
6. Deploy

After this, every push to `main` republishes automatically.

### 3) Connect to Netlify (auto deploy on every push)

1. Go to https://app.netlify.com/start
2. `Add new site` -> `Import an existing project`
3. Choose GitHub and select your repo
4. Build command: leave empty
5. Publish directory: `.`
6. Deploy site

After this, every push to `main` republishes automatically.

## Notes

- You can use either platform, or both.
- If both are connected, each push will trigger deploys in both services.

