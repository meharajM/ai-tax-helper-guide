# AI Tax Helper Product Guide

Static tutorial page for prospective CA/CS users and moderated UX-feedback sessions. It maps every current implementation-grounded flow in `docs/app-behavior.md`, including new-client and existing-client end-to-end ITR/GST combinations, advanced Client Detail review panels, operational controls, and their intentional no-submit/no-send boundaries.

Public site: <https://meharajm.github.io/ai-tax-helper-guide/> (published from the dedicated public `ai-tax-helper-guide` repository).

Open `index.html` directly, or serve this folder as a static site:

```sh
python3 -m http.server 4173 --directory docs/qa/app-guide
```

The page uses only relative assets and has no build step or backend. Screenshots are synthetic and contain no real client data. They are representative states, not an assertion that every action is automated or ready for production portal use. The feedback worksheet copies a structured note to the clipboard; it does not transmit feedback anywhere.

For a repository fork, update the canonical URL, Open Graph URLs, `robots.txt`, and `sitemap.xml` in `index.html` and the adjacent static files before publishing.
