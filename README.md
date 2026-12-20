# AI TaxBench Product Guide

Product introduction and screenshot-led user-flow guide for Indian CA/CS practice teams. AI TaxBench is the public product name; older prototype screens still say AI Tax Helper. The home page explains the problem and workbench, and each linked page follows one user goal through review or manual portal handoff.

Public site: <https://meharajm.github.io/ai-tax-helper-guide/> (published from this repository).

## Flow pages

- First run and orientation
- New client — Income Tax (Evidence → Extract → Shape)
- New client — GST
- Combined and recurring work
- HUF, evidence, and client detail
- Filing review and dry run
- Portal handoff and security
- Close, reopen, and recovery

The flow matrix on the home page maps journeys to the guide's original Electron scenario IDs. The screenshot library was captured or synthesized for the earlier guide; it is representative and is not evidence of a current live run. No screenshot contains real client data.

The guide includes one narrated product overview and eight captioned feature walkthroughs under `videos/`. They use fictional screen examples and a synthetic Indian English voice. The HTML5 players work on GitHub Pages without an external account or tracking script; the downloadable MP4 and caption files are public.

Open `index.html` directly, or serve this folder as a static site:

```sh
python3 -m http.server 4173
```

The site uses only relative assets and has no build step or backend. Screenshots are representative implementation states, not a promise that every action is automated or ready for production portal use. Official login, upload, payment, OTP/CAPTCHA, submission, and e-verification remain CA-controlled outside the app.

The product story was reviewed against product and app-behavior documents on 20 Dec 2026. For a repository fork, update the canonical URL, Open Graph URLs, `robots.txt`, and `sitemap.xml` before publishing.
