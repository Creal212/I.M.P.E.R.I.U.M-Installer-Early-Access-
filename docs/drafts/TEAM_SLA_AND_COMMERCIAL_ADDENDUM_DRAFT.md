# Team & Enterprise SLA and Commercial Addendum (Counsel-Review Draft)

> **PUBLISHER COUNSEL-REVIEW DRAFT (NOT YET IN EFFECT).**
> This document is an internal legal draft prepared for publisher and outside-counsel review prior to commercial offering to B2B Team and Enterprise customers. It does not establish any live service level commitment or alter any current published EULA, Privacy Notice, or Terms of Use until finalized, completed, and executed in writing by both parties.

**Document Status:** Publisher Counsel-Review Draft (Not Yet In Effect)
**Publisher:** Axiom Risk Group LLC ("Axiom")
**Publisher Address:** `[Physical Business Street Address]`, Minnesota, United States
**Customer Legal Name:** `[Customer Legal Name]` ("Customer")
**Customer Address:** `[Customer Street Address]`
**Effective Date:** `[Effective Date]`
**Order / Subscription Reference:** `[Stripe Subscription ID / Enterprise Order Form #]`

---

## 1. Scope and Order of Precedence

This Team & Enterprise SLA and Commercial Addendum ("Addendum") supplements the I.M.P.E.R.I.U.M End User License Agreement ("EULA") for paid **Team** (5 to 25 seats) and **Enterprise** (25+ seats) commercial orders executed between Axiom and Customer. In the event of a direct conflict between the standard EULA and this Addendum with respect to paid commercial terms, support targets, liability allocation, or governing law, this Addendum controls for the covered Order.

---

## 2. Offline-First Architecture and Customer Control

1. **Local Execution & Zero Source-Code Hosting:** I.M.P.E.R.I.U.M operates 100% offline-first on Customer-managed Windows x64 endpoints. Axiom Risk Group LLC does not host, receive, inspect, or store Customer source code, Main repositories, active Clones, `.env` secrets, or AI prompts/outputs on Axiom servers.
2. **Three Isolated Agent Surfaces:** Imported cloud agents (if enabled by Customer) are isolated strictly to Workspace, Blueprint, and Studio, confined to the active Clone, and restricted from direct access to Main, `.env` secrets, or external folders; updates to Main occur solely via human-reviewed patches.
3. **Subprocessors Limited to Website & Licensing Backend:** Axiom's cloud infrastructure is limited strictly to licensing, subscription billing, and portal administration (`imperium589.world` and `manage.imperium589.world`) operated with the Subprocessors scheduled in the accompanying Data Processing Addendum draft (`B2B_DPA_DRAFT.md`): Stripe, Vercel, Resend, and (where provisioned) Neon Postgres and Upstash Redis.

---

## 3. Subscriptions, Seats, Proration, and Renewals

1. **Plan Tiers:**
   - **Team Plan (5 to 25 seats):** Self-service recurring subscription billed monthly (`$23/seat/month`, starting at `$115/month` for 5 seats) or annually (`$230/seat/year`, starting at `$1,150/year` for 5 seats), plus applicable taxes.
   - **Enterprise Plan (25+ seats):** Annual commercial subscription starting at `$69+/seat/month` billed annually via `[Order Form / Net 30 Invoice / Stripe]`, including optional air-gapped offline license files, admin-locked security policies, compliance audit exports, and MSI/MDM deployment packages as specified on the applicable Order Form.
2. **Seat Activation and Reissue:** Each paid seat activates one active Windows PC at a time, binds to its first activation email, and applies a 7-day transfer lock after moving to a new PC. Designated Customer billing administrators may add seats (prorated immediately), remove seats above the 5-seat Team minimum (prorated account credit), deactivate keys, or reissue keys for hardware failure or employee offboarding via `manage.imperium589.world`.
3. **Payment Terms & Past-Due Grace:** Self-service Team renewals are charged automatically via Stripe with a 5-day past-due grace window before key pause. Invoiced Enterprise orders are due `[Net 30 days]` from invoice date unless stated otherwise on the Order Form.
4. **Renewal & Cancellation:** Subscriptions renew automatically for successive monthly or annual terms unless canceled prior to renewal via `manage.imperium589.world` (for Team) or `[30 days']` prior written notice (for annual Enterprise Order Forms). Canceling renewal keeps active seats operational through the end of the already-paid period.

---

## 4. Team & Enterprise Support SLA Targets (Draft Schedule)

Support targets below apply solely to active paid Team or Enterprise subscriptions covered by an executed copy of this Addendum and do not apply to free 3-day trials or unsigned early-access individual previews unless expressly agreed in writing.

### 4.1 Support Hours and Channels

- **Support Channel:** Dedicated support inbox at `[enterprise-support@imperium589.world / axiomrisksupport@gmail.com]` (public community channels such as Discord or GitHub Issues are not SLA-tracked channels).
- **Business Hours:** `[Monday through Friday, 9:00 AM to 5:00 PM Central Time (CT), excluding U.S. federal holidays]`.

### 4.2 Initial Response Targets by Severity

| Severity | Definition | Team Target (Draft) | Enterprise Target (Draft) |
| --- | --- | --- | --- |
| **Severity 1 (Critical)** | Complete licensing, activation, or `manage.imperium589.world` outage preventing authorized Customer seats from launching or authenticating. | `[1 business day]` | `[4 business hours]` |
| **Severity 2 (High)** | Reproducible core desktop workflow failure (Clone isolation, unified diff apply/rollback, or verified updater defect) with no practical workaround. | `[2 business days]` | `[1 business day]` |
| **Severity 3 (Normal)** | General usage questions, seat reassignments, billing/invoice inquiries, or minor defects with an available workaround. | `[3 business days]` | `[2 business days]` |

### 4.3 Website Licensing API Availability Target

- **Target Availability:** Axiom targets `[99.5% for Team / 99.9% for Enterprise]` monthly uptime for the hosted license verification and account management endpoints (`www.imperium589.world/api/licenses/*` and `manage.imperium589.world`), excluding scheduled maintenance announced at least `[48 hours]` in advance and upstream internet or Stripe outages outside Axiom's reasonable control.
- **Offline Continuity:** Already-activated desktop seats continue operating offline during transient licensing API maintenance; air-gapped Enterprise deployments operate independently of hosted licensing endpoints.
- **Service Credit Remedy (Counsel Review):** `[Insert optional Enterprise service credit table, e.g., 5% monthly fee credit if hosted licensing availability drops below 99.9% in a calendar month, capped at 25% of monthly licensing fees, as Customer's sole and exclusive remedy for SLA shortfalls.]`

### 4.4 Exclusions

SLA targets do not cover issues caused by: (a) Customer endpoint hardware, Windows OS, GPU drivers, or local RAM/VRAM limits; (b) third-party AI providers, API outages, or provider rate limits/billing; (c) Customer network firewalls, proxies, or security software blocking local binaries; or (d) unauthorized modifications or unsupported pre-release preview archives.

---

## 5. Intellectual Property and Customer Data

1. **Customer Ownership:** As between the parties, Customer retains all right, title, and interest in and to Customer's repositories, source code, prompts, project assets, and outputs generated through I.M.P.E.R.I.U.M.
2. **Axiom Ownership:** Axiom Risk Group LLC retains all right, title, and interest in and to the I.M.P.E.R.I.U.M software, documentation, trademarks, and Website & Licensing Services.
3. **Third-Party & Open-Source Components:** Bundled open-source components and optional local model weights remain subject to their respective licenses as documented in `THIRD_PARTY_NOTICES.md`.

---

## 6. Warranties and Disclaimers

1. **Mutual Authority:** Each party represents that it has the legal power and authority to enter into this Addendum.
2. **AI Output & Security Disclaimer:** Customer acknowledges that AI-generated code and text may contain errors, omissions, or vulnerabilities and that Clone isolation, Vault Gate, unified diff review, and rollback records are engineering risk-reduction controls rather than absolute guarantees. Customer remains responsible for reviewing diffs, testing changes, maintaining independent backups, and validating outputs before production deployment.
3. **Disclaimer:** EXCEPT AS EXPRESSLY PROVIDED IN THIS ADDENDUM OR AN EXECUTED ORDER FORM, THE SOFTWARE AND SERVICES ARE PROVIDED "AS IS" AND AXIOM DISCLAIMS ALL IMPLIED WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, AND NON-INFRINGEMENT TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW.

---

## 7. Limitation of Liability (12-Month Fee Cap Draft Clause)

1. **Exclusion of Consequential Damages:** TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, NEITHER PARTY WILL BE LIABLE TO THE OTHER FOR ANY INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, EXEMPLARY, OR PUNITIVE DAMAGES, OR FOR ANY LOSS OF PROFITS, REVENUE, GOODWILL, OR DATA (INCLUDING REPOSITORY CORRUPTION WHERE CUSTOMER FAILED TO MAINTAIN INDEPENDENT BACKUPS), ARISING OUT OF OR RELATED TO THIS ADDENDUM OR THE SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.
2. **Aggregate 12-Month Fee Cap:** TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, EXCEPT FOR THE EXCLUDED CLAIMS BELOW, EACH PARTY'S TOTAL CUMULATIVE LIABILITY ARISING OUT OF OR RELATING TO THE EULA, THIS ADDENDUM, THE DPA, AND ALL ORDERS COMBINED (WHETHER IN CONTRACT, TORT, NEGLIGENCE, STRICT LIABILITY, OR OTHERWISE) WILL NOT EXCEED THE TOTAL SUBSCRIPTION FEES ACTUALLY PAID OR PAYABLE BY CUSTOMER TO AXIOM RISK GROUP LLC UNDER THE APPLICABLE AGREEMENT DURING THE **TWELVE (12) MONTHS** IMMEDIATELY PRECEDING THE FIRST EVENT GIVING RISE TO LIABILITY.
3. **Excluded Claims (Counsel Review):** The cap in Section 7.2 shall not limit: (a) Customer's payment obligations for undisputed fees; (b) a party's breach of license scope restrictions or unauthorized redistribution of proprietary software; (c) fraud or willful misconduct; or (d) any liability that cannot legally be limited under applicable law. `[Counsel Review: confirm whether confidentiality breach or optional IP indemnity carries a separate 2x super-cap for Enterprise deals.]`

---

## 8. Governing Law and Venue (Minnesota Draft Clause)

1. **Governing Law:** This Addendum and any dispute arising out of or relating to the commercial subscription relationship are governed by and construed in accordance with the substantive laws of the **State of Minnesota**, without regard to its conflict-of-laws rules. The United Nations Convention on Contracts for the International Sale of Goods (CISG) does not apply.
2. **Exclusive Venue:** Subject to Section 8.3, the parties irrevocably submit to the exclusive jurisdiction and venue of the state courts located in `[Ramsey County / Hennepin County, Minnesota]` and the United States District Court for the District of Minnesota for any lawsuit arising out of or relating to this Addendum, and waive any objection based on inconvenient forum.
3. **Equitable Relief:** Either party may seek preliminary injunctive or other equitable relief in any court of competent jurisdiction to prevent unauthorized disclosure of confidential information or infringement of intellectual property rights. `[Counsel Review: determine whether to add mutual jury-trial waiver.]`

---

## 9. General Terms

1. **Notices:** Formal legal notices to Axiom must be sent by email to `[legal@imperium589.world / axiomrisksupport@gmail.com]` with a copy by certified mail or commercial courier to Axiom Risk Group LLC, `[Physical Business Street Address]`, Minnesota, United States.
2. **Assignment:** Neither party may assign this Addendum without the other party's prior written consent, except to an affiliate or in connection with a merger, acquisition, or sale of substantially all assets.
3. **Entire Agreement:** Upon mutual execution, this Addendum, the applicable Order Form, the EULA, and (if executed) the B2B DPA constitute the entire commercial agreement between the parties for the covered Order.

---

## Execution Block (Draft Only - Do Not Execute Until Counsel Approves)

| Axiom Risk Group LLC | `[Customer Legal Name]` |
| --- | --- |
| Signature: `___________________________` | Signature: `___________________________` |
| Name: `[Authorized Signatory Name]` | Name: `[Customer Signatory Name]` |
| Title: `[Title]` | Title: `[Title]` |
| Date: `[Date]` | Date: `[Date]` |
