# Credence Group LLC — Corporate Profile 2027

Static website. No build step.

## Files
- `index.html` — the full profile. Images, fonts and styles are embedded in this one file.
- `camp-map.html` — the interactive camp map. `index.html` no longer uses it, but it still works on its own.
- `Credence-Group-Profile-2027.pdf` — the A4 profile. The "Profile PDF" button links to this exact filename.
- `Credence-Group-Profile-2026.pdf` — a copy of the 2027 PDF, kept so that old links still work.

## Publish with GitHub Pages
1. Create a new repository and upload all files in this folder to the root.
2. Go to **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main`, folder `/ (root)` → Save.
3. The site goes live at `https://<your-username>.github.io/<repo-name>/` within a minute or two.

## Use your own domain (e.g. profile.credence-group.ae)
1. In **Settings → Pages → Custom domain**, enter `profile.credence-group.ae` and save. GitHub creates a `CNAME` file.
2. At your domain provider, add a DNS record:
   - Type `CNAME`, Name `profile`, Value `<your-username>.github.io`
3. Once DNS updates, tick **Enforce HTTPS**.

## Updating
Replace `index.html` with a new export and commit. Changes go live automatically.
