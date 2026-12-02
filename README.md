# Kuto — support & privacy site

Static site for GitHub Pages (no build step, no JavaScript).

| File | Purpose | URL after publishing |
|---|---|---|
| `index.html` | Support page (EN + TR): intro, contact, FAQ | https://umutdonmez8.github.io/kuto/ |
| `privacy.html` | Privacy policy (EN + TR) | https://umutdonmez8.github.io/kuto/privacy.html |
| `style.css` | Shared styles (cream / navy / orange #FF8A1F, Nunito) | |
| `assets/logo.png`, `assets/icon.png` | Copied from the game's `art/` folder | |
| `.nojekyll` | Tells GitHub Pages to serve files as-is | |

Turkish sections are reachable with `#tr` (e.g. `privacy.html#tr`).

## Publish

Run from this folder (`store/site`). Requires the GitHub CLI (`brew install gh`, then `gh auth login`).

```sh
cd store/site
git init -b main
git add .
git commit -m "Kuto support and privacy site"
gh repo create umutdonmez8/kuto --public --source=. --remote=origin --push
```

Then enable Pages: GitHub → repo **kuto** → **Settings** → **Pages** → *Build and deployment* → Source: **Deploy from a branch**, Branch: **main**, folder **/ (root)** → **Save**. (Or from the CLI: `gh api repos/umutdonmez8/kuto/pages -X POST -f "source[branch]=main" -f "source[path]=/"`.)

After 1–2 minutes the site is live. Open both URLs above on a phone to check them, then use them in the stores:

- App Store Connect: **Support URL** = `https://umutdonmez8.github.io/kuto/`, **Privacy Policy URL** = `https://umutdonmez8.github.io/kuto/privacy.html`
- Google Play Console: **Store settings → Privacy policy** = the privacy URL; **Website** = the support URL.

## Updating

Edit the HTML, then `git commit -am "Update" && git push`. If the policy changes, update the effective date in both language sections of `privacy.html`.

Unknown paths show GitHub's default 404 page; no custom 404 is needed.
