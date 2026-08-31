# Elite Mail Data — Homepage Concept

Static, single-file website. No build step, no dependencies.

## Deploy to Vercel (via GitHub)

1. Push this folder to a new GitHub repo:
   ```
   git init
   git add .
   git commit -m "Homepage concept"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/elite-mail-data-site.git
   git push -u origin main
   ```

2. Go to vercel.com → sign in with GitHub → **Add New → Project** → import this repo.

3. Framework Preset: **Other**. Leave Build Command and Output Directory empty. Root Directory: `./`.

4. Click **Deploy**. Your site goes live at `your-project.vercel.app`.

5. (Optional) Settings → Domains → add your real domain and update DNS at your registrar.

## Before going live

- Swap the illustrative example record data in the sample section if you re-add one.
- Confirm all 18 industry counts in the coverage explorer stay accurate.
- Double-check the competitor comparison pricing (Apollo.io, ZoomInfo, etc.) — those figures are publicly reported and can shift.
