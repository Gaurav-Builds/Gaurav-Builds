# Setup — Publishing Your GitHub Profile (`Gaurav-Builds`)

Everything in this folder is ready to push to your special profile repository:
**`https://github.com/Gaurav-Builds/Gaurav-Builds`** (the repo name must match your GitHub username **exactly** and be **Public**).

---

## 1. Create the repository on GitHub

1. Go to https://github.com/new
2. Set **Repository name** to **`Gaurav-Builds`** (GitHub will show a green box saying *"You found a secret! Gaurav-Builds/Gaurav-Builds is a special repository"*).
3. Keep it **Public** and leave *"Add a README file"* **unchecked** (you already have one here).
4. Click **Create repository**.

## 2. Push these files

From `d:\Github_Look`:

```powershell
git init
git branch -M main
git add -A
git commit -m "feat: custom GitHub profile README and SVG assets"
git remote add origin https://github.com/Gaurav-Builds/Gaurav-Builds.git
git push -u origin main
```

## 3. Enable GitHub Actions write permissions

In your `Gaurav-Builds/Gaurav-Builds` repo on GitHub:
**Settings** → **Actions** → **General** → **Workflow permissions** → select **Read and write permissions** → **Save**.

Without this, the **Charts and cards** and **Snake** workflows cannot push updated SVGs.

## 4. Add the `METRICS_TOKEN` secret

`lowlighter/metrics` (for the 3D isometric calendar, language breakdown, and achievements) and the contribution/streak tiles on `card-stats` need a classic Personal Access Token:

1. Open https://github.com/settings/tokens → **Generate new token (classic)**
2. Check scopes: **`read:user`** (also check **`repo`** if you want private contributions counted)
3. Copy the token
4. Go to `Gaurav-Builds/Gaurav-Builds` → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**
5. Name it **`METRICS_TOKEN`**, paste the token, and save.

## 5. Run the 3 workflows once

Open the **Actions** tab in your repo and click **Run workflow** on each:

| Workflow | Produces | Target |
|---|---|---|
| **Metrics** | 3D isometric calendar, languages bar, achievements | `assets/metrics.*.svg` on `main` |
| **Snake** | Dark + light contribution snake | `output` branch |
| **Charts and cards** | Skill radar, language radar, 6-tile stats card, 4 repo cards | `assets/radar*.svg`, `assets/card-*.svg` on `main` |

After the first run, they refresh automatically on schedule (metrics every 6h, snake every 12h, charts/cards daily).

---

## Re-generating assets locally

- **Portrait (colour dot matrix with scan-in reveal):**
  ```powershell
  python scripts\dotify.py assets\portrait-source.png -o assets\portrait --cols 100 --equalize --detail 0.5 --color --reveal
  ```
- **Portrait (green monochrome variant):**
  ```powershell
  python scripts\dotify.py assets\portrait-source.png -o assets\portrait --cols 88 --equalize --detail 0.5 --animate
  ```
- **Skill radar (after editing `assets/skills.json`):**
  ```powershell
  python scripts\radar.py --data assets\skills.json -o assets\radar
  ```
- **Language radar & cards:**
  ```powershell
  python scripts\radar.py --github Gaurav-Builds -o assets\radar-langs --limit 7 --values --curve 0.25 --exclude "shell,makefile,dockerfile,batchfile,procfile"
  python scripts\cards.py --user Gaurav-Builds --projects assets\projects.json --out assets
  ```
