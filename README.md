# AI Tax Helper Product Guide

Screenshot-led, end-to-end user-flow guide for CA/CS practice teams. The home page is a flow hub; each linked page follows one user goal from entry to review or the manual portal boundary.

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

The flow matrix on the home page maps the journeys to the packaged Electron scenario IDs. Fresh current-UI captures live under `screenshots/flows/`; older synthetic screenshots remain where they document later states that are difficult to reproduce in one clean run. All screenshots contain no real client data.

Open `index.html` directly, or serve this folder as a static site:

```sh
python3 -m http.server 4173
```

The site uses only relative assets and has no build step or backend. Screenshots are representative implementation states, not a promise that every action is automated or ready for production portal use. Official login, upload, payment, OTP/CAPTCHA, submission, and e-verification remain CA-controlled outside the app.

The guide was last synchronized with the app on 31 Aug 2026. For a repository fork, update the canonical URL, Open Graph URLs, `robots.txt`, and `sitemap.xml` before publishing.
