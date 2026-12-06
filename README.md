# blueelementstore.com → blueelementdominica.com

Blue Element's site moved to **blueelementdominica.com** on 6 Dec 2026 (Harry). This repo holds the old
domain and sends every path to the same path on the new one: `index.html` and `404.html` run
`location.replace(new + pathname + search + hash)`, and a meta refresh to the home page covers visitors without JS.
GitHub Pages can't send a real 301, so this is the redirect.

Keep **blueelementstore.com renewed at Namecheap** (expires 25 Jun 2027). It's printed on the QR cards and is in
emails, PDFs and Instagram posts already sent. DNS stays as it was: apex A → 185.199.108–111.153, `www` CNAME →
deepfieldstudios.github.io.

Site repo: deepfieldstudios/blue-element. Handover: Deep Field/03_Clients/2026-BlueElement/HANDOVER.md.
