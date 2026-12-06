<h1 align="center">Rejee</h1>

<p align="center">
  <b>The between-session diary for therapy.</b><br>
  An Australian startup giving psychologists a faster, safer way to prepare for each session.
</p>

<p align="center">
  🏆 <b>Best Project, Medical &amp; Healthcare</b> · Monash University, 2026
</p>

<p align="center">
  <a href="https://rejee.com.au"><b>Live site</b></a> ·
  <a href="https://vlucaschen.github.io/Rejee/video/rejee-demo.mp4"><b>Demo video (98 s)</b></a> ·
  <a href="#privacy-by-design"><b>Privacy</b></a> ·
  <a href="docs/ARCHITECTURE.md"><b>Architecture</b></a> ·
  <a href="docs/EVALUATION.md"><b>Evaluation</b></a>
</p>

<p align="center">
  <img alt="PHP 8.4" src="https://img.shields.io/badge/PHP-8.4-777BB4?logo=php&logoColor=white">
  <img alt="CakePHP 5" src="https://img.shields.io/badge/CakePHP-5.4-D33C43?logo=cakephp&logoColor=white">
  <img alt="MySQL 8" src="https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white">
  <img alt="Stripe Billing" src="https://img.shields.io/badge/Stripe-Billing-635BFF?logo=stripe&logoColor=white">
  <img alt="Anthropic Claude API" src="https://img.shields.io/badge/Claude-Citations%20API-D97757">
  <img alt="Tested with PHPUnit on MySQL 8" src="https://img.shields.io/badge/tested%20with-PHPUnit%20%7C%20MySQL%208-lightgrey">
</p>

<p align="center">
  <img src="images/landing.png" width="85%" alt="Rejee home page: a digital diary made for patients and psychologists">
</p>

Rejee is an early-stage Australian startup in mental health. Its product is live at [rejee.com.au](https://rejee.com.au).

**The problem.** Between sessions, a therapy client forgets how the fortnight actually went, and a psychologist has fifty
minutes to find out. Notes on paper or in a phone are scattered, and the psychologist rarely sees them before the session starts.

**The product.** Rejee gives the client a private place to write, shared with one psychologist and only with their consent.
Before the next session the psychologist sees *when* and *how often* the client wrote, reads the entries, and can prepare an AI
summary of the period. Where the model ties a statement to an entry, the point ends with that entry's date, and opening it shows the
entry with the cited words marked. Not every point carries a citation, and a citation backs the sentence it is attached to rather than
the whole paragraph, so the summary is a guide to the entries, not a replacement for reading them.

**The business.** Psychologists pay a monthly or annual subscription, in three tiers. Clients never pay.

## Highlights

- **Live and recognised.** In production at [rejee.com.au](https://rejee.com.au), and named Best Project, Medical &amp; Healthcare
  at Monash University in 2026.
- **My role.** Built by a six-person Monash team for the founder. I owned the AI summaries, Stripe billing and the psychologist side
  of the product, and took the app through go-live.
- **Cited AI summaries** on the Anthropic Citations API: where the model ties a statement to an entry, the link to the exact
  words comes from the API's own citations rather than model-written references, and an uncited opening or closing paragraph
  is trimmed before the summary is saved. About half of summary paragraphs carry a citation.
- **Privacy enforced on the server:** consent-first sharing, opt-in AI and TOTP two-factor sign-in for psychologists and admins,
  with 200 tests running against MySQL in CI.
- **Evaluated on the real model.** An evaluation harness runs the summariser over 13 invented diaries, 5 of them
  prompt-injection attempts. Final run: 26/26 passed, 0/10 planted instructions followed, and all 48 citations were
  exactly where the API reported them. It also found two defects, fixed with unit tests and passed to the product owner.
  Added after handover.
  See [docs/EVALUATION.md](docs/EVALUATION.md).

<p align="center">
  <a href="https://vlucaschen.github.io/Rejee/video/rejee-demo.mp4"><img src="images/demo-summary.gif" width="85%" alt="Preparing for a session: the client's writing pattern, then the AI summary with its points citing their entries"></a><br>
  <sub>Click the animation to watch the full 98-second walkthrough.</sub>
</p>

> **A reading aid, not a clinical tool.** Rejee summarises what a client chose to write. It does not diagnose, score or
> assess the client, and it does not suggest treatment.

## My role

Rejee was built by a team of six for its founder. The parts I owned end to end:

- **AI summaries with citations.** The summary pipeline on the Claude Citations API, the prompt, the checks on what comes back,
  and the views that open a point onto its source entry, plus an evaluation harness that tests them on the real model.
  See [Summary pipeline](docs/ARCHITECTURE.md#summary-pipeline) and [Evaluation](docs/EVALUATION.md).
- **Stripe billing.** Checkout, the customer portal, signature-verified webhooks, plan gating, and reconciliation for when the
  app and Stripe disagree.
- **The psychologist side.** The caseload, each client's writing pattern and session record, the session sheet and notes.
- **Deployment and go-live.** Deployed the app to two environments, the university's server and the client's production
  hosting on VentraIP (cPanel), and took it live at rejee.com.au. Traced a production email failure to a configuration bug and a missing PHP
  extension, and set up mail authentication (SPF, DKIM, DMARC).

The rest of the team built the client diary, invitations and consent, the admin console, the content pages and the visual design.

## Screens

<p align="center">
  <img src="images/ai-summary.png" width="85%" alt="AI summary of a client's fortnight, its points citing the dates of their source entries, with focus areas below">
</p>
<p align="center">
  <img src="images/citation-highlight.png" width="85%" alt="A summary point opened onto its source entry, with the cited words highlighted in the client's original text">
</p>
<p align="center">
  <img src="images/writing-pattern.png" width="42%" alt="Psychologist view of one client: sessions and writing pattern across a period">
  <img src="images/client-diary.png" width="42%" alt="The client's diary as a timeline of entries">
</p>
<p align="center">
  <img src="images/caseload.png" width="42%" alt="Psychologist caseload: every client and the state of their account">
  <img src="images/diary-editor.png" width="42%" alt="Writing an entry in the rich-text diary editor">
</p>
<p align="center"><sub>Screenshots are from a local copy running a demo seed. The diary text is invented.</sub></p>

## Privacy by design

A therapy diary is health information, which Australian law treats as sensitive. Rejee was designed so that the client stays
in control of it. The rules below are enforced on the server, and the access rules are covered by automated tests.

> These controls are implemented in Rejee's private source repository, so a reader of this repository cannot check them in code.
> [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) names the classes and tests involved, and the privacy policy on [rejee.com.au](https://rejee.com.au)
> states what is promised to users.

| | What Rejee does |
|---|---|
| **Australian privacy law** | The privacy policy is written against the Australian Privacy Principles (Privacy Act 1988) and the Health Records Act 2001 (Vic), and it discloses that some service providers are located outside Australia. |
| **Consent before sharing** | A diary is shared with one psychologist, only after the client agrees. The client can stop sharing at any time, and their privacy page always says who can read their diary right now. |
| **A fresh start when changing psychologist** | When a client accepts a new psychologist's invitation, they choose whether that psychologist sees their earlier entries or only what they write from that day on. |
| **AI is a separate, opt-in consent** | Entries are never sent to the AI service unless the client has agreed, and the check sits in the model layer so no screen can skip it. A summary is made only when their psychologist asks for one, and it sends the text of the chosen entries to the AI service exactly as the client wrote it. The client can withdraw consent at any time, which stops new summaries. Rejee's privacy page commits that entries are not used to train AI. |
| **Least privilege** | A psychologist can only reach their own clients, and only the entries those clients have shared. Admins approve practitioners and edit public pages, but cannot read any diary. |
| **No automated decisions** | The AI does not diagnose, score or make decisions about care. The summary is a reading aid for the psychologist, and its cited points link back to the entries they came from. |
| **Account name kept out of the request** | Rejee does not add the client's account name to what it sends the AI service. The model refers to "the client", and Rejee puts the name back in on its own server after the response arrives. This is not de-identification: Rejee does not detect or remove names, places or other details the client chooses to write inside an entry, so those can be sent along with the entry text. |
| **Account security** | Psychologists and admins must sign in with an authenticator app (TOTP). Passwords are hashed, password-reset and invitation tokens are stored only as SHA-256 hashes, two-factor secrets are encrypted at rest, and deactivating an account ends its open sessions immediately. |
| **Hardened web layer** | A strict Content Security Policy, host-header validation, CSRF protection and Cloudflare Turnstile on public forms. Secrets are kept out of the repository. |

## Features

- **Cited AI summaries.** Any period of diary entries becomes a short summary built on the Anthropic Citations API. Points
  the model ties to an entry link to it, with the cited words highlighted inside the entry. A separate list of focus
  areas suggests what to ask about, and each can be added to the session sheet or turned into a note.
- **Writing pattern.** For each client and period, the psychologist sees which days the client wrote, with the session marked,
  plus the number of entries, the longest gap and how often they wrote after midnight.
- **Session sheet and private notes.** Collect what to raise in a session, and attach notes to a summary or to a single point.
- **Client diary.** A rich-text editor with autosave, an entry timeline, and consent controls: stop sharing, or
  withdraw consent to AI summaries, whenever they like. Entries from a client who has not consented are never sent to the model.
- **Invitations and onboarding.** Psychologists invite clients by single-use link. Psychologists apply with an AHPRA
  registration number and are approved by an admin before they can invite anyone.
- **Billing.** Stripe Checkout, the customer portal and webhooks, three plans with monthly and annual prices, and plan gating
  in the app.
- **Admin console.** Approve or revoke practitioners and edit the public pages. Admins cannot read diary content.
- **Privacy and security.** Consent-first sharing, opt-in AI, two-factor sign-in and server-side isolation. See
  [Privacy by design](#privacy-by-design).

| Role | What they can do |
|---|---|
| **Client** | Accept an invitation, write and edit entries, consent to sharing and, separately, to AI summaries; withdraw either. |
| **Psychologist** | Invite clients, record sessions, view writing patterns, prepare summaries, keep notes, subscribe. |
| **Admin** | Approve practitioners and edit public content. No access to diary text. |

## How it works

```mermaid
flowchart TB
    Client(["Client<br/>(browser)"])
    Psych(["Psychologist<br/>(browser)"])

    subgraph App["Rejee: CakePHP 5 on PHP 8.4"]
        direction TB
        Web["Controllers and templates<br/>role checks, CSP, 2FA"]
        Sum["Summariser<br/>one document per entry"]
        Check["Citation reader<br/>maps spans to entries,<br/>trims uncited edges"]
        Web --> Sum --> Check --> Web
    end

    DB[("MySQL 8<br/>users, journals, summaries,<br/>notes, sessions")]
    Claude["Anthropic<br/>Citations API"]
    Stripe["Stripe<br/>Checkout, Portal, Webhooks"]
    TS["Cloudflare<br/>Turnstile"]

    Client -- "writes entries" --> Web
    Psych -- "prepares summary,<br/>opens a cited entry" --> Web
    Web <--> DB
    Sum -- "entries as cited documents" --> Claude
    Claude -- "text with citation spans" --> Check
    Web <--> Stripe
    Web --- TS
```

1. The psychologist picks a client and a period. The controller confirms the client is theirs and clamps the period to what the
   client shares. `SummariesTable` then checks the client's AI consent and loads only their entries for that period.
2. Each entry is sent to Claude as its own document with citations switched on. The API returns the model's text together with
   the document and character span behind each statement.
3. Citation spans are mapped back to journal entries and stored with the summary. Paragraphs at either end of the summary
   that carry no citation are removed, and when a response is cut off at the token limit, its unfinished last paragraph is dropped.
4. In the browser, a cited point opens onto the original entry with the cited words marked.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the data model, the summary pipeline, billing and the security model.

## Engineering decisions

- **Citations come from the API, not from the model's account of itself.** Asking a model to name its sources in prose
  produces references that look right and are sometimes invented. Sending each entry as a separate cited document makes the
  mapping mechanical.
- **Tests run on MySQL, not SQLite.** The schema uses MySQL-only features, so CI starts a MySQL 8 service container. The suite
  has 200 tests across 32 files, with dedicated tests for the privacy boundaries: client entry isolation, practitioner
  caseload isolation, the admin boundary, single-use invitations, session revocation and secret storage. Stripe tests run only when a test key
  is present. These tests and their CI run in the private source repository, not in this one; the latest run is shown below.
- **Billing state is reconciled, not trusted.** The app and Stripe can disagree, for example after returning from the customer
  portal or when a stored customer no longer exists. Subscription state is refreshed on return, and a stale customer id is
  detected and recovered instead of locking the practitioner out.
- **One source of truth for the sender address.** CakePHP merges configuration arrays by key, so a site-specific `From` address
  was added to the default rather than replacing it. The default now lives in one class applied after configuration loads, with
  a test for each override case.
- **Double-submit safe.** A summary is locked while it is being prepared, so a second click cannot start, or pay for, a second run.
- **A portable seed.** `schema.sql` imports through the MySQL command line or phpMyAdmin, on MySQL 8 and MariaDB.

<p align="center">
  <img src="images/ci-run.png" width="70%" alt="GitHub Actions log of the latest test run: all steps passed, 200 tests and 467 assertions OK, 7 skipped">
  <br><sub>Latest CI run of the private source repository, as shown on GitHub Actions. The 7 skipped tests need a Stripe test key.</sub>
</p>

## Tech stack

| Layer | Choice |
|---|---|
| Backend | PHP 8.4, CakePHP 5.4 |
| Database | MySQL 8 (MariaDB compatible) |
| Frontend | Server-rendered templates, Bootstrap 5.3, Quill 2 editor, plain JavaScript |
| AI | Anthropic Claude API with citations |
| Payments | Stripe Billing: Checkout, customer portal, webhooks |
| Security | TOTP two-factor, CSRF protection, Content Security Policy, Cloudflare Turnstile |
| Quality | PHPUnit against MySQL 8, run on every push by GitHub Actions |
| Hosting | VentraIP (cPanel) in production, with environment-specific configuration kept out of the code |

## Status and limitations

- Rejee is in production. Accounts are by invitation or admin approval, so the live site shows the public pages only. The demo video and
  screenshots above show the signed-in product.
- This repository holds the project overview, documentation and demo media. The source code, and the test suite and CI described here, are in a private repository, so they cannot be re-run from this one.
- Entry text is sent to the AI service as written. There is no automatic removal of names or other identifying details a client writes, which is why AI summaries are opt-in and can be withdrawn.
- Summaries are a reading aid. They are not validated as a clinical instrument and are not a substitute for reading the diary.
- The privacy controls above are built and tested in the product. They have not yet been through an independent privacy or security audit.

## Contact

**Lucas Huang** · [github.com/VLucasChen](https://github.com/VLucasChen) · [linkedin.com/in/lucasvchen](https://www.linkedin.com/in/lucasvchen)
