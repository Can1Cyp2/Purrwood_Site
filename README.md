# Purrwood site

The pages the [Purrwood](https://github.com/Can1Cyp2/Purrwood) app links to, served by
GitHub Pages at https://can1cyp2.github.io/Purrwood_Site/.

| Page | Purpose |
|---|---|
| `index.html` | Front page |
| `help.html` | Help and support; the support URL for the store listings |
| `privacy.html` | Privacy policy (including the ads, crash reports and the services involved); linked from Settings, the sign-up screen and the store listings. Keep it in step with the app: a new SDK or new data collected must be added here before release |
| `delete-account.html` | How to ask for account deletion without the app; the account deletion URL for Google Play. Keep it in step with the policy |
| `auth.html` | Where account emails point. Codes are entered in the app; this page only says so, and drops anything after `#` in its address at once |

Plain HTML and CSS with a strict content security policy: no cookies, no analytics, no
external requests. `.nojekyll` makes Pages serve the files as they are.

To publish: **Settings → Pages → Build and deployment → Source: Deploy from a branch →
`main` / `/ (root)`**.
