# thethumbsupguy.github.io

Jacob Ross's portfolio, served at www.jacobdross.com (`CNAME`; the apex redirects there): one static page, `index.html` (Tailwind from the CDN), plus old demos (`space-station-run.html`, `games/`). No build step.

## Deploy

`.github/workflows/pages.yml` uploads the whole repo to GitHub Pages on every push to `main`, with no Jekyll and no exclude list. Every committed file except `.git/`, `.github/`, `CLAUDE.md` and `.claude/` is served (the workflow deletes those two before upload), so a `docs/` file would be a public page too. It runs on push to `main` and by hand (`workflow_dispatch`); a PR gets no checks.

## Project memory

Durable facts about this repo (copy conventions, wording limits, decisions) go in this file, by PR, not in auto-memory: auto-memory stays on one machine and never reaches cloud sessions. The site doesn't serve this file, but the repo is public on GitHub, so anything said in confidence stays out.

## Copy conventions

The site, LinkedIn and the résumé tell one story; change them together.

- **Title:** the header and meta description say "Senior Software Engineer", the same string as the LinkedIn headline and the résumé title.
- **Detail lives on the résumé.** Older roles (Intel, AngelVision, Darkwater) stay a line or two here.
- **Contract periods** keep the line under the title exactly as it reads: Intel "Contract"; Nike "Contract Jan 2016 – Mar 2017, full-time after. Remote since Mar 2020."
- **Style:** no em-dashes (Jacob: "That's not how I write"); use commas, colons or periods. En-dashes in date ranges are fine. Name standard tech (AWS, Node.js, Jenkins); generalize proprietary architecture and internal tooling, and don't tie systems to specific shipped features. Okta is named by Jacob's ruling (the Nike entry and the Integrations row) and stays at SSO over OIDC/OAuth2 as written; other internal vendors stay generalized. Impact metrics are welcome when they expose nothing proprietary ("7-week release cycle to under 60 seconds"); no revenue, traffic or internal-architecture numbers.
- **Claims stay at the published wording.** Reuse the sentences already on the site rather than rewording them, and check with Jacob before making a verb stronger. New claims or new copy about a role go to Jacob first.
- **LinkedIn:** dash bullets (-), not •, and no skill or tech tag line at the end of a role.

## Job search

- **Grade:** when Jacob says "grade", the posting is on his clipboard (`powershell.exe Get-Clipboard -Raw` from WSL; in a cloud session, ask him to paste it). Grade it Strong / Moderate / Skip against the skills below: a hard requirement that isn't listed is a gap. Level, location and pay preferences are his LinkedIn job preferences, which only he reads; ask when one decides the grade. Keep nothing: no saved posting, no grade log.
- **LinkedIn stays human-only:** no scripts, internal APIs or bulk reads against his logged-in session (its User Agreement §8.2 forbids them).

### Claimable skills

- **Languages:** TypeScript, JavaScript, Groovy, PHP
- **Frameworks:** Node.js, Next.js, React, React Native, Expo, Vue.js, Laravel
- **Frontend (mostly earlier years):** HTML, CSS, responsive design, accessibility, style guides and pattern libraries, design to markup, D3.js
- **AWS:** Lambda, ECS, ALB, S3, DynamoDB, SNS, SQS, API Gateway, CloudFront, CloudFormation
- **Databases:** MySQL, PostgreSQL, DynamoDB, Supabase
- **CI/CD:** Jenkins, GitHub Actions, a shared pipeline for 10+ teams
- **AI development:** Claude Code, spec-driven multi-agent workflows with lint, typecheck and test gates
- **Payments:** Stripe Terminal (Tap to Pay), Connect, Checkout, Billing, webhooks
- **Identity:** Okta SSO (OIDC/OAuth2), group and scope-based access
- **SDKs:** a Node/TypeScript client SDK (built); a Next.js wrapper SDK (contributed to)
- **Integrations:** REST APIs (Stripe, PayPal), Shake, Intercom, Slack alerting
