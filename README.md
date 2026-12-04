# Rally With Us

Helping service members and veterans affected by harassment, sexual harassment, or assault **take back their power and find small victories on the road to healing.**

A plain HTML/CSS/JS site — no build step. Hosted free on GitHub Pages.

## Pages
| File | What it is |
|---|---|
| `index.html` | Home — mission, how it works, quick facts |
| `resources.html` | Searchable directory (filter by state + type of help) |
| `survey.html` | Anonymous survey (no name or email) + optional DEOCS-style climate step + separate opt-in |
| `results.html` | Survey results in plain-language ring charts and bars |
| `providers.html` | Application for lawyers / clinicians / practitioners |
| `stories.html` | Stories — coming soon, with sharing guidelines and career-risk notice |
| `petition.html` | Policy petition — coming soon |
| `about.html` | Name meaning, what we do / don't do, team roles |
| `options.html` | Know your options — reporting paths, retaliation, legal help, confidentiality limits |
| `commitments.html` | Independence, neutral listings, privacy by design, growth phases |
| `privacy.html` / `terms.html` | Privacy Policy and Terms of Use |

## How to edit
- **Add a directory listing:** open `data/resources.js` and copy one `{ ... }` block. Verify every detail before publishing.
- **Site name, email, form connections:** top of `assets/main.js` (`SITE` settings).
- **Colors and fonts:** top of `assets/style.css`.

## Updating survey results
1. Export survey responses as CSV from your form service.
2. Run `python3 tools/make_stats.py path/to/export.csv` — this rewrites `data/stats.js`.
3. Commit and push. Results only appear once 25+ people have answered (to help protect privacy). Until then `data/stats.js` holds clearly-labeled SAMPLE numbers.

## Turning the forms on
Forms run in *preview mode* until connected (nothing is sent). To collect responses:
1. Create a free account at [formspree.io](https://formspree.io) and make three forms: survey, provider, newsletter.
2. In each form's settings, turn off IP address collection to protect respondents' anonymity.
3. Paste each form URL into `SITE.forms` in `assets/main.js`.

## Connecting rallywithus.org (IONOS)
Do these in order — setting the custom domain in GitHub before DNS points to it will temporarily break the site.
1. In IONOS → Domains & SSL → rallywithus.org → DNS, add:
   - `A` records for `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` for `www` → `dididumdidido.github.io`
   - Remove any default IONOS `A`/`AAAA` records for `@` that point elsewhere.
2. Wait for DNS to update (minutes to a few hours).
3. GitHub repo → Settings → Pages → Custom domain → `rallywithus.org` → Save. This creates the `CNAME` file.
4. Once the DNS check passes, tick **Enforce HTTPS**.

## Publishing on GitHub Pages
Repo → **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main` / `(root)` → Save. The site appears at `https://<username>.github.io/<repo-name>/` within a minute or two.

## Strategy: resource-first launch
Phase 1 (now): privacy-first, self-service resource center. Phase 2: trained civilian resource navigator, only after demand, funding, safety procedures, and oversight exist. Phase 3: independent advocacy if need and funding justify it.

Ground rules: fully independent of DoD (no DoD funding or control); no pay-to-rank listings; never promise absolute anonymity, privilege, or confidentiality; forms are never used to collect incident reports or evidence; quick exit on every page.

## Before going public
- [ ] Team review of copy, mission, and name
- [ ] Verify every directory listing
- [ ] Policy/legal check (Amanda) on nonprofit constraints and what can be said publicly
- [ ] Connect forms and a privacy-respecting inbox
- [ ] Add logo
- [ ] Qualified counsel reviews legal content, confidentiality statements, privacy practices, and mandatory-reporting disclaimers
- [ ] Security/privacy review of forms and hosting
- [ ] Verify each directory listing and fill in its `reviewed` date
- [ ] Interview advocates, military-experienced attorneys, and licensed therapists to validate the unmet need
- [ ] Decide structure: 501(c)(3) vs. fiscal sponsorship
