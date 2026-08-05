# logisticore-legal

Public legal and support pages for **LogistiCore** by **Ethem Sincar**, published via GitHub Pages.

## Live URLs

After GitHub Pages is enabled on `main` / `/ (root)`:

| Page | URL |
|------|-----|
| Home | https://hansaglam.github.io/logisticore-legal/ |
| Privacy Policy | https://hansaglam.github.io/logisticore-legal/privacy-policy/ |
| Privacy Choices | https://hansaglam.github.io/logisticore-legal/privacy-choices/ |
| Account Deletion | https://hansaglam.github.io/logisticore-legal/account-deletion/ |
| Support | https://hansaglam.github.io/logisticore-legal/support/ |

Support email: **ethemsincarbusiness@gmail.com**

## GitHub Pages setup

1. Ensure this repository is **public**: `hansaglam/logisticore-legal`
2. Files must be at the **repository root** (this folder’s contents)
3. Push to the `main` branch
4. GitHub → **Settings** → **Pages**
5. **Source:** Deploy from a branch
6. **Branch:** `main` · **Folder:** `/ (root)`
7. Click **Save**

Pages may take a few minutes to publish after the first deploy.

## Validation

From the main LogistiCore repo (optional):

```bash
npx tsx scripts/legal-pages-validation-test.ts
```

## Store listing links

- **Google Play / App Store / AdMob privacy URL:** `/privacy-policy/`
- **Account deletion URL (Play):** `/account-deletion/`
- **Privacy choices URL (App Store, optional):** `/privacy-choices/`

## Technical notes

- Static HTML + CSS only (no build step)
- `.nojekyll` disables Jekyll processing
- Relative links for GitHub Pages project-site compatibility (`/logisticore-legal/` base path)
