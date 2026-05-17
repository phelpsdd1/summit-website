Summit Website Build Out
Phase 1 MVP Build Checklist and Codex Prompt Pack
Prepared for U.S. Capital Management, Inc. and the Summit Family of Companies
Purpose: translate the Codex Master Brief, Backlog, and Handoff Integration Addendum into a practical Phase 1 execution packet for Codex.

Control Item	Current Treatment
Document status	Controlled working draft for Codex implementation planning
Primary use	Paste into Codex or split into Codex work orders for Phase 1 MVP build execution
Controlling inputs	Codex Implementation Master Brief; Codex Epics/User Stories/Acceptance Criteria/Task Queue; Handoff Integration Addendum; Summit Tech Stack source package
Implementation posture	Governed platform first; public website plus controlled intake, attribution, compliance, security, testing, and release scaffolding
No-invention rule	Codex must not invent Summit systems, owners, credentials, dashboards, compliance rules, legal conclusions, or production integrations not provided in the source package
Professional review	Legal, compliance, licensing, tax, securities, and regulatory matters require qualified professional review before live use

 
1. Executive Use Instruction
This document is the Phase 1 execution packet for Codex. It should be used after the Codex Implementation Master Brief and the Codex Backlog have been accepted as the controlling website build materials. Its job is to make the first build wave concrete: what to build, what not to build, what files to create, what tests to run, and what prompt language to give Codex.
•	Use this packet to initialize the repository, implement the MVP public website, create controlled form schemas, and establish governance scaffolding.
•	Do not use this packet to bypass the full source hierarchy, professional review, or future legal/compliance signoff.
•	Codex should work in small pull requests. Each pull request should reference the applicable epic, user stories, acceptance criteria, and release gate.
•	Every placeholder integration must be clearly marked as a stub, mock, or pending configuration. No fake production endpoints, credentials, or compliance approvals should be inserted.
2. Phase 1 MVP Objective
Phase 1 should establish a clean, controlled, production-ready foundation for the Summit website. The output should be a governed website platform skeleton with content architecture, routing, forms, attribution capture, compliance placeholders, admin governance logs, tests, and release documentation.
Phase 1 Goal	Required Result
Public website foundation	Homepage and priority audience pages built using reusable components and governed content structure.
Controlled intake foundation	Forms capture audience type, source/UTM data, consent fields, routing intent, and submission metadata.
Governance foundation	Content archive, release log, issue log, access review log, incident log, and vendor issue log implemented as structured files or admin-ready data objects.
Compliance scaffolding	Footer, disclosures, privacy, accessibility, content archive, and regulated-language placeholders implemented without unsupported legal conclusions.
Testing and release discipline	Scenario tests, negative tests, UAT checklist, rollback checklist, and PR review checklist established from the first build wave.

3. Non-Negotiable Build Rules for Codex
1.	The website is a governed digital platform, not a standalone brochure site.
2.	CMS/website, CRM, LOS, borrower/POS, analytics, reporting, forms, attribution, access control, notifications, compliance archives, vendor governance, testing, training, release management, and continuous improvement must be treated as one connected operating environment.
3.	The CMS/website must not store production loan files, final underwriting status, protected loan documents, final credit decisions, or sensitive internal investor/capital information.
4.	CRM logic must not replace LOS milestone control. Borrower/POS logic must not become a parallel CRM.
5.	Consumer, TPO/broker, commercial/business-purpose, investor/institutional, recruiting, LO/producer, branch/location, and partner workflows must remain separately routed and separately reported.
6.	Original source, current referral source, campaign, UTM data, and source-to-close attribution must be stored separately. Original source must not be overwritten.
7.	No automation may go live without a named owner, testing script, rollback path, support contact, and release note.
8.	No AI output may serve as final credit decision, adverse-action reasoning, binding approval, legal conclusion, capital-raise approval, or compliance signoff.
9.	Security, privacy, role-based access, vendor oversight, incident response, backup/export, and release control must be designed into the first build, not bolted on later.
10.	Where information is not provided, Codex must create clear TODO markers and assumptions instead of inventing facts.
4. Phase 1 Scope and Explicit Exclusions
Build in Phase 1	Defer / Stub Only
Public routes, navigation, footer, responsive page templates, SEO metadata, accessibility baseline, content ownership fields, and archive scaffolding.	Final regulated disclosures, legal opinions, state-specific compliance determinations, and production compliance approvals.
Lead, borrower, partner, recruiting, LO, branch, commercial, and investor inquiry forms with schema validation and routing metadata.	Live CRM, LOS, POS, PPE, MERS, TRID, pricing engine, or document/eSign integrations unless credentials and approved integration specs are supplied.
UTM capture, original source preservation, current referral source, campaign fields, consent flags, and event logging stubs.	Automated underwriting, pricing decisions, eligibility decisions, final adverse action, or borrower-facing AI recommendations.
Admin-ready JSON/Markdown/TypeScript config files for forms, notifications, owners, release logs, access reviews, incident logs, and content archive.	Full dashboard/BI warehouse, production role provisioning, real-time notification delivery, and vendor portals.
Static or mock reporting components showing required KPI categories and placeholders.	Live executive dashboards using production borrower, investor, or pipeline data.

5. Recommended Phase 1 Repository Structure
Recommended repository tree
/summit-website
  /app or /src
    /routes
    /components
      /layout
      /forms
      /cards
      /governance
      /seo
      /ui
    /config
      site.ts
      navigation.ts
      audiences.ts
      forms.ts
      notifications.ts
      governance.ts
      disclosures.ts
      attribution.ts
    /data
      content-archive.json
      release-log.json
      issue-log.json
      incident-log.json
      vendor-issue-log.json
      access-review-log.json
      form-inventory.json
      field-dictionary.json
      uat-scenarios.json
    /lib
      attribution.ts
      validation.ts
      routing.ts
      audit.ts
      placeholders.ts
    /tests
      forms.test.ts
      routing.test.ts
      attribution.test.ts
      accessibility.test.ts
      governance.test.ts
  /docs
    CODEx_MASTER_BRIEF_SUMMARY.md
    PHASE_1_MVP_CHECKLIST.md
    UAT_RELEASE_ROLLBACK_CHECKLIST.md
    CHANGELOG.md
    DECISIONS.md
    ASSUMPTIONS.md
    SECURITY_NOTES.md
  /public
    /brand
    /images
    /downloads

6. Phase 1 Build Checklist
Workstream	Build Checklist	Acceptance Gate
1. Project initialization	Create app shell, routing, linting, formatting, test framework, docs folder, environment example, and placeholder configuration.	Repo runs locally; tests execute; README explains setup and no production credentials are present.
2. Design system baseline	Implement typography, color tokens, spacing, layout primitives, cards, buttons, banners, forms, and alert styles.	Components are reusable, accessible, responsive, and do not hard-code page-specific logic.
3. Public route scaffold	Build homepage plus borrower, partner, recruiting, LO/producer, commercial, investor/institutional, about, contact, privacy, accessibility, and disclosures pages.	Routes render, have SEO metadata, target actions, owner placeholders, and audience-specific CTAs.
4. Audience separation	Implement audience routing logic for consumer borrower, TPO/broker, agent/builder, retained customer, recruiting, LO/producer, branch/location, commercial, and investor/institutional paths.	No mixed consumer/commercial funnel; each journey has distinct form intent and content labels.
5. Form inventory and schemas	Create form inventory, field dictionary, and schemas for lead, borrower, partner, commercial, recruiting, and general contact forms.	Each form has owner, purpose, destination placeholder, validation rules, source tracking, consent fields, and support contact placeholder.
6. Attribution capture	Implement original_source, current_referral_source, campaign, UTM fields, first-touch timestamp, last-touch timestamp, and landing-page path capture.	Original source is immutable after first capture; tests verify original source is not overwritten.
7. Governance logs	Create structured files or admin-ready data objects for content archive, release log, issue log, access review log, incident log, vendor issue log, and UAT scenarios.	Each log has minimum required fields, owner placeholder, status, dates, and retention note.
8. Compliance scaffolding	Add footer, privacy, accessibility, disclosure placeholders, content archive metadata, and regulated content approval placeholders.	Pages do not claim final compliance approval; placeholders clearly require legal/compliance review.
9. Security baseline	Add role concept config, admin route placeholder if used, no secrets in repo, security notes, and incident-response references.	Sensitive workflows are stubs; no fake auth or secret values are committed.
10. Testing and QA	Add form validation tests, routing tests, attribution tests, basic accessibility checks, and UAT checklist.	All tests pass; UAT checklist and rollback checklist are included in docs.

7. Public Route and Page Checklist
Route	Page	Audience	Purpose	Phase 1 Control
/	Homepage	All audiences	Primary brand entry, major pathways, trust signals, CTA routing	Owner, target action, SEO, accessibility, compliance footer
/borrowers	Borrower hub	Residential consumers	Purchase, refinance, education, status expectations, start CTA	Consumer language only; no commercial/business-purpose mixing
/borrowers/purchase	Purchase lending page	Homebuyers	Purchase-focused funnel and inquiry form	Compliance review placeholder; form source capture
/borrowers/refinance	Refinance page	Retained or new borrowers	Refi/recapture pathway with controlled expectations	No unsupported savings claims
/partners	Partner hub	Agents, builders, brokers, TPOs	Partner inquiry and relationship pathway	Partner routing separate from borrower routing
/commercial	Commercial/business-purpose hub	Business-purpose borrowers and sponsors	Commercial inquiry, product category placeholders, routing	Separate business-purpose language and intake
/recruiting	Recruiting hub	LOs, processors, underwriters, operations roles	Recruiting CTA and application/schedule-call path	Recruiting CRM source separate from borrower source
/loan-officers	LO/producer page framework	Loan officers and future producers	Producer value proposition and inquiry CTA	No branch/LO pages without owner and template rules
/investors	Institutional/capital-provider page	Lenders, investors, capital partners	High-level institutional overview and inquiry path	No offering language without legal approval
/contact	General contact	All audiences	General inquiry form with audience selection	Routing logic must preserve source and audience intent
/privacy	Privacy placeholder	All users	Public privacy notice placeholder	Requires counsel/privacy review before live use
/accessibility	Accessibility statement placeholder	All users	Accessibility commitment and feedback path	Requires accessibility review before launch
/disclosures	Disclosures placeholder	All users	Public disclosure and licensing placeholder page	No final license/legal text without professional approval

8. Core Data and Configuration Objects
Object	Purpose	Minimum Fields
audiences.ts	Audience types, channel separation, allowed forms, allowed CTAs	audience_id, label, channel, allowed_forms, compliance_notes
forms.ts	Form inventory and schemas	form_id, owner, purpose, destination_stub, fields, validation, source_tracking, support_contact
attribution.ts	Source and UTM discipline	original_source, current_referral_source, campaign, utm_source, utm_medium, utm_campaign, first_touch, last_touch
notifications.ts	Notification inventory placeholder	message_type, audience, trigger, owner, cadence_rule, suppression_rule, approval_status
governance.ts	Owners and release controls	owner_role, backup_owner, cadence, evidence, escalation, status
disclosures.ts	Public disclosure placeholders	page, required_review, status, owner, version, archive_required
field-dictionary.json	Approved fields and definitions	field_name, definition, source, validation_rule, owner, retention_note
form-inventory.json	Master register of public/internal forms	form_name, audience, action, destination, owner, active_status
content-archive.json	Regulated/public content archive	page, version, approver, prior_version, publish_date, archive_location
release-log.json	Change and deployment history	release_id, date, change_summary, owner, uat_status, rollback_path
issue-log.json	Defects and remediation	issue_id, severity, owner, status, resolution, validation_method
incident-log.json	Security/operational incidents	incident_id, severity, detected_by, containment, remediation, lessons_learned
access-review-log.json	Access review evidence	system, role, user_or_group, reviewer, decision, review_date
vendor-issue-log.json	Vendor defect/support tracking	vendor, ticket, issue, workaround, ETA, closure_proof

9. Minimum Form Schemas
Phase 1 forms should submit to a safe stub or mock handler unless approved production endpoints are provided. The handler should validate the payload, attach source metadata, log the submission event, and return a clear confirmation without promising loan approval or underwriting outcome.
Form	Audience	Required Data	Routing Stub
General Contact	All users	name, email, phone, audience_type, message, consent, source fields	General inquiry queue stub
Borrower Inquiry	Residential consumer	name, email, phone, state, loan_purpose, purchase_refi, timeframe, preferred_language, consent, source fields	Borrower lead intake stub
Partner Inquiry	Agent, builder, broker/TPO	name, company, role, email, phone, partner_type, market, referral_interest, consent, source fields	Partner relationship stub
Commercial Inquiry	Commercial/business-purpose	name, company, email, phone, property_type, loan_purpose, requested_amount_range, state, consent, source fields	Commercial inquiry stub
Recruiting Inquiry	LO/producer/staff candidate	name, email, phone, role_interest, state, licensing_status, resume_link_optional, consent, source fields	Recruiting source stub
Investor/Institutional Inquiry	Capital provider or institutional contact	name, company, role, email, phone, inquiry_type, accreditation_or_institutional_flag_placeholder, message, source fields	Institutional inquiry stub - no offering workflow

10. Acceptance Criteria by Epic
Epic	Definition of Done
E1. Repo and project foundation	Developer can install, run, test, lint, and build the project from clean checkout using documented commands.
E2. Site architecture and routes	All Phase 1 routes exist, render correctly, include metadata, and use shared layout/navigation/footer components.
E3. Audience-specific journeys	Borrower, partner, commercial, recruiting, LO/producer, and institutional pages are separated by route, CTA, form, and metadata.
E4. Form governance and validation	Every form has a schema, required fields, validation, owner, purpose, destination placeholder, source capture, and tests.
E5. Attribution and source preservation	UTM/source fields are captured; original source is preserved; current referral source can update separately; tests prove the rule.
E6. Compliance and content governance	Disclosures, privacy, accessibility, content archive, and regulated-content placeholders exist with review status fields.
E7. Security and access scaffolding	No secrets are committed; role concepts and access review logs exist; admin functions are stubs unless approved auth is supplied.
E8. Testing, UAT, release, rollback	Scenario tests, negative tests, UAT checklist, release log, and rollback checklist exist and are referenced by PR template.
E9. Documentation and handoff	README, assumptions, decisions, security notes, phase checklist, and Codex usage notes are complete.

11. UAT Scenario Pack
ID	Scenario	Expected Result
UAT-01	Borrower purchase inquiry	User lands from UTM campaign, submits purchase inquiry, original source is saved, confirmation appears, no underwriting promise is made.
UAT-02	Borrower refinance inquiry	User submits refinance inquiry; routing intent is borrower/refi; source and consent captured; privacy/disclosure links visible.
UAT-03	Partner inquiry	Agent/builder/broker inquiry routes separately from borrower inquiry; partner cadence placeholder is assigned.
UAT-04	Commercial inquiry	Commercial/business-purpose form uses separate language and does not show consumer-only compliance language.
UAT-05	Recruiting inquiry	Recruiting form creates recruiting source metadata and does not enter borrower lead flow.
UAT-06	Investor/institutional inquiry	Institutional page avoids offering language and routes to placeholder institutional inquiry workflow.
UAT-07	Attribution preservation	Returning user with new UTM values updates current referral fields but does not overwrite original source.
UAT-08	Missing required fields	Form blocks submission, displays accessible error messages, and logs no successful submission.
UAT-09	Content archive	Public page has owner/status/version metadata and archive entry format available.
UAT-10	Release rollback	Release log identifies change, UAT status, owner, rollback path, and validation method.

12. Release Gate and Rollback Checklist
Gate	Required Before Phase 1 Release
Code quality	Build passes, lint passes, type checks pass, and tests pass.
Accessibility	Keyboard navigation, headings, labels, contrast baseline, alt text placeholders, and error messages pass review.
Security	No secrets, no production credentials, no fake auth, no sensitive data storage in website layer.
Compliance	Privacy, accessibility, disclosures, and regulated content placeholders marked for review; no final legal claims inserted.
Forms	All forms validate, source capture works, destination is stubbed or approved, and consent is included.
Attribution	Original source preservation and current referral update behavior are tested.
Governance	Release log, issue log, UAT scenarios, content archive, and rollback instructions are included.
Rollback	Previous release recovery path or deployment reversal plan documented before go-live.

13. Codex Prompt Pack
The following prompts are intended to be pasted into Codex in sequence. Codex should be instructed to work in small pull requests and to stop after each logical work package for review.
Prompt 0 - Repository intake and planning
You are Codex working on the Summit Website Build Out. Treat the website as a governed digital platform, not a brochure site. Use the Phase 1 MVP Build Checklist and Codex Prompt Pack as the controlling execution packet, together with the Codex Implementation Master Brief, Codex Backlog, and Handoff Integration Addendum.

Before coding, inspect the repository and produce a short implementation plan. Do not invent production systems, credentials, compliance approvals, legal language, dashboard definitions, CRM/LOS endpoints, or vendor integrations. Where details are missing, create TODO markers and document assumptions.

Return: repo assessment, proposed file structure, first PR plan, and any blockers.

Prompt 1 - Initialize project structure
Create the Phase 1 project structure for the Summit website. Add folders for routes, components, config, data, lib, tests, and docs. Add starter configuration files for site metadata, navigation, audiences, forms, attribution, notifications, governance, and disclosures. Add docs for assumptions, decisions, security notes, UAT/release/rollback checklist, and changelog.

Acceptance criteria:
- Project builds and tests run.
- No production credentials or fake secrets are committed.
- README explains setup and Phase 1 scope.
- All placeholder integrations are clearly marked as stubs.

Prompt 2 - Build layout and design system baseline
Implement the shared layout, navigation, footer, SEO component, accessibility helpers, and reusable UI components for cards, buttons, forms, alerts, page headers, audience CTAs, and governance callouts. Use a clean professional Summit brand posture. Do not add final legal/compliance text; use reviewed-placeholder text and TODO markers where professional review is required.

Acceptance criteria:
- Layout is responsive.
- Navigation separates borrower, partner, commercial, recruiting, LO/producer, and institutional paths.
- Footer includes privacy, accessibility, disclosures, and contact links.
- Components are reusable and not page-specific.

Prompt 3 - Implement Phase 1 public routes
Implement the Phase 1 public routes: homepage, borrower hub, purchase, refinance, partners, commercial/business-purpose, recruiting, loan officers/producers, investors/institutional, about, contact, privacy, accessibility, and disclosures. Each route must have metadata, page owner placeholder, target action, audience label, and content-review status.

Acceptance criteria:
- All routes render without errors.
- Consumer and commercial/business-purpose language are not mixed.
- Recruiting and LO/producer routing is separate from borrower lead routing.
- Investor/institutional page contains no offering language or return claims.

Prompt 4 - Implement form schemas and validation
Create governed form schemas for General Contact, Borrower Inquiry, Partner Inquiry, Commercial Inquiry, Recruiting Inquiry, and Investor/Institutional Inquiry. Each form must include owner, purpose, destination_stub, required fields, validation rules, consent, source tracking, support contact placeholder, and review status.

Acceptance criteria:
- Forms validate required fields.
- Accessible error messages are provided.
- Submissions go to a safe stub/mock handler unless an approved endpoint is supplied.
- No form stores production loan documents or final underwriting information.

Prompt 5 - Implement attribution and source preservation
Implement attribution capture for original_source, current_referral_source, campaign, landing_page_path, referrer, utm_source, utm_medium, utm_campaign, utm_term, utm_content, first_touch_timestamp, and last_touch_timestamp. Original source must be immutable after first capture. Current referral/source fields may update separately.

Acceptance criteria:
- Unit tests verify original source is not overwritten.
- UTM values are captured when present.
- Returning user behavior is documented.
- Missing UTM values are handled without errors.

Prompt 6 - Implement governance data files and logs
Create structured JSON or TypeScript data objects for content archive, release log, issue log, incident log, vendor issue log, access review log, form inventory, field dictionary, and UAT scenarios. Include required fields, sample placeholder records, owner placeholders, status values, and retention notes.

Acceptance criteria:
- Each log has documented schema and sample record.
- Status values are standardized.
- Logs do not contain real borrower data or sensitive production data.
- Docs explain how each log supports release, QA, compliance archive, or incident response.

Prompt 7 - Implement testing and UAT checklist
Add tests for routing, form validation, attribution preservation, governance object shape, and basic accessibility conditions. Add UAT scenarios for borrower purchase, borrower refinance, partner inquiry, commercial inquiry, recruiting inquiry, investor/institutional inquiry, attribution preservation, missing required fields, content archive, and release rollback.

Acceptance criteria:
- Tests pass.
- UAT checklist is documented in /docs.
- Negative tests cover failed validation and failed/missing source fields.
- Rollback checklist is included before any production deployment.

Prompt 8 - Create PR review package
Create or update the pull request template so each PR identifies the epic, user story, acceptance criteria, tests run, UAT impact, security impact, compliance/content impact, rollback notes, and open assumptions. Add a release-note template and decision-log entry format.

Acceptance criteria:
- PR template exists.
- Release note template exists.
- Decision log exists.
- Reviewers can confirm no unsupported legal/compliance/production-integration assumptions were added.

Prompt 9 - Final Phase 1 readiness review
Review the Phase 1 build against the MVP checklist. Produce a readiness report identifying completed items, gaps, assumptions, risks, tests run, UAT status, rollback status, and recommended next pull requests. Do not mark anything production-ready if legal/compliance/security review is still pending.

Acceptance criteria:
- Readiness report is committed to /docs.
- Any blocked items are listed with owner placeholder and dependency.
- Phase 2 recommendations are separated from Phase 1 completion requirements.

14. Pull Request Review Checklist
Review Area	Question
Scope	Does the PR map to a named epic, user story, and Phase 1 acceptance criterion?
No invention	Did Codex avoid inventing production systems, owners, credentials, legal language, compliance approvals, or dashboards?
Security	Are secrets absent, data handling safe, and sensitive workflows stubbed?
Compliance	Are regulated pages clearly marked for review and free from unsupported final legal claims?
Forms	Are form fields, validation, consent, attribution, and routing stubs implemented correctly?
Attribution	Does the PR preserve original source and separate current referral/campaign fields?
Accessibility	Are labels, headings, keyboard behavior, alt text placeholders, and errors handled?
Testing	Do relevant unit, integration, and UAT checklist items pass?
Rollback	Is the rollback path or revert method documented?
Documentation	Are assumptions, decisions, release notes, and issue logs updated?

15. Immediate First Five Codex Work Orders
Work Order	Title	Prompt	Completion Gate
WO-001	Repo assessment and implementation plan	Prompt 0	Codex returns proposed structure and first PR plan; no code changes required unless asked.
WO-002	Project structure and documentation scaffold	Prompt 1	Folders, docs, config placeholders, README, no secrets, setup verified.
WO-003	Layout, navigation, and design system baseline	Prompt 2	Responsive layout, navigation, footer, SEO helper, reusable components.
WO-004	Public routes and audience separation	Prompt 3	Phase 1 routes render and audience-specific journeys remain separated.
WO-005	Governed forms, attribution, and validation	Prompts 4 and 5	Forms validate, source tracking works, original source preservation tests pass.

16. Phase 1 Exit Criteria
•	Public website routes and shared components are implemented and responsive.
•	Audience routes, forms, and CTAs keep borrower, partner, commercial, recruiting, LO/producer, and institutional workflows separate.
•	Source/UTM attribution capture and original source preservation are implemented and tested.
•	Form schemas, field dictionary, form inventory, and governance logs exist.
•	Compliance, privacy, accessibility, disclosure, archive, and regulated-content placeholders exist with review status fields.
•	No production credentials, fake endpoints, unsupported compliance claims, or final regulated decisions are embedded.
•	UAT scenarios, release log, issue log, rollback checklist, PR template, decision log, and assumptions file are complete.
•	Phase 2 backlog is documented separately from Phase 1 MVP completion.
17. Phase 2 Preparation Notes
Phase 2 should not begin until the Phase 1 exit criteria are satisfied. Likely Phase 2 work includes live CRM integration planning, approved content population, deeper dashboard scaffolding, notification workflow configuration, CMS publishing workflow, content archive automation, and controlled AI/automation support where governance permits.
Potential Phase 2 Area	Prerequisite
Live CRM handoff	Approved CRM endpoint, field mapping, owner, support contact, testing script, rollback plan.
LOS/POS handoff	Approved LOS/POS integration specs and professional compliance review for loan workflow impacts.
Notification automation	Approved notification inventory, cadence rules, suppression rules, language library, and owner.
Dashboard buildout	Defined source systems, KPI definitions, refresh cadence, access controls, and reconciliation rules.
AI-assisted workflows	Model inventory, prompt change control, human-review thresholds, incident log, and release gate.

18. Final Codex Starter Prompt
Consolidated starter prompt
You are Codex implementing the Summit Website Build Out Phase 1 MVP. Use the following controlling materials in this order: Handoff Integration Addendum, Codex Implementation Master Brief, Codex Epics/User Stories/Acceptance Criteria/Task Queue, and Phase 1 MVP Build Checklist and Codex Prompt Pack.

Build the website as a governed digital platform. Do not build a mere brochure site. Keep CMS/website, CRM, LOS, borrower/POS, analytics, attribution, notifications, access control, compliance archive, vendor governance, testing, UAT, release management, and rollback considerations visible in the repository from the beginning.

Non-negotiables:
- Do not invent production systems, credentials, owners, dashboards, compliance rules, legal conclusions, or integrations.
- Use placeholders and TODOs where details are not approved.
- Do not store production loan files, final underwriting status, or sensitive borrower documents in the website layer.
- Keep consumer, partner, recruiting, commercial/business-purpose, LO/producer, branch/location, and investor/institutional workflows separate.
- Preserve original source attribution separately from current referral/campaign fields.
- Require tests, UAT notes, rollback notes, and release documentation for material changes.

Start by inspecting the repo and returning an implementation plan and first pull request proposal. Then proceed in small pull requests according to the Phase 1 prompt pack.
19. Source Status Note
The file-search layer reported that some earlier uploaded files expired from its index during the project intake. The working directory retained the active source package and generated artifacts used to create this document. If a future task requires formal citation to every original upload or a full cross-file audit against expired files, those specific files may need to be re-uploaded. This does not block the Phase 1 MVP build checklist or prompt pack.
