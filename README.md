# Halo CE Redirect Page

Static redirect page pointing to the active Cloudflare quick tunnel URL created by `host.sh`.

## Setup

Enable **GitHub Pages** for this repository:

1. Open **Settings → Pages**.
2. Set **Source** to **Deploy from a branch**.
3. Select branch **`main`** and folder **`/ (root)`**, then click **Save**.

Whenever `./host.sh` creates a Cloudflare tunnel URL, it automatically updates `target.json` and `config.js` in this repo and pushes to `origin`.
