# bloomfy-site

Source for https://bloomfy.space, served by GitHub Pages from `main` / root.

- `CNAME` pins the custom domain.
- `.nojekyll` serves the files as-is (no Jekyll processing).
- `404.html` is the Pages not-found page.
- All asset links are relative so the site renders both at https://bloomfy-space.github.io/bloomfy-site/ and at the apex domain.

DNS (Hostinger): apex `A` -> 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153; `www` `CNAME` -> bloomfy-space.github.io
