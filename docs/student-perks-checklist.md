# Student Perks Checklist

What student verification unlocks, what to claim and in what order, and
which services get which email address. Pack contents verified against the
official page in December 2026 — partners change offers without notice, so
treat [the pack page](https://education.github.com/pack) as the source of
truth before planning around any single offer.

## The email rule

- The **university email** is reserved for academic verifications only
  (GitHub Education, Azure, JetBrains, Microsoft 365, Figma, Notion).
- Entertainment and shopping signups use the personal email — those
  services never need academic verification.
- One unique password per site (a password manager generates them), 2FA
  on every academic account, and a periodic self-check on
  [Have I Been Pwned](https://haveibeenpwned.com/).

## Claim order (after verification)

| # | Offer | Why this order | Note |
| - | ----- | -------------- | ---- |
| 1 | GitHub Copilot Student | Instant, powers everything else | Unlimited completions + agent mode, free while verified |
| 2 | Azure for Students | Funds the CDR pipeline project | $100 credit/year + 25+ services, no card — activate at [azure.microsoft.com/free/students](https://azure.microsoft.com/free/students), 2FA on |
| 3 | JetBrains All Products Pack | PyCharm Professional for the projects arc | Renewed annually while verified |
| 4 | Free domain | Portfolio corner of the résumé triangle | One-shot redemption — pick a name to keep for years; prefer Name.com (.dev/.app) or .TECH over Namecheap (see vetting) |
| 5 | Heroku + MongoDB | When the January hosting projects start | Heroku: $13/month credit for 24 months, needs a card on file; MongoDB: $50 Atlas credit + free university certification |
| 6 | Learning platforms | Only when there are hours to use them | Frontend Masters 6 mo, Educative 6 mo, DataCamp 3 mo, Boot.dev 3 mo, Scrimba 1 mo — windows are short, do not let them expire idle |
| 7 | 1Password | Anytime | 2 years free — the password habit infrastructure for the email rule above |

Estimated value across a two-year verification: **$1,000+**.

## Vetting matrix

Which services have a disclosed breach history, and what that means for
the email they receive.

### Clean record — academic email fine

- **GitHub** — no customer-account breach on record; the 2022 incident
  was partner-token-level with forced resets
- **JetBrains** — no customer-account breach; TeamCity CVEs affect
  self-hosted servers, not student accounts
- **MongoDB, Notion, Figma, Stripe, Sentry, DataCamp, Educative** — no
  disclosed customer-account breaches
- **1Password** — the 2023 Okta supply-chain probing compromised no user
  data

### Disclosed incidents — use with mitigations

- **Heroku** (April 2022) — OAuth tokens and hashed/salted passwords
  exfiltrated; all passwords force-reset, clean since
  ([incident review](https://www.heroku.com/blog/april-2022-incident-review/)).
  Claim in January with a unique password + 2FA.
- **Microsoft** — corporate-scale incidents (2023, 2024) were
  platform-level; no student-credential dumps. Azure/M365 with MFA is
  worth it for the $100 credit.
- **Spotify** — 2020–21 credential stuffing exposed reused passwords, not
  Spotify's systems. Personal email, never a reused password.
- **Namecheap** — incidents via a payment processor (2019, 2023) exposed
  contact data. Prefer a different registrar for the free domain.

### Fails the bar

- **Canva** — May 2019: 137M accounts (names, emails, bcrypt hashes),
  ~4M cracked passwords later circulated
  ([incident FAQ](https://www.canva.com/help/incident-may24/)).
  Also left the pack in 2026, so nothing is lost by skipping it.

## Application order of operations

1. Add and verify the university email under GitHub account settings,
   then enable 2FA (app-based, not SMS).
2. Apply at [education.github.com](https://education.github.com) — school
   name, field of study, and a clear photo of the student ID with the
   enrollment dates visible. The photo quality is the usual
   approval-maker.
3. Approval takes minutes to days; it runs in the background.
4. On approval, work the claim order above.
5. Run Have I Been Pwned on the addresses actually in use — personally,
   never through a third party.

## Beyond the pack

| Program | Offer | Availability note |
| ------- | ----- | ----------------- |
| Microsoft 365 Education | Word, Excel, PowerPoint free with the university email | Works where the institution has Microsoft enrollment |
| Microsoft certification exams | Academic discount (not free since 2023) after verifying student status in the Learn profile | Available in most countries; excluded for India and China |
| Figma Education | Professional plan free | University email verification |
| Notion Education | Plus plan free | University email verification |
| YouTube Premium Student | Roughly half price + YouTube Music | Available in Kenya; annual re-verification |
| Spotify Premium Student | Roughly half price | Market-dependent — check with the local billing address before signing up |
| UNiDAYS / Student Beans / Prime for Young Adults | Shopping and streaming bundles | Mostly US/UK verification — low value elsewhere |

## Pitfalls

- Domain offers are **single-redemption** — choose the name as if it will
  outlive the degree.
- Learning-platform windows (1–6 months) start at claim time, not at
  first use.
- Heroku requires a card on file and charges for usage above the monthly
  credit — set a budget alert before deploying anything.
- Partners leave the pack without notice: DigitalOcean's credit ended
  July 2026, Canva left in 2026, Copilot Pro became Copilot Student.
  Re-check the pack page before budgeting around an offer.
