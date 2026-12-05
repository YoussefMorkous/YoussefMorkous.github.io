# Youssef Morkous · Portfolio

A static site with no build step. Upload the whole folder (`index.html`, `images/` and `tools/`) to any static host and it works.

- `index.html`: the full site. Project write-ups live in the `const P=[...]` array near the bottom.
- `images/`: every photo, logo and render.
- `tools/leg-lab.html`: the Landing Leg Lab tool embedded on the Ulysses page.

## Option A: GitHub Pages (free)

1. Create a public repository named `<your-github-username>.github.io`.
2. Upload the contents of this folder to the root of the `main` branch.
3. Go to Settings → Pages, set Source to "Deploy from a branch", then choose `main` and `/ (root)`.
4. The site goes live at `https://<your-github-username>.github.io` within a few minutes.

### Custom domain on GitHub Pages

Buy a domain first (for example `youssefmorkous.com` or `.ca`), from a registrar such as Namecheap, Cloudflare or Porkbun. Expect roughly $10–20 a year.

1. **Add the domain on GitHub before you change any DNS.** Go to Settings → Pages → Custom domain, enter it and save. GitHub adds a `CNAME` file to the repository.
2. At your domain registrar, create these records and delete any default "parking" records:
   - `A` records for `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
   - `CNAME` record for `www`, pointing to `<your-github-username>.github.io`.
3. Wait up to 24 hours, then tick **Enforce HTTPS** in Settings → Pages.

Source: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site

## Option B: Netlify (free, drag and drop)

1. Go to app.netlify.com, choose Add new site → Deploy manually, and drag this folder in.
2. Under Domain management, add your custom domain and follow the DNS steps Netlify shows you. HTTPS is automatic.

## After it's live

- Change `og:image` in the `<head>` of `index.html` to the full URL, for example `https://youssefmorkous.com/images/ulysses-v19-built.jpg`. That gives LinkedIn and iMessage a proper preview image.
- Put the link on your resume header, your LinkedIn "Featured" section and your email signature.
