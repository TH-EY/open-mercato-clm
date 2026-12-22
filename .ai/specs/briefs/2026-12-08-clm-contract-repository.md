# CLM contract repository for Open Mercato (slice 1 of the CLM MVP)

- Date: 2026-12-08
- Category: feature
- Priority signal: high — first slice of a new contract lifecycle management (CLM) module for Open Mercato
- Risk signal: medium — new module, entities and migrations; reuses existing attachments OCR and CLM profile data rather than new infrastructure
- Routing: Next: om-auto-write-spec "CLM contract repository for Open Mercato (slice 1 of the CLM MVP) — brief: .ai/specs/briefs/2026-12-08-clm-contract-repository.md"

## Problem

Companies keep signed contracts scattered across mailboxes, shared drives, SharePoint and desktops. Nobody can say quickly where the signed version is, who owns it, what state it is in or which of our companies signed it. Teams need a shared directory of contracting organizations alongside their agreements. Public case studies of CLM products name "nobody knows where the signed contract is" and "nobody sees where a contract stands" as the most frequent pains, and most rollouts start by importing legacy contracts, because an empty repository is worthless.

## Agreed direction

Build a Contract Lifecycle Management (CLM) module as an external module in its own repository (`TH-EY/open-mercato-clm`), MIT licensed, published to npm and installed into an Open Mercato app. Do not extend or fork the existing `documents` module. The module id is `clm`, the npm package `@they.dev/mercato-clm`: a small core with four ports (document store, counterparty directory, signature, text extraction), each with one built-in adapter on what Open Mercato already has. This brief covers slice 1 only: a contract repository with a local counterparty directory, delivered as phases 1 to 4 of [`2026-12-08-clm-0-contract-repository-roadmap.md`](../2026-12-08-clm-0-contract-repository-roadmap.md).

Slice 1 delivers:

- A contract record with a record number and a single optional `counterpartyId` referencing a reusable CLM organization profile. A draft can be prepared for an RFP before selection. A profile and one of our legal entities (a per-organization setting) are required from send for signature onward. Core metadata: title, description, record type (a per-organization setting, for example NDA or Master Service Agreement), owner, value with any active currency from the `currencies` dictionary, effective date, expiration date, notice period, contract state.
- Owner handover of one record or many at once, archive and unarchive, and delete.
- A contract state lifecycle (draft, in review, in signature, awaiting effective date, active, expired, closed, cancelled; `terminated` and `applied` arrive with amendments) separate from the signature status of documents, with documents and versions kept inside the record. Dates move a signed contract between awaiting effective date, active and expired through a daily job; people drive every other change. Signed documents are immutable, and terms are frozen while a contract is out for signature.
- Amendments as linked records with their own documents, signature and Effective Date, which update the parent on that date. Termination is a special amendment with a Termination Letter; an extension option used by one party is an amendment confirmed without signature. Signed commercial terms are never edited in place by a new agreement; data recorded wrongly is fixed by an admin Data Correction with a reason, which is not an amendment, and a wrong file on a signed document by an admin document correction. An applied amendment is never deleted, only voided by an admin with a reason. Copy Record starts a new draft from an existing one.
- A contract list with filters, sorting and free-text search on record number, title and description, extended in phase 4 to counterparty names and the opening text of every document version. Search runs on the list only, over hashed tokens; there is no global contract search in this slice.
- Import of existing contracts from PDF and DOCX, up to 20 files per batch, each as a draft or as a contract already signed outside the system. A signed import records a signature only with evidence: the executed file and a signed-on date given by a `clm.sign` holder. The file is stored, its text is extracted through the text extraction port (built-in adapter: the existing attachments document-structure extraction, with OCR where configured), and the user fills or confirms the metadata. Whatever is missing is listed under "Needs review", and an imported draft cannot be sent or signed until a person confirms it. Every stored version shows its extraction status and can be retried; versions stored before phase 4 are queued by an upgrade action. No AI extraction of metadata.
- Manual signature: the Signature Package (the documents signed together) goes out for signature, the user downloads it and uploads the executed file, which becomes a signed copy with a frozen snapshot of both parties.
- Change history with a timestamp and the configuration version for each change.
- Counterparty Profiles contain organization name, address, email, contacts, representatives, screening flag and validity. Separate viewing and management grants, duplicate checks, history and a list of linked contracts. Representatives negotiate by email. Internal and external signers are selected separately.
- Access follows the platform's RBAC: CLM ships its features and seeds Admin and Employee roles. Signing (`clm.sign`) and Data Correction (`clm.correct`) go to Admin by default; record-level teams stay a later slice.
- Later extensions include profile attachments and configurable fields, screening tasks driven by conditions, questionnaires, organization hierarchies and integrations.

Later slices, each with its own brief, spec and PR, in this order (the row of the roadmap's Spec Breakdown in brackets):

1. **Templates and editor** (row 5). Template list with filters, sorting and free-text search; a built-in editor on TipTap with a contract-specific UI owned by the CLM module (not the Documents UI); placeholders filled from CLM profile data; creating a contract from a template; importing templates and contracts into the editor (DOCX/PDF to editor) and exporting to DOCX and PDF; locking a contract while one user edits it.
2. **DocuSign** (row 6). A dedicated provider package per the repository's integration rules: send a contract for signature, signer notification, status and signed file back into the contract.
3. **Procurement and process** (rows 8 to 11). Purchase contracts, a procurement role, and further items from the domain requirements (approvals by contract value as independent, parallel flows on the record, a document version, internal documentation, a delegation or another aspect of the process, each with the data it covers, renewal reminders and auto-renewal, Contract Request intake form, obligations, dashboard).

Rejected: extending the `documents` module (another team's module whose stated non-goals, approval workflows, task assignment and external access, are core to CLM); building an editor from scratch; reusing Documents as the editing layer underneath (its UI was judged unsuitable for contract work); customer-portal co-editing in the MVP; one spec for the whole MVP (it bundles independently shippable capabilities). Build nothing was rejected because Open Mercato has no place for contracts today and a module is the goal.

## Resolved unknowns

| Question | Answer (from the conversation) |
|----------|--------------------------------|
| Why build it | A contract module in Open Mercato; all contracts in one place in CLM instead of mail and shared drives; a base for extensions and custom contract workflows. Open Mercato targets enterprise, where contract negotiation can run for years. |
| Which contracts first | Sales contracts. Purchase contracts and a procurement role come in a later slice. |
| Where it lives | External package in its own repository (`TH-EY/open-mercato-clm`), MIT, maintained by THEY.dev, installed from npm with `yarn mercato module add` (roadmap spec D9); module id `clm`. It may rely only on public Open Mercato contracts, which the roadmap spec lists as open questions (Q-2). It has its own "Contracts" sidebar group and settings section, not under Customers. |
| Who may do what | The platform's RBAC. CLM ships features and seeds Admin and Employee; customers add roles, tick features per role and limit roles to organizations. `clm.sign` and `clm.correct` go to Admin by default. Record-level teams stay a later slice. |
| Global search | Not in slice 1. Contract search runs on the list only and no global result, label or excerpt is published (post-MVP). |
| Does the counterparty log in | Not in the MVP. The employee sends the draft manually; signing later goes through DocuSign notifications. Portal access is out of scope. |
| Relation to `documents` | Separate module, no changes to `documents`. The later editor slice uses TipTap directly, at the same versions `documents` pins, with its own UI. |
| Search, filters, sort | Required on the contract list in slice 1, and on the template list in the editor slice. |
| Renewal reminders | Not in the MVP. Slice 1 stores end date and notice period; reminders come later. |
| Domain requirement | The data model must leave room for later growth without a rebuild, in particular independent tasks that can run in parallel on one contract record (e.g. supplier screening alongside document review), amendments updating the parent record, templates, editor content, signature envelopes and purchase contracts. |
| Delivery | The spec is written and approved as a PR, then handed to developers to implement. Dates are out of scope for the spec. |

## Non-goals

- Customer-portal access, counterparty comments or co-editing.
- The built-in editor, templates, placeholders and DOCX/PDF conversion into the editor (templates and editor slice).
- DocuSign or any e-signature integration (DocuSign slice).
- Purchase contracts, procurement role, approvals, renewal reminders and auto-renewal, Contract Request, AI metadata extraction, obligations, dashboards (later slices).
- Global (host-wide) contract search with result labels or excerpts, and fulltext or vector stores for contract text.
- Bulk Data Corrections.
- Any change to the `documents` module.

## Affected areas (if known)

- New CLM module and its entities, migrations, ACL features, backend pages and API routes.
- `packages/core/src/modules/attachments`: file storage in a private partition with a `clm` access resolver, and the document-structure extraction (with OCR where configured) used for import and for the text of every version. A host-side exclusion for CLM-owned attachments is required before releasing text extraction. It prevents section indexing of contract files regardless of partition settings, including files stored before phase 4.
- The CLM directory owns profile data. A profile may link optionally to one existing `customers` company, person and deal (ids only, validated when `customers` is enabled). No CRM module changes or injected tabs; contracts reference only the profile.
- `currencies` for contract value.
- Search: list search only, over hashed tokens of title, description, counterparty names and version text. The `search.ts` entries for version text and profile are policy-only, so there are no global results.
