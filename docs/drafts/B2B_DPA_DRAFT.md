# Data Processing Addendum (B2B Counsel-Review Draft)

> **PUBLISHER COUNSEL-REVIEW DRAFT (NOT YET IN EFFECT).**
> This document is an internal legal draft prepared for publisher and outside-counsel review prior to commercial execution with B2B Team and Enterprise customers. It does not modify any live customer-facing EULA, Privacy Notice, or Terms of Use until finalized, completed, and duly signed by authorized representatives of both parties.

**Document Status:** Publisher Counsel-Review Draft (Not Yet In Effect)
**Prepared For:** Axiom Risk Group LLC ("Processor" / "Axiom")
**Effective Date:** `[Effective Date]`
**Customer Legal Name:** `[Customer Legal Name]` ("Controller" / "Customer")
**Customer Address:** `[Customer Street Address]`
**Axiom Notice Address:** Axiom Risk Group LLC, `[Physical Business Street Address]`, Minnesota, United States
**Governing Commercial Agreement:** `[Master Agreement / Team or Enterprise Commercial Addendum Reference]` (the "Agreement")

---

## 1. Purpose, Scope, and Offline-First Architecture

This Data Processing Addendum ("DPA") supplements and forms part of the Agreement between Customer and Axiom Risk Group LLC ("Axiom") solely to the extent Axiom processes Personal Data on behalf of Customer in connection with the commercial licensing, account management, billing administration, and support services operated for I.M.P.E.R.I.U.M (`www.imperium589.world` and `manage.imperium589.world`, collectively the "Website & Licensing Services").

### 1.1 Offline Desktop Zero-Code-Collection Attestation

Axiom hereby represents and attests to Customer that:

1. **100% Offline-First Desktop Execution:** The I.M.P.E.R.I.U.M desktop application executes locally on Customer-controlled Windows endpoints. Project source code, repositories, Main folders, isolated Clones, `.env` secrets, prompts, Blueprint plans, Studio conversations, local Agent 589 model weights, and local inference inputs/outputs remain exclusively on Customer's local hardware unless Customer explicitly connects a third-party cloud provider.
2. **Zero Source-Code Collection by Axiom:** Axiom Risk Group LLC never receives, collects, inspects, stores, indexes, or trains on Customer source code, repository contents, `.env` secrets, local Clone files, or AI prompts/completions on Axiom infrastructure.
3. **Strict Licensing Metadata Boundary:** Network calls between the desktop application and Axiom's Website & Licensing Services are limited strictly to trial verification, license activation, license unlinking, and optional update catalog discovery (transmitting only activation email, license key verification values, one-way SHA-256 machine/hardware hashes, and standard HTTP connection headers).
4. **Customer-Configured Third-Party AI Providers:** Where Customer chooses to connect third-party cloud AI accounts or APIs (such as OpenAI, Anthropic, Google, xAI, Perplexity, or OpenRouter) inside Workspace, Blueprint, or Studio, traffic flows directly between Customer's desktop endpoint and that third-party provider under Customer's separate agreement with that provider. Axiom does not proxy, store, or act as a processor for such third-party model payloads.

---

## 2. Definitions

Capitalized terms not otherwise defined in this DPA have the meanings given in the Agreement or under Applicable Data Protection Law (including, where applicable, the Minnesota Consumer Data Privacy Act, California Consumer Privacy Act as amended, GDPR, and UK GDPR).

- **"Customer Personal Data"** means the limited business contact, billing, seat-administration, and support Personal Data described in Annex A that Axiom processes on behalf of Customer through the Website & Licensing Services.
- **"Subprocessor"** means any third-party processor engaged by Axiom to assist in operating the Website & Licensing Services listed in Annex B.

---

## 3. Roles and Processing Instructions

1. Customer acts as Controller (or Business) and Axiom acts as Processor (or Service Provider) with respect to Customer Personal Data processed within the Website & Licensing Services.
2. Axiom will process Customer Personal Data solely on documented instructions from Customer as set out in the Agreement, this DPA, and Customer's self-service actions inside `manage.imperium589.world` (including seat assignment, recipient email delivery, license reissue, seat removal, and subscription updates).
3. Axiom will not sell or share Customer Personal Data, will not combine Customer Personal Data with unrelated datasets for cross-context behavioral advertising, and will notify Customer if Axiom believes an instruction infringes Applicable Data Protection Law.

---

## 4. Confidentiality and Technical & Organizational Security Measures

Axiom maintains administrative, technical, and organizational safeguards designed to protect Customer Personal Data processed by the Website & Licensing Services, including:

1. **Encryption in Transit:** TLS 1.2+ across all public website, licensing API, webhook, database, and transactional email endpoints, with HTTP Strict Transport Security (HSTS) enabled.
2. **Cryptographic Minimization:** License keys are stored as SHA-256 hashes rather than plaintext; desktop machine and hardware trial identifiers are stored solely as one-way SHA-256 hashes; 6-digit management verification codes are stored solely as short-lived cryptographic hashes with attempt caps and per-IP rate limits.
3. **Session & Origin Hardening:** The buyer management portal uses a single short-lived `HttpOnly`, `SameSite=Strict`, `Secure` session cookie (`imp_mgr_sess`, 45-minute maximum lifetime) with strict Origin validation and zero sensitive tokens stored in browser localStorage.
4. **Transactional Integrity:** License and trial state mutations use atomic concurrency controls (ACID PostgreSQL row-level `FOR UPDATE` transactions when Postgres is provisioned, or ETag-guarded private Blob storage).
5. **Access Control:** Production infrastructure credentials and customer billing records are restricted to authorized Axiom personnel subject to confidentiality obligations.

---

## 5. Subprocessors

Customer provides general written authorization for Axiom to engage the Subprocessors listed in **Annex B** strictly for Website & Licensing Services operations. Axiom will:

1. Maintain written data protection obligations with each Subprocessor substantially equivalent to those in this DPA;
2. Remain responsible for each Subprocessor's compliance with its delegated obligations; and
3. Provide `[30 days']` advance written or email notice before adding or replacing a Subprocessor for Website & Licensing Services, allowing Customer to object on reasonable data-protection grounds `[Counsel Review: confirm objection and termination mechanic]`.

---

## 6. Data Subject Requests and Assistance

Taking into account the limited scope of Customer Personal Data held by Axiom, Axiom will promptly notify Customer (within `[5 business days]`) if Axiom receives a verified data subject request directly from a Customer end user relating to Customer Personal Data, and will provide commercially reasonable assistance so Customer may fulfill access, correction, export, or deletion requests under Applicable Data Protection Law.

---

## 7. Security Incident Notification

Axiom will notify Customer without undue delay, and no later than `[72 hours]` after confirming a Security Incident affecting Customer Personal Data in Axiom's Website & Licensing Services. Notice will describe, to the extent then known, the nature of the incident, affected data categories, containment steps taken, and an Axiom point of contact (`[Privacy / Security Contact Email]`). Notification does not constitute an admission of fault or liability.

---

## 8. Deletion or Return of Data

Upon termination or expiration of the Agreement and Customer's written request, Axiom will delete or return Customer Personal Data held in active Website & Licensing Services systems within `[30 days]`, except to the extent retention is required by applicable tax, accounting, fraud-prevention, or legal obligations (in which case retained records remain subject to confidentiality and security protections).

---

## 9. Audits and Verification

Once per twelve (12) month period upon `[30 days']` advance written notice (and following a confirmed Security Incident), Axiom will respond to reasonable written security and privacy questionnaires and make available summary third-party compliance documentation from its Annex B Subprocessors (such as Stripe, Vercel, Resend, Neon, and Upstash SOC 2 / ISO certifications) to demonstrate compliance with this DPA. `[Counsel Review: scope any on-site or third-party audit cost allocation]`.

---

## 10. International Data Transfers

`[Counsel Review Placeholder: If Customer transfers EEA, UK, or Swiss Personal Data to Axiom in the United States, incorporate the EU Standard Contractual Clauses (Commission Implementing Decision (EU) 2021/914, Module Two: Controller-to-Processor) and UK International Data Transfer Addendum by reference here, including Annex I/II/III completion.]`

---

## 11. Liability Cap and Governing Law (Draft Clauses for Counsel Review)

1. **Liability Cap:** Each party's aggregate liability arising out of or relating to this DPA is subject to the limitation of liability and twelve (12) month fee cap set forth in the Agreement (`TEAM_SLA_AND_COMMERCIAL_ADDENDUM_DRAFT.md`, Section 7), except to the extent Applicable Data Protection Law prohibits such limitation.
2. **Governing Law and Venue:** Except where mandatory Applicable Data Protection Law or incorporated Standard Contractual Clauses require otherwise, this DPA is governed by the laws of the **State of Minnesota**, excluding conflict-of-laws principles, and any dispute arising under this DPA shall be brought exclusively in the state or federal courts located in `[Ramsey County / Hennepin County, Minnesota]`. `[Counsel Review: confirm county venue and any GDPR Art. 79 / SCC forum carve-out.]`

---

## Annex A: Details of Processing (Website & Licensing Services Only)

- **Subject Matter & Duration:** Provision of commercial subscription billing, license key provisioning, PC seat activation/unlinking, hardware-locked trial verification, and buyer portal administration for the duration of the Agreement plus statutory retention windows.
- **Categories of Data Subjects:** Customer's designated billing administrator(s) and authorized Team/Enterprise seat holders.
- **Categories of Personal Data:**
  - Buyer billing email address, billing name/address, and tax ID (handled primarily via Stripe);
  - Optional Team seat recipient email addresses and first-activation email addresses;
  - Stripe customer, subscription, payment-intent, and invoice identifiers;
  - SHA-256 hashed license keys, one-way SHA-256 PC/hardware fingerprints, unlink cooldown timestamps, and short-lived 6-digit OTP verification hashes;
  - Standard server request metadata (IP address, User-Agent) for abuse protection and rate limiting;
  - Support correspondence voluntarily submitted to `axiomrisksupport@gmail.com`.
- **Explicit Exclusions:** Zero Customer source code, zero `.env` secrets, zero local Clone files, zero prompts, and zero AI model outputs are processed by Axiom.

---

## Annex B: Authorized Subprocessors (Website & Billing Operations Only)

| Subprocessor | Purpose (Website & Billing Backend Only) | Data Location / Scope |
| --- | --- | --- |
| **Stripe, Inc.** | Subscription billing, Stripe Checkout, Customer Billing Portal, payment card processing, tax collection, and PDF invoicing. | United States / Global Stripe infrastructure |
| **Vercel Inc.** | Website hosting (`imperium589.world` / `manage.imperium589.world`), serverless licensing API execution, and private Vercel Blob license ledger storage (when Postgres is not provisioned). | United States / Vercel edge & serverless regions |
| **Resend, Inc.** | Transactional email delivery for license keys, Team buyer distribution summaries, payment failure notices, and 6-digit portal verification codes. | United States |
| **Neon, Inc.** *(Optional)* | Transactional PostgreSQL database hosting (`imperium_license_state`, `imperium_trial_state`) when provisioned for ACID license and trial storage. | `[Provisioned AWS/Neon Region, e.g., us-east-2]` |
| **Upstash, Inc.** *(Optional)* | Distributed Redis REST rate-limiting state (`imperium:rl:*` IP counters) when provisioned for cross-instance website API abuse protection. | `[Provisioned Upstash Region, e.g., us-east-1]` |

*Note: None of the Subprocessors listed above receive Customer source code or desktop IDE workspace content.*

---

## Execution Block (Draft Only - Do Not Execute Until Counsel Approves)

| Axiom Risk Group LLC | `[Customer Legal Name]` |
| --- | --- |
| Signature: `___________________________` | Signature: `___________________________` |
| Name: `[Authorized Signatory Name]` | Name: `[Customer Signatory Name]` |
| Title: `[Title]` | Title: `[Title]` |
| Date: `[Date]` | Date: `[Date]` |
