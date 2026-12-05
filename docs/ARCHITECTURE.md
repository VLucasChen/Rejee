# Rejee architecture

How Rejee is put together, and why. The source is in a private repository, so this document names the classes and tables
involved to make the design checkable.

## Contents

1. [Overview](#overview)
2. [Data model](#data-model)
3. [Summary pipeline](#summary-pipeline)
4. [Billing](#billing)
5. [Security model](#security-model)
6. [Testing](#testing)
7. [Deployment](#deployment)

## Overview

Rejee is a conventional server-rendered CakePHP 5 application on PHP 8.4 and MySQL. There is no single-page front end: pages
are templates with Bootstrap 5.3 and plain JavaScript, and the diary editor is Quill 2. That choice keeps the privacy
boundary in one place, the server, where access is checked before anything is read.

Three roles share one `users` table: **client**, **psychologist** and **admin**. A client exists only because a psychologist
invited them, so there is no public sign-up for clients.

```mermaid
flowchart TB
    subgraph Browser
        B1["Client"]
        B2["Psychologist"]
        B3["Admin"]
    end
    subgraph Rejee["CakePHP 5 application"]
        MW["Middleware<br/>host header, CSRF, Content Security Policy"]
        C["Controllers<br/>Journals, Dashboard, Subscriptions,<br/>Invitations, Applications, Cms"]
        S["App\Summary<br/>Summariser, ClaudeSummariser, StubSummariser"]
        SEC["App\Security<br/>TOTP, two-factor"]
        M["Tables and entities<br/>Users, Journals, Summaries, ..."]
        MW --> C
        C --> S
        C --> SEC
        C --> M
    end
    DB[("MySQL 8")]
    B1 & B2 & B3 --> MW
    M --> DB
```

## Data model

| Table | Holds |
|---|---|
| `users` | All three roles. Role, approval state, AHPRA number, consent timestamps (`consented_at`, `ai_consent_at`, `ai_consent_withdrawn_at`), TOTP secret, and Stripe customer and subscription fields. A client points at their psychologist through `psychologist_id`. |
| `invitations` | How a client gets an account: the psychologist sends a single-use link. |
| `journals` | One diary entry: author, `entry_date`, title, rich-text `content`. |
| `appointments` | Session dates for a client and psychologist pair. Sessions are recorded afterwards, never in the future. |
| `summaries` | One prepared summary of one period: who, which dates, how many entries, and the points as JSON. |
| `summary_notes` | A psychologist's private note on a summary, or on one point of it (`point_ref`). |
| `session_sheets` | One sheet per psychologist and client pair: what to raise next, as JSON. |
| `content_blocks` | Editable copy for the public pages, keyed by page and key. |

Foreign keys cascade on delete, so removing a client removes their entries, summaries and sessions with them. Summary points
are stored as JSON because they are always read and written as a whole, and the shape (text, sources, kind, and an optional opening question for a focus
area) is owned by one class, `SummaryPoint`, which also reads back every older shape the field has stored.

## Summary pipeline

The summary is the feature that carries the product, so it carries the most design.

```mermaid
sequenceDiagram
    participant P as Psychologist
    participant C as DashboardController
    participant T as SummariesTable
    participant S as ClaudeSummariser
    participant A as Anthropic API
    participant DB as MySQL

    P->>C: Prepare summary (client, period)
    C->>C: Confirm the client is theirs, clamp the period to what is shared, lock
    C->>T: prepareFor(client, period, summariser)
    T->>T: Check AI consent, load the client's entries in the period
    T->>S: summarise(overview, entries, period)
    S->>A: one document per entry, citations enabled
    A-->>S: text blocks with citations (entry, character span)
    S->>S: map spans to entries, trim uncited edges
    S-->>T: list of SummaryPoint
    T->>DB: save summary (points as JSON)
    T-->>C: summary
    C-->>P: summary with cited entries
```

**One document per entry.** Each diary entry goes to the model as its own document with citations switched on. The API then
reports which document, and which character range inside it, supports each statement. The alternative, one block of text with a
request to name sources in prose, produces references that look right and are sometimes invented. The privacy page tells the
client that the summary links back to their own words, so the mapping has to come from the API and not from the model.

**Focus areas are the exception, and a narrow one.** A line that reads across several entries has no single span to cite. A
focus area names its entries in its text and the summariser parses them out. That is the model's own account, so it links to an
entry without claiming a sentence inside it, and it is deliberately not allowed for ordinary summary points, where a wrong link
would put words in the client's mouth.

**The prompt asks for paraphrase, not quotation.** Quoting did the job the source links now do: opening a point shows the entry
with the cited words marked. Asking the model for both produced a summary several times longer than the diary it summarised. The
prompt also forbids diagnosis, inference about people or places the entries do not name, and gendered pronouns for the client, and
it treats instructions inside an entry as material to summarise rather than commands.

**Safety content is asked to go first.** If an entry mentions wanting to die, self-harm or not feeling safe, the prompt instructs the
model to lead the summary with it, as a paragraph starting with a `SAFETY:` marker, and to name it as a focus area in the client's own
terms, with no assessment. Spotting it is the model's job and the code does not check that it did, so a practitioner still reads the
entries. Once marked, the code keeps that paragraph first and never trims it.

**Output is checked, not trusted.**
- A paragraph at the start or end of the summary with no citation is removed, because it is either a restatement of its
  neighbours or a claim that came from nowhere. Only the ends are examined, and focus areas and the `SAFETY:`
  paragraph are never trimmed. An evaluation run found this rule deleting the safety paragraph, which the model often leaves uncited.
- A response cut off at the token limit is detected from the API's stop reason, and its unfinished last paragraph is dropped instead of being shown as a finished point.
- Repeated sources within a point are collapsed.

**Scoping is layered, and the summariser never queries.** `DashboardController` confirms the client belongs to the signed-in
psychologist and clamps the requested period to what the client has chosen to share, so a posted date range cannot reach further.
`SummariesTable::prepareFor()` then checks AI consent and loads that client's entries for the period. `ClaudeSummariser` only
receives the entries its caller passes in and never loads any itself, so it cannot widen access by accident. `Summariser` is an interface with two
implementations: `ClaudeSummariser`, and `StubSummariser`, which builds a deterministic summary from writing statistics. The
controller uses the stub when no API key is configured, so development and the test suite never call the network.

**Double submit.** Preparing a summary takes a MySQL named lock for that client and psychologist pair, so a second click or a second tab
cannot start, or pay for, a second model call. MySQL releases the lock itself if the request dies.

**The client's account name is not added to the request.** The model is told to write "the client", and `SummariesTable` replaces that
with the client's first name after the response arrives. The name is not something the client wrote, so Rejee does not send it, and the model
is never given a name to guess a gender from.

This is not de-identification. Each entry's text is sent exactly as written (`$entry->plainText()` as a plain-text document), and Rejee does
not detect or remove names, places or other details the client chooses to write. That is why AI summaries are a separate, opt-in
consent and the client is told that what they wrote is what is sent.

**Consent lives in the model layer.** The consent check is inside `SummariesTable::prepareFor()` rather than in the controller, so a
second caller cannot forget it: nothing else in that class writes a summary, so there is no way to reach the summariser without passing it.

## Billing

Psychologists subscribe through Stripe Billing.

- **Plans.** `App\Model\Plan` is the single register of plans: three tiers (`grow`, `grow_plus`, `ultimate`), each at a monthly
  and an annual price, so six purchasable plans. The pricing page, the subscription page and the user's label all read from it.
  The Stripe price id comes from configuration because it differs per environment while the price does not.
- **Checkout and portal.** A psychologist starts Stripe Checkout from their subscription page and manages the plan in the Stripe
  customer portal.
- **Webhooks.** `SubscriptionsController::webhook` verifies the `Stripe-Signature` before doing anything, because the endpoint is
  public and exempt from CSRF protection. Verification failures return 400, an unconfigured secret returns 500, and a failure while
  applying an event returns 500 so Stripe retries.
- **Reconciliation.** The app's copy of subscription state can lag or disagree with Stripe, for example when a webhook is late or a
  customer returns from the portal. State is refreshed when the user returns, and a stored customer id that Stripe no longer knows
  is detected and recovered instead of locking the practitioner out.
- **Gating.** What a psychologist can do depends on their subscription state, which the app checks on the server.

## Security model

Diary entries are the most sensitive data in the system, so the controls are layered.

- **Isolation is enforced on the server.** A client can read only their own entries. A psychologist can reach only clients
  assigned to them. An admin can approve practitioners and edit public pages but cannot read diary content. Each rule has its own
  test (see [Testing](#testing)).
- **Built against Australian privacy law.** The privacy policy follows the Australian Privacy Principles (Privacy Act 1988) and the Health Records Act 2001 (Vic), and discloses overseas service providers. Diary entries are treated as health information.
- **Consent is explicit and separate.** Sharing with a psychologist (`consented_at`) and AI summaries (`ai_consent_at`) are
  independent. Withdrawing sharing ends the psychologist's access, and withdrawing AI consent stops new summaries while keeping
  ones already made, as the client's privacy page explains. A client who has not consented is never sent to the model.
- **Two-factor sign-in.** Psychologists and admins must use a TOTP authenticator app (`App\Security\TotpService`,
  `TwoFactorService`).
- **Practitioner approval.** A psychologist applies with an AHPRA registration number and cannot invite anyone until an admin
  approves them.
- **Single-use invitations.** An invitation link works once.
- **Session revocation.** Deactivating an account ends the sessions it already holds, not just future sign-ins.
- **Secrets at rest.** Passwords are hashed, password-reset and invitation tokens are stored only as SHA-256 hashes, and TOTP secrets are encrypted with a key derived from the application salt.
- **Choosing what a new psychologist sees.** When a client accepts a new invitation they choose whether to share their earlier entries; if not, `shared_from` is set to that day and the psychologist's views of that client are clamped to it.
- **Browser hardening.** CSRF protection, a Content Security Policy middleware, host-header validation, and Cloudflare Turnstile on public forms.
- **Secrets stay out of the repository.** API keys live in an untracked local configuration file, and the example configuration is
  blank.

## Testing

PHPUnit runs against MySQL 8, not SQLite, because the schema uses MySQL-only features. GitHub Actions starts a MySQL service
container and runs the whole suite on every push: 200 tests across 32 files. The suite and its CI live in the private source
repository, so they cannot be re-run from this documentation repository.

The tests worth naming are the ones that guard a boundary rather than a feature:

| Test | Guards |
|---|---|
| `ClientEntryIsolationTest` | A client cannot reach another client's entries. |
| `PractitionerCaseloadIsolationTest` | A psychologist cannot reach another psychologist's clients. |
| `AdminBoundaryTest` | An admin cannot read diary content. |
| `InvitationSingleUseTest` | An invitation link cannot be reused. |
| `SessionRevocationTest` | Deactivating an account ends its open sessions. |
| `SecretStorageTest`, `PasswordChangeSessionTest` | Passwords and tokens never reach the database or session in plain text. |
| `PrepareSummaryTwiceTest` | A double click does not prepare two summaries. |
| `SessionsAreRecordedAfterwardsTest` | A session cannot be recorded in the future. |
| `StaleStripeCustomerTest`, `SubscriptionReconcileTest` | Billing recovers when the app and Stripe disagree. |
| `SenderIdentityTest` | Outgoing mail has exactly one `From` address. |

Tests that need Stripe are tagged `@group stripe` and skip when no test key is configured, so the suite passes on a fresh checkout.

## Deployment

In production Rejee runs on VentraIP cPanel hosting with PHP 8.4 and MySQL. Everything that differs between environments (database, mail, Stripe keys,
webhook secret, price ids, the Anthropic key) is configuration, not code, so the same build runs on a laptop, on
the university's server and on the client's production hosting. `schema.sql` creates the schema and a demo seed, and imports through the MySQL command line or phpMyAdmin on
MySQL 8 and MariaDB.
