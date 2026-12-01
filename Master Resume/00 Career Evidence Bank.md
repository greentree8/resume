# Career Evidence Bank

This is the source of truth for resume facts. Add evidence here before tailoring a resume.

## Fintive

### Scope
- Multi-tenant financial-services platform for banking workflows
- Work across loan, obligor, collateral, financial statement, risk-review, export, and document workflows
- Employment dates: November 2025 through August 2026 (end date confirmed 2026-10-27).
- Technical environment: React, TypeScript, Node.js, Express, MySQL, Sequelize, Playwright, Vitest, Cypress, Redux Toolkit, AWS, Auth0, Docker, Bash, and Claude Code
- Cloud experience: Fintive work was performed on AWS.
- Fintive platform operated under SOC and PII compliance constraints (source: personal recollection, 2026-10-16).

### Quantified Evidence
- 134 commits attributed to the author's known Git identities in the checked-out repository history
- 55 test-related commits identified by commit subject
- Standardized reusable fixtures and templates to ensure stable test behavior across the engineering team; productivity impact was not measured.
- Stabilized flaky tests and reduced CI pipeline reruns, saving approximately 5-15 hours of deployment-pipeline time per month.
- Converted exploratory test findings into structured user stories, accelerating sprint velocity by approximately 0.5-1 day per sprint.
- Shadow-copy workflow reduced new-story setup time from approximately 10 minutes to 2 minutes
- Shadow-copy workflow reduced local storage requirements from approximately 1 GB to 200 MB
- Day.js configuration centralized across 10 files
- Repository architecture includes four primary packages, eight business domains, and 51 database tables

### Accomplishments
- Built historical and annualized trend analysis, including per-statement basis selection, trend-table refresh behavior, uneven-period handling, and export summaries showing the number of months represented.
- Did a lot of integration testing with Playwright, written as end-to-end tests (source: personal recollection, 2026-10-27; confirm the tests ran against the real API and database rather than mocks).
- Expanded Playwright automation for BFS and CRE calculations, debt schedules, DSCR, NOI, EBITDA adjustments, import scenarios, requirement states, and zero-divisor edge cases.
- Built reusable Playwright page objects, fixtures, and custom matchers for complex financial-statement workflows.
- Resolved defects involving CRE DSCR and CFADS formulas, pro forma adjustments, deposit-rate normalization, balance-sheet liquidity, debt-schedule periodization, and historical-period handling.
- Improved data integrity across loan, obligor, and document workflows by fixing trial-date persistence, debt-schedule row ordering, exposure-table borrower navigation, existing-obligor rendering, and entity document rollover behavior.
- Hardened AI-assisted appraisal and document-extraction workflows with malformed-JSON handling, retry behavior, feature-flagged rollout controls, and bank-cohort configuration.
- Centralized Day.js configuration to eliminate repeated plugin registration and improve Vitest test isolation and performance.
- Collaborated with business stakeholders, project leadership, and subject-matter experts to clarify an ambiguous pro forma and historical reporting request, prototype the workflow, uncover unstated requirements, and deliver the feature on schedule and within budget.
- Used Claude Code heavily as a core development tool, with agents and subagents automating much of the development process (source: personal recollection, 2026-10-23).
- Applied AI-assisted workflows to codebase analysis, story refinement, requirements clarification, technical documentation, troubleshooting, test planning, and implementation support.
- Strong transferable QA, data-quality, SQL, automation, reporting, and business-rule experience across financial-analysis and operational workflows.
- Wrote Bash scripts to automate development tasks and complex Git workflows; the shadow-copy workflow was implemented in one of these scripts (source: personal recollection, 2026-10-19).
- Shared practical AI techniques with teammates and influenced engineering practices around TypeScript standards, automated testing, documentation quality, code review, maintainability, and technical-debt management.
- Influenced TypeScript engineering practices by replacing loosely modeled boolean state with domain-specific enums, removing unnecessary type assertions, aligning shared client/server/export types, and promoting consistent type-safe patterns through code review.

- Collaborated with the team to design and build a three-agent Claude code review covering functional review, code analysis, and coding standards; all three reviews had to pass, and the agents exchanged findings (source: personal recollection, 2026-10-28).
- Guided Claude with the team's existing coding standards and React and Node.js patterns to write full features, then verified the patterns were followed (source: personal recollection, 2026-10-28).
- Met regularly with teammates to develop new Claude skills and improve AI-assisted coding practices (source: personal recollection, 2026-10-28).
- The shadow-copy workflow supported a per-story Git worktree process; 10 minutes to 2 minutes confirmed (source: personal recollection, 2026-10-28).
- Trained Claude continuously while using it: found errors and mistakes and corrected them permanently with memories and instructions (source: personal recollection, 2026-10-28). Examples (source: personal recollection, 2026-10-28):
  - Spelled out common mistakes, such as preferring role-based locators over CSS selectors in Playwright tests.
  - Built a dictionary of domain language so naming stayed consistent and clear.
  - Gave explicit code snippets showing the best way to handle tricky UI interactions, such as toast popups.
- Created Claude skills for routine work: pulling up diffs against branches and gauging change complexity, creating pull requests with before-and-after screenshots via the Playwright MCP server, and writing detailed PR descriptions of the code changes and why they were needed (source: personal recollection, 2026-10-28).
- Wrote shell script utilities with AI help and shared them with the team, including resetting the local dev environment, cleaning up build artifacts, and building and resetting Docker images (source: personal recollection, 2026-10-28).
- Used AI to load and analyze AWS logs to troubleshoot production issues (source: personal recollection, 2026-10-28).
- Used AI heavily to analyze existing front-end and back-end code patterns and extracted rules to use going forward for new development and end-to-end tests (source: personal recollection, 2026-10-28).
- Built time- and project-tracking reporting in Google Sheets with Google Apps Script: connected to Google Calendar and Gmail, pulled specific events and emails, and generated complex reporting spreadsheets. Refreshed automatically on a schedule (time-driven) and on demand. Supported both a full rebuild and an incremental refresh that added new data without overwriting existing data (source: David, 2026-11-30). Who used the reports, how often it ran, and time saved are not recorded; do not quantify.

## OCG Companies

### Scope
- Director of Software Development / Technical Lead, August 2021 through November 13, 2025.
- Led MegaMax and related operational platforms supporting field services, utilities, finance, reporting, dispatch, and customer visibility.
- Managed four offshore engineers, two onshore engineers, and one intern.
- Offshore engineers were supplied through a vendor. Owned the entire relationship with that vendor, meeting with its technical and business owners, negotiating vendor costs, and meeting regularly to maintain team performance and address concerns (source: personal recollection, 2026-10-16 and 2026-10-20; confirmed 2026-10-20 that this was the offshore staffing vendor, not Fleetio).
- Set performance goals, including SMART goals, with all developers (source: personal recollection, 2026-10-20).
- Some feature requests had hard deadlines; other work followed a regular release schedule managed internally (source: personal recollection, 2026-10-20).
- Team measured throughput by story points and completed stories per week, and set its own goals to improve estimation accuracy and predictability; not dictated top-down (source: personal recollection, 2026-10-20).
- Built the engineering team from scratch, screening candidates and making the final hiring decisions (source: personal recollection, 2026-10-15; confirm number of candidates screened).
- Much of the OCG platform work was performed on AWS.
- Developed, but did not fully implement, a warehouse storage system for equipment and supplies.
- Added supplies and equipment tracking to MegaMax job-cost reporting, giving the business visibility into materials and equipment associated with work.

### Accomplishments
- Met with senior leadership to develop a new roadmap for MegaMax, and established product owners and a structure for communication and sign-off on feature development. Reported regularly to senior leadership on features deployed and on user-requested features before implementing them (source: personal recollection, 2026-10-19).
- Led initiatives from concept through delivery while remaining hands-on in architecture, development, troubleshooting, and stakeholder engagement.
- Translated vague business requests into production-ready solutions through iterative discovery, stakeholder feedback, pragmatic technical design, and prioritization.
- Improved SDLC execution through stronger documentation, QA automation, release planning, issue triage, engineering standards, and repeatable development practices.
- Designed the API and workflow foundation for Jarvis, a native mobile operations app providing personalized foreman job lists, map-based planning, efficient route organization, scheduling, and field job management.
- Served as a primary API designer and code reviewer, frequently providing concrete implementation patterns that connected job dimensions, task configuration, crew eligibility, completion state, and mobile scheduling behavior.
- Designed and reviewed MegaMax reporting APIs and implementation patterns across job cost, measurement, job status, activity, billing, and field-operation workflows.
- Used GitHub Copilot extensively to accelerate development (source: personal recollection, 2026-10-23).
- Heavy SQL experience: wrote reporting queries, custom ad hoc queries, and complex queries backing MegaMax search functionality (source: personal recollection, 2026-10-15).
- Led the Fleetio integration for MegaMax equipment workflows, synchronizing vehicle types and fleet records into the internal equipment model, mapping external fields to operational work types, and supporting create, update, and delete webhooks.
- Connected Fleetio vehicle status and meter data to crew check-in and job-scheduling workflows, exposing current vehicle state, measurement units, mileage, and warnings for field operations.
- Fixed an existing, broken notification system for sending account-assistance emails; did not build it originally (source: personal recollection, 2026-10-20).
- Wrote custom ETL scripts to transform client-formatted pole data into the ArcGIS database structure (source: personal recollection, 2026-10-19).
- Data imports were push-button triggered and ran without manual intervention; not scheduled, but could have been (source: personal recollection, 2026-10-16); confirm which imports (assumed ArcGIS pole-data imports).
- Expanded Job Cost into an admin-configurable domain with React setup screens, PHP controllers, domain objects, DAOs, services, routes, migrations, and configuration options for job-cost items and equipment.
- Improved soft-surface and hard-surface measurement reports with manager filters, multi-select workflows, duplicate-measurement handling, report counts, export fixes, and billing-oriented corrections.
- Turned Job Search into a reusable ad-hoc reporting tool by adding filters and drill-down detail for dates, customers, jurisdictions, work dimensions, tasks, statuses, and other operational attributes; supported saved searches as standardized reports.
- Designed the migration from MegaMax's existing Miss Dig objects and workflows to the provider's new platform, accounting for new fields and concepts while preserving ticket status visibility, live refresh, and ticket-to-job assignment.
- Wrote the initial Miss Dig webhook integration on the provider's new platform and worked closely with a team member who completed, tested, and deployed it. It restored automated ticket status tracking after the provider retired its old API: manual job status updates fell 88% in the April-October dig season (about 1,970 a month in 2022 to about 227 a month in 2024) while yearly ticket volume grew about 12 times, and about 120,000 utility responses were processed automatically from June 2023 through May 2025 (source: production database snapshot of 2025-05-21, analyzed 2026-11-12). Details and limits are in `03 OCG Evidence.md`.
- Designed and delivered a GIS-enabled utility pole inspection platform for a new business offering, connecting field data capture, office operations, inspections, reporting, automated billing, and customer visibility.
- Worked directly with every user group, including back-office staff, field users, finance analysts, internal stakeholders, and clients (source: personal recollection, 2026-10-15).
- On the pole-inspection program, met weekly with clients to monitor software usability and stability and identify improvements (source: personal recollection, 2026-10-15).
- Trained field workers both on inspection procedures and on using the inspection software the team built (source: personal recollection, 2026-10-15).
- Configured and deployed the field data-collection app (ArcGIS Collector) and maps through ArcGIS Online, a low-code configuration platform, rather than custom code. Trained a foreman to independently set up new maps and arrange crew assignments in ArcGIS Online once data was imported (source: personal recollection, 2026-10-19).
- Integrated ArcGIS Online and spatial visualization into utility-inspection and asset-management workflows, and automated maps, dashboards, reporting, and project tracking.
- Designed a greenfield pole-inspection platform that scaled from approximately 200 to 1,000 poles per week, connecting ArcGIS Online mapping, offline field capture, inspection photos, a Dcalc integration for pole-strength calculation, audit dashboards, customer reporting, and automated contract-based billing.
- Dcalc is a third-party engineering system; David did not write it. He integrated the inspection solution with Dcalc so pole strength was calculated accurately from inspection data. Describe this as an integration, never as building or performing the analysis (source: David's correction, 2026-11-11).
- Third-party vendor collaboration, Dcalc (source: David, 2026-11-17): worked directly with the Dcalc vendor's developers on enhancements needed for a tighter integration. The goal was to auto-populate ArcGIS Field Maps input fields with Dcalc's calculation results, which required additional APIs and callbacks on the Dcalc side. David explained the need, wrote up a proposed solution, and worked out with their developers what each side would change. The agreed solution changed how the OCG side sent the initial pole identifiers to Dcalc, and Dcalc changed how it hooked back into the OCG system with the appropriate data fields. Dcalc's developers built the Dcalc-side changes; do not claim David wrote them.
- Asking the right questions to scale, pole inspections (source: David, 2026-11-23): as the program grew, David saw that building maps and importing pole data by hand would not scale, and started asking what APIs ArcGIS Online offered to automate map creation and data import. ArcGIS Online had substantial automation capability the team had not been using, and the team adopted it in place of slow manual setup. Without those questions the team would have kept doing that work by hand. David credits this with letting the program ramp up to about 2,000 poles per [period not confirmed]. That figure conflicts with the documented scale-up from about 200 to 1,000 poles per week: confirm the number and period before using 2,000 anywhere. ArcGIS Online capabilities David adopted (source: David, 2026-11-23): learned Arcade, Esri's expression language, to calculate dynamic information shown on the maps and to reuse common logic across maps; and integrated with other apps through app linking, using Arcade-built popup links and a custom URL scheme. Not yet recorded: which apps the links opened and whose URL scheme it was (it may be part of the Dcalc integration, which passed pole identifiers to Dcalc and received results back, but that is an inference, so confirm before connecting them), and how Arcade logic was shared across maps (for example, built into the map templates). How the automated data import relates to the ETL scripts recorded here is also not confirmed.
- How David describes his approach (source: David, 2026-11-23): knowing which questions to ask points the work in the right direction. Curiosity, plus knowledge of how systems are typically built, sets an expectation of what should exist (for example, a mature platform usually exposes APIs for work users do by hand), which tells him what to ask for. Good interview story for problem solving, scaling, process improvement, or "tell me about a time you found a better way."
- Pole-inspection audit dashboards were custom code, not ArcGIS Dashboards (source: personal recollection, 2026-10-19).
- Reduced false-positive audit findings from approximately 300 per 1,000 poles to fewer than 40 per 1,000 poles by creating dashboards that flagged likely errors across roughly 50 inspection data points for targeted review.
- Designed the ArcGIS data model, map templates, field-user configuration, and APIs for inspection data and photo exchange; replaced manual photo association with offline-capable workflows that linked evidence to the correct pole in low-connectivity areas.
- Standardized map generation through reusable segment, icon, and color templates.
- Pole-inspection billing was an automated process, custom per program and contract. Several contracts with differing pricing structures had to be maintained, and billing applied the pricing of whichever contract was in force for the particular circuit of poles (source: David's correction, 2026-11-11). Billing rules configured per customer were MegaMax, not pole inspections; do not describe pole billing as per-customer rules.

- Team composition confirmed: four offshore developers, two onshore developers (one short-term local developer), and one intern; one team member handled QA and also developed. A half-time business analyst on loan ran Jira reporting and story refinement with a dotted-line report (source: personal recollection, 2026-10-28).
- Offshore developers were in India (source: David, 2026-12-01). Ran the team across U.S. and India time zones.
- Used Jira extensively at OCG and Fintive for project tracking and reporting, and automated much of it with AI and the Jira API (source: David, 2026-12-01). Details below.
- Jira at OCG (source: David, 2026-12-01): set up Jira from scratch; experimented with Kanban and Scrum boards and worked with the team to organize work in the way that fit its style; trained new users on working in Jira and creating reports; used Jira for time tracking of offshore developers.
- Jira automation at Fintive (source: David, 2026-12-01; employer confirmed): scripts using the Jira API with Claude. (1) Listed all stories assigned to a user, grouped by status, so developers could see their work from the shell or Claude terminal without leaving it. (2) Pulled story details into Claude to analyze requirements, check completeness, and raise questions about possible gaps, like an architectural review before taking on a story. (3) Created Jira stories directly from Claude for quick tasks that needed tracking: created the story, assigned it to the user, created the branch, and marked it in progress if needed. Took much of the manual busywork out of Jira.
- Held one-on-ones with each developer and onboarded developers onto team systems; HR handled formal onboarding paperwork (source: personal recollection, 2026-10-28).
- Replaced annual reviews with monthly performance conversations that fed into year-end raises (source: personal recollection, 2026-10-28).
- Main contact point for every user group, gathering and coordinating requests and managing stakeholder expectations about what could and could not be delivered (source: personal recollection, 2026-10-28).
- OCG had two of its best years while using the software heavily; partial credit only (source: personal recollection, 2026-10-28).
- Encouraged offshore developers to use AI heavily. Created an AI code-review prompt developers ran first to catch naming and style issues, followed by a human review of structure and functionality (source: personal recollection, 2026-10-28).
- Used an automated AI code-review tool on every check-in (tool name unconfirmed; possibly Qodo), later moving AI code review to GitHub Copilot and Claude (source: personal recollection, 2026-10-28).
- Built client-facing job progress, job status, and photo report pages (three pages) largely with GitHub Copilot, enforcing strict per-client data isolation in a multi-client system. Real clients beta tested in production about one week after requirements were settled; refinements finished in about three weeks (source: personal recollection, 2026-10-28).
- Secured access to AWS and back-end systems personally: user- and role-level permissions, IP filtering, and SSH public-key authentication. The per-client isolation meant clients could not see other clients' data (source: personal recollection, 2026-10-29).
- Produced application architecture diagrams and estimates for new work at OCG (source: David, confirmed 2026-11-30).
- Evaluated several off-the-shelf farm management software vendors for OCG, comparing integration costs, ongoing license costs, and initial setup costs (source: David, 2026-11-30).
- Migrated MegaMax front end off PHP-rendered pages toward React (and Vue.js): no new PHP front-end code, PHP front-end pages rewritten in React when touched, PHP retained for back-end services. The cutoff was David's decision (source: personal recollection, 2026-10-28).
- In MegaMax (not the pole-inspection platform), each client had configured billing rules, job types, and measurements; automated bill delivery in the specific format required by a Detroit electric utility (source: personal recollection, 2026-10-28).
- Code review became a bottleneck: David was spending review time on issues (style, naming) that should not have reached him, when his focus needed to be logic and business goals. He implemented an AI code review with specific instructions that developers ran before handing off for his review; by his estimate it caught about 90% of those issues, freeing his reviews for product quality and making the team more self-reliant and efficient (source: personal recollection, 2026-10-28). AI review began around late September/October 2024 (confirmed 2026-10-28). The AI review prompt was introduced shortly after the team started using AI; earlier recollection of AI adoption "around 2023" may be early (source: personal recollection, 2026-10-28).
- MegaMax git history (analyzed 2026-10-28): commits by other developers referencing PR/MR/review suggestions rose from 0 (Jan-May 2024) to 2 of 49 (Jun), 10 of 104 (Jul), 11 of 102 (Aug), and 15 of 107 (Sep 2024, 14%), then 0 of 75 in Oct 2024 and 1 total from Nov 2024-May 2025. PR feedback still happened after October 2024 but was likely committed under messages like "fix xyz", so describe the drop as "nearly 0%" (source: personal recollection, 2026-10-28). Causation is inferred from timing; release speed could not be measured because activity declined from Nov 2024 as OCG wound down.
- Coaching cadence: standups three times a week, one-on-one coaching and feedback twice a month with each developer, and ad hoc check-ins while monitoring story progress (source: personal recollection, 2026-10-28).
- Offshore developers were all contractors selected from the staffing vendor. Handled the initial contract negotiation and the ongoing relationship as attrition occurred or different skill sets were required, including working through scheduling and workload logistics during a developer's maternity leave (source: personal recollection, 2026-10-28).
- Throughput per sprint increased after the AI review, but this is not measurable from available data; do not claim (source: personal recollection, 2026-10-28).
- Pioneered AI use in OCG software development; the team used it heavily to augment development. Also encouraged business users to use AI in their spreadsheets and other daily workflows, such as assembling photos to send to clients and massaging spreadsheets for import into OCG systems (source: personal recollection, 2026-10-28).
- Spreadsheet and data-cleanup work, hands-on (source: David, 2026-11-30): evaluated and cleaned client-provided pole data spreadsheets before import, extensively, both manually and with automated scripts (bad GPS coordinates, duplicates, missing fields, and format problems; confirmed 2026-11-30); built spreadsheets for analysis and tracking; built or tested Excel exports and checked the numbers. Which tracking sheets (estimates, vendor costs, throughput, billing checks) is not recorded; describe them generally.
- File organization (source: David, 2026-11-30): designed the folder and naming structure for pole-inspection photos (volumes reached about 35 GB per circuit over two weeks); organized shared project documents and drives for the team. The exact folder hierarchy is not recorded; do not spell out its levels.
- Volunteered to go out to the field to better understand how users worked (source: David, 2026-11-30). Fits "willingness to volunteer for assignments" and requirements-gathering stories.
- Confirmed by David, 2026-11-30: held formal requirements-gathering meetings with clients, internal users, and field workers; wrote detailed data specifications for pole-inspection data and the Miss Dig integrations; tested and validated data after upload to ArcGIS Online; consulted users about upcoming system changes before releases; Miss Dig work operated within Michigan's dig-notice law (legal start dates, ticket expiration).
- Used empathy with office (back-office) workers to understand their work and build better solutions for them (source: David, 2026-11-30). No specific example recorded yet; ask for one before using it in an interview story.
- Collaborated with user groups and stakeholders to establish clear direction for the product, deciding how features fit into the timeline and feature set, and prioritized the work (source: personal recollection, 2026-10-28).
- Screened each offshore contractor candidate from the staffing vendor and built the team to work well with OCG and with each other, with attention to team culture (source: personal recollection, 2026-10-28).
- Jarvis service design: rather than duplicating services for the mobile app, kept one service for each function, reused by both the back-office applications and Jarvis. This avoided maintenance headaches and kept results accurate and consistent between the apps (source: personal recollection, 2026-11-05).
- Used AI constantly to understand the legacy PHP: tracing calls and flows through the code to see how a change would affect other areas of the code and connected systems. For example, when changing services for Jarvis, used this to make sure other systems and parts of the original app were not adversely affected (source: personal recollection, 2026-11-05). This is separate from the PHP-to-React rewrite, which David has said did not use AI heavily.
- Miss Dig migration design maintained backward compatibility with existing MegaMax workflows (source: personal recollection, 2026-10-28).
- Miss Dig rewrite moved from pull to push. The old integration (2020-2021) polled Miss Dig's Positive Response API for status changes. The provider's new platform (Pelican POSR) supported registered, signed webhooks, so MegaMax was notified of each ticket change, updated that one ticket, and the new status applied to every job linked to it. This improved the design and reduced complexity. Remaining batch work is a scheduled sweep for date-driven changes (legal start date passed, ticket expired), not initial ticket ingest (source: MegaMax code and git history, verified 2026-11-12).
- Miss Dig role and timing (git history, verified 2026-11-12): Miss Dig retired its old system at the end of 2021. David committed the initial integration (more than 1,300 lines) in August 2022, paused because the provider's new system would not be ready for the 2022 dig season, and the work went live in June 2023 with David fixing signature validation, member-response persistence, and a provider-side route problem against real traffic. About 6 months of development across two phases. Status tracking was fully manual from January 2022 until go-live. The old integration polled repeatedly during business hours (last-poll times only 07:00-18:59 in production data; the exact interval is not recorded), so a change made after hours waited until the next morning; webhooks deliver each change as it happens. The 2026-11-05 recollection of a nightly batch was wrong. The deadline was the spring 2023 dig season, and the business pressed to be ready for it (source: David, 2026-11-12).
- David designed and implemented Miss Dig automatic ticket-to-job linking, a team member tested and submitted it (source: David, 2026-11-12), and it was available in production: job IDs in a ticket's User Reference field linked the ticket to those jobs when the ticket-created webhook arrived (source: MegaMax code, verified 2026-11-12). Staff mostly kept linking by hand after ticket creation; low use reflects user habit, not a defect (source: David, 2026-11-12). Claim the feature as built and available, not as having reduced linking effort. Details are in `03 OCG Evidence.md`.
- Third-party vendor collaboration, Miss Dig (source: David, 2026-11-17): worked with the provider on changes MegaMax needed from their side: a way to query existing tickets that had missed a webhook call or needed a refresh, and tighter integration so ticket-to-job ID matching worked. This is David's recollection; which specific provider-side changes were delivered is not verified in code. Related verified facts: MegaMax has a POSR inquiry service, job IDs travel in the ticket's User Reference field, and David fixed a provider-side route misconfiguration against pre-production traffic.
- Asking the right questions, Miss Dig (source: David, 2026-11-23): David asked the provider about adding fields so tickets could carry MegaMax job IDs for the integration. Through discussion, both sides reached a compromise: rather than adding fields, the provider opened up a search function that gave MegaMax what it needed. David frames the story as discovery and collaboration that let the project move forward, not as the project's value, which is recorded separately (manual status updates down 88% while ticket volume grew about 12 times). "Manual data entry" here means back-office staff updating ticket and job status by hand (source: David, 2026-11-23); the 88% drop supports "removed most manual status entry." Say "most," not "eliminated," since about 95 manual updates a month remained in early 2025. Fewer entry mistakes is a reasonable consequence but not measured, so do not quantify it. How this fits the verified design is not confirmed: job IDs travel in the ticket's existing User Reference field, and MegaMax has a POSR inquiry service. The search function may be the ticket query described in the entry above, but confirm before connecting them. Same pattern as the ArcGIS Online and Dcalc stories: asking what the other system could do, then agreeing a workable change.
- Third-party development teams, summary for job matching (source: David, 2026-11-17, plus entries above): (1) the offshore developers were contractors from a staffing vendor, and David owned that vendor relationship; (2) Dcalc vendor developers, on new APIs and callbacks; (3) the Miss Dig provider, on ticket re-query and job ID matching; (4) Fleetio, as an integrated external platform (no record of working with Fleetio's developers; do not claim it).
- Miss Dig impact numbers compare against the manual gap years, not the old poller, whose manual overrides were also low. Do not claim webhooks cut manual effort compared with polling. The 2026-11-05 recollection of "about 5,000 a year to about 400" manual updates is replaced by the measured figures above.
- The code review situation was heading in an unsustainable direction; after the AI pre-review the team became more self-reliant and settled into a performing state, delivering the features the business wanted in the expected timeframe (source: personal recollection, 2026-10-29). A reviewer misread "PR-feedback commits" as "comments"; describe the metric as rework commits from review feedback.
- MegaMax architecture: PHP and Laravel for routing and services, with Apache in front; React and Vue.js front-end code bundled with webpack into compact production files for faster downloads and fewer network requests at load time; static content served from a read-only path (source: personal recollection, 2026-11-04).
- MegaMax data tier: MariaDB on AWS, with managed RDS for production and self-managed instances on Linux EC2 servers for lower environments such as test and sandbox (source: personal recollection, 2026-11-04).
- MegaMax used an address normalization service when creating new addresses and jobs (source: personal recollection, 2026-11-04).
- MegaMax job visibility was layered by role: foremen saw only their assigned jobs; client users saw all of their own company's jobs regardless of assigned foreman, and a contract permission, used only for client users, could further limit them to the jobs under a given contract. Back-office project managers set up the contract configuration (source: personal recollection, 2026-11-04).
- AI code review timing: with offshore developers in a different time zone, each round of review feedback required someone to be up at odd hours or cost a day's delay. Automated AI review on PRs gave authors near-real-time feedback they could learn from and fix right away, leaving human review to focus on critical business logic and requirements alignment (source: personal recollection, 2026-11-04).
- When a developer's unexpected absence left a feature incomplete, worked with the team to determine the progress made, split the remaining work across front-end and back-end specialists, gave extra guidance and hands-on help, and took on some of the feature work personally. Outcome not yet confirmed; don't claim a result (source: personal recollection, 2026-11-04).
- Outcome of the absence above, or a closely related instance (source: David, practice interview, 2026-11-23): a developer on a core piece of a release was out about two weeks for a family emergency. She handed off what she could to another developer; David shuffled the team's work and told stakeholders early that the release would be about a week late. A schedule buffer absorbed most of the delay, with little impact on the outcome. Do not include personal or health details.
- Disagreement handled through coaching (source: David, practice interview, 2026-11-23): an offshore developer on a new React feature wrote good features but hard-coded details inside each component. David credited the work, explained the product vision of reusable, testable components where one change or fix spreads across the app, and they agreed to rewrite a couple of the components as reusable. Result: a more consistent product and a developer with a clearer view of the product roadmap. David knew the developer as a strong, meticulous designer who needed help seeing the product vision; approach was to assume positive intent and play to his strengths (source: David, 2026-11-24).
- Developing an intern on the pole-inspection platform (source: David, 2026-11-24): the intern, a math major strong in algorithms, worked out the math for pole dimensions and remaining strength after damage, and the team verified it against external engineering tools. It boosted his confidence and standing with the team. He tended to go down rabbit holes, so David added short, frequent check-ins (stopping by, quick Teams notes) on top of regular status meetings. How this math related to the Dcalc integration is not confirmed; do not claim the team computed pole strength in place of Dcalc.
- Delegating App Store releases for Jarvis (source: David, 2026-11-24): David had little App Store publishing experience; a team member was an expert. He gave her full ownership of App Store deployment and worked with her to automate it, finding a build service that pulled code from git, built the app, and pushed it to the App Store. Builds often failed on Apple's requirements, and she handled troubleshooting. She grew and became more valuable to the team. Build service name not recorded.
- Leadership approach (source: David, 2026-11-24): know each team member's strengths and weaknesses, lean on strengths, mitigate weaknesses, and give opportunities to develop the weak areas; regular check-ins are how he learns them.

## Pearson VUE

### Scope
- Education note: BYU-Idaho Computer Science coursework; degree not completed (source: personal recollection, 2026-10-16).
- Civil Engineering was also an area of study (source: David, 2026-11-30). Which school and when is not recorded; confirm before adding it to a resume.
- Software Developer, Senior Java Developer, and Engineering Lead, December 2009 through July 2021, immediately followed by the OCG role beginning in August 2021.
- Enterprise candidate-registration and client-facing systems supported by distributed Java services and modernized web application platforms.
- Worked closely with quality assurance engineers to structure and write tests, with a longstanding interest in QA and testability.
- Partnered with QA and development teams to improve accessibility (a11y), semantic correctness, and maintainability of web applications.
- Helped make page elements easier to identify in automated tests by using meaningful named attributes and stable selectors instead of brittle XPath expressions.
- Technical environment: Java EE, Spring, Spring Boot, Spring Data, Hibernate, JPA, OAuth2 (not recalled by David on 2026-10-28; don't use unless confirmed), AngularJS, Backbone.js, Node.js, Gradle, JBoss, TeamCity, Jenkins, Kubernetes, JUnit, Mockito, and PowerMockito.
- Much of the Pearson VUE work was performed on Microsoft Azure; Azure was used almost exclusively (source: personal recollection, 2026-10-19).
- CI/CD mostly used Jenkins; some Azure DevOps usage is believed but not confirmed (source: personal recollection, 2026-10-19).

### Accomplishments
- Progressed from software developer to engineering lead while delivering and supporting enterprise candidate-registration and client-facing applications.
- Led onshore and offshore development work and coordinated backlog readiness with business analysis, project management, quality engineering, and management stakeholders.
- Helped pilot rich-client JavaScript single-page application patterns backed by RESTful Java services and distributed service integrations.
- Helped establish Agile delivery, code review, automated testing, mentoring, and cross-team knowledge-sharing practices.
- Owned defect triage by prioritizing reported issues, assessing root causes, assigning work across teams, and implementing fixes and enhancements.
- Resolved complex multi-tier issues involving domain-object serialization, cross-tier proxy communication, RESTEasy error handling, and application-infrastructure behavior. David doesn't recall "cross-tier proxy communication"; don't use it unless he can explain it (2026-10-28).
- Tuned New Relic alerting and performance metrics, used New Relic and Splunk to troubleshoot reported user issues and resolve account problems, and added application signals for user-conversion and progress tracking to improve the overall user experience.
- Worked with architects to standardize REST practices, HTTP error-code usage, REST verbs, JPA patterns, and persistence-layer conventions.
- Pearson VUE scope (David, confirmed 2026-11-30): supported several applications and services (count unknown); high-volume candidate registration (no number known); government and healthcare licensing exams; applications handled candidate PII and health-related data; led production incident response across teams; maintained and modernized legacy Java applications; used an API gateway on Azure; completed OWASP security training (received, not given). Maven not recalled; Gradle is the confirmed build tool.
- Security practices, employer not specified (David, 2026-11-30): managed secrets and credentials, set up TLS/HTTPS certificates, encrypted sensitive data. Used AWS CloudWatch at OCG.
- Web application security: followed OWASP and WCAG guidelines at Pearson VUE. Prevented SQL injection (parameterized queries, ORM binding), escaped output against XSS, worked on authentication, session handling and CSRF protection, and fixed findings from security scans or penetration tests (source: David, 2026-11-30). Each item confirmed individually as Pearson VUE work, including both security scan and penetration-test fixes (David, 2026-11-30).
- Introduced and trained teammates on Mockito and PowerMockito testing and mocking practices.
- When the team moved to AngularJS and no one knew it well, had a large role in getting a weekly class off the ground, a collaborative team initiative working through tutorials with all the developers, and ran many of the lessons, before holding a team lead title. David doesn't recall who started it; don't claim he initiated or led it (correction, 2026-11-23). Others taught lessons and shared results from challenges. The team became much stronger in AngularJS and built camaraderie (source: personal recollection, 2026-11-05).
- Used Spring Boot for API services. Not full microservices (no service discovery), but followed microservice principles, with each service tightly scoped to a single action or domain (source: personal recollection, 2026-10-23).
- Kubernetes was used to automatically scale nodes based on traffic; the team was responsible for initial setup and tuning of each new application according to established templates (source: personal recollection, 2026-10-20).
- Participated regularly in on-call rotations and production release support (source: personal recollection, 2026-10-27).
- Experimented with pair programming, but the organization did not adopt it (source: personal recollection, 2026-10-29).
- Worked on WebNG and VTS (source: personal recollection, 2026-10-28).
- Front-end framework experience at Pearson VUE was AngularJS; no Angular 2+ experience (source: personal recollection, 2026-10-28).
- AngularJS and Backbone.js were likely part of the SPA pilot, but recollection is foggy; did front-end work in both (source: personal recollection, 2026-10-28).
- Integrated an SMS system for candidate notifications, including user opt-in and mobile phone number entry (source: personal recollection, 2026-10-20; confirm level of ownership).

## Previous Employers

### HSBC (dates and title not yet recorded)

- Worked on XML-to-PDF generation (source: David, 2026-12-01). Role, dates, tools and what the documents were are not yet recorded; confirm before using.

Add one section per employer. Capture:
- Business context and product scope
- Role and level of ownership
- Technologies and tools
- Projects delivered
- Problems solved
- Metrics and measurable outcomes
- Leadership, collaboration, and stakeholder examples
- Evidence source: resume, performance review, project record, or personal recollection

## Side Projects

### WorkMan: field operations for traffic control companies (2026, in progress)

Verified from the repository on 2026-12-01 unless marked otherwise.

- Purpose: the office builds a job from a standard lane-closure kit; the crew's phone gives a truck load list in loading order, a setup sequence, a take-down list that will not close while a sign is still on the road, and a record of who released the closure and when. A placement guide counts down the distance to each sign and calls it out, so the crew can set up while driving with traffic (built and tested, not yet committed).
- Built on David's construction-industry background at OCG (source: David, 2026-12-01).
- Stack: TypeScript monorepo; NestJS API; React web app that installs on a phone and works without signal (on-device store and outbox); PostgreSQL with SQL migrations; one Docker image.
- Architecture: multi-tenant SaaS. Every company-owned row carries a tenant ID enforced by PostgreSQL Row-Level Security; the API connects as a role that cannot bypass the policies; each request sets the company inside a transaction; a test fails if a new table is missing the policy. Company comes from the host name, with per-company branding.
- Shared job rules: one TypeScript module decides which step a job is on, what blocks the next step, and what each crew action does. The phone runs it for instant feedback and the server runs the same code as the authority.
- Roles (admin, office, crew), module entitlements, equipment, trucks and people catalogs, printable load sheets.
- Quality: unit tests for the job rules and tenant isolation; an end-to-end check drives the full crew flow in a real browser; a ten-minute customer demo script.
- Status: Phase 1 complete 2026-11-17. Not deployed; GPS tested only with emulated positions, not yet on a road. About 5,600 lines.
- Built with AI coding agents (AGENTS.md and a living plan document). David's exact split of design versus agent-written code is not recorded; describe it as designed and directed by David, built with AI coding agents, unless he confirms more.

### Clean Cuts for VLC (2026, public on GitHub)

Verified from the repository on 2026-12-01.

- A free VLC add-on that skips marked scenes, mutes swear words as they are spoken by reading the subtitle file, masks them in subtitles, and lets viewers mark scenes while watching. Filters can be exported and shared through a community library, and they line up automatically even when another copy of the video has slightly different timing.
- Written in Lua as three parts: a VLC extension window, a background interface script that checks the playback position 20 times a second, and a shared module (filter files, subtitle parsing, word matching, auto-alignment, file hashing, online search). Reads selected embedded MKV subtitles.
- Installers for Mac, Linux and Windows (shell and PowerShell) that back up VLC settings and support uninstall.
- Tests: Lua unit tests, extension tests, and headless playback checks with generated media (Python). About 2,650 lines.
- Public repository: github.com/greentree8/vlc-clean-cuts. First commit 2026-11-22.

## Evidence Rules

- Use exact metrics when documented.
- Label estimates as approximate.
- Do not convert commit counts into business impact claims.
- Keep repository scale metrics as supporting context, not as the primary accomplishment.
- Mark recollections that need confirmation before using them in a final resume.
