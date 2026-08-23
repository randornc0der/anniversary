# Bouquet Anniversary Website

A standalone vanilla HTML/CSS/JavaScript anniversary experience. Click **Begin** to draw the bouquet in three stages, then use **Next** to open the configured destination.

## Configure the destination

Edit `config.json` and replace the example with a complete HTTP(S) URL:

```json
{
  "nextUrl": "https://example.com"
}
```

The Next button stays disabled until this URL loads and validates successfully.

## Run locally

Because the page loads `config.json` with `fetch`, serve the folder over HTTP instead of opening `index.html` directly with `file://`.

With Python installed:

```powershell
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Deploy with GitHub Pages

1. Create an empty repository on GitHub.
2. From this folder, initialize Git and push the project:

```powershell
git init
git add .
git commit -m "Create bouquet anniversary website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, choose **GitHub Actions**.
5. The included workflow deploys the static site whenever `main` is updated.

Update `config.json` before deploying if the Next button should lead somewhere other than the example URL.

The site intentionally forces a white theme. System dark-mode preference is recorded only as a diagnostic data attribute and never changes the visual design.
