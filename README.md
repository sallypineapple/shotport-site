# shotport.app site

Plain HTML (English at `/`, Korean at `/ko/`). Pages: home, `/privacy/`, `/support/`.

Publish with GitHub Pages:
1. Create a public repo (e.g. `shotport-site`) and put the contents of this folder at its root (`CNAME`, `.nojekyll`, `index.html`, …).
2. Repo Settings › Pages › deploy from the `main` branch, root.
3. At the domain registrar add DNS records for `shotport.app`:
   - four `A` records: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - optional `CNAME` for `www` → `<github-user>.github.io`
4. In Pages settings enter the custom domain `shotport.app` and tick “Enforce HTTPS” once it is available.
5. For `support@shotport.app`, turn on email forwarding at the registrar (or an email host) and forward to your own address.

The privacy policy must match what the app does. Update it before any change that sends data.
