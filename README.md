# myChurch

A church website and ministry management platform combining public-facing content with tools for members, worship planning, events, church business, and administration.

Built with Laravel, React, TypeScript, Inertia.js, and Tailwind CSS.

> **Beta:** Features are actively being refined. Available integrations and access-control behavior depend on the installation's configuration.

## Overview

myChurch brings church information, communications, schedules, service planning, membership records, and meeting minutes into one application. Its public website serves visitors and members, while the staff workspace organizes internal responsibilities and records.

The project is intended to reduce reliance on disconnected tools and manual processes without treating every ministry responsibility as an administrative account.

## Features

### Public website

- **Welcome page:** Church information, upcoming schedules, and current or most-recent published service information.
- **Home carousel:** Announcement and Event highlights, custom content cards, and schedule-based fallbacks, with publication and date filtering.
- **Public announcements:** Published notices, upcoming announcements, and Important Notes.
- **Public Events:** Event listings and detail pages with public descriptions, dates, locations, and participation options.
- **Service pages:** Public service information and approved bulletin PDFs or presentation downloads.
- **Recordings and livestreams:** YouTube embeds and a browsable past-services archive.
- **Public calendar:** Recurring and one-time schedule information, with eligible Service and Event entries.
- **Visitor forms:** Contact messages, prayer requests, donation checkout, and account-access requests.
- **Information pages:** About, Directions, Help, and Terms & Privacy.

### Personal account area

- **Member home:** Personal giving summaries and upcoming Event sign-ups.
- **My Giving:** Donation history, totals, and printable giving statements.
- **Event participation:** Review sign-ups and manage party sizes, volunteer selections, item commitments, or cancellation through account and email links.
- **Account settings:** Display name, email, password, appearance, and notification preferences.
- **Personal notifications:** Unread counts, notification history, read status, and dismissal.

### Accounts, roles, and user management

The role-based permission model separates account type from ministry responsibilities:

| Account type | Access model |
|---|---|
| Public User | Public pages and personal account features; assigned roles do not activate staff access. |
| Church User | Staff dashboard and role-granted operational features; administrative settings and account administration remain restricted. |
| Admin | Membership and administrative settings access, with other operational access supplied by assigned roles. |
| Super Admin | Protected system administration account; private pastoral notes still require a separate grant. |

- **Shared member roles:** Assign multiple roles, such as Treasurer, Volunteer, Worship Team, or AV Team, to a member.
- **Linked accounts:** A member may have at most one linked user account, and a user may link to at most one member. Linked accounts inherit that member's roles; unlinked accounts use direct role assignments. Existing duplicate links must be resolved before applying the one-account-per-member migration.
- **Custom roles:** Create named responsibilities with descriptions and optional permissions. A role can exist without granting application access.
- **Granular permissions:** Separate viewing, creation, editing, deletion, publishing, and specialized operational actions.
- **Controlled role administration:** Super Admin management with limited, explicitly delegated Admin role editing.
- **Accounts workspace:** Searchable, paginated accounts with account-type and role filters, permission sources, and access-change previews.
- **Access Requests:** Review pending requests and their approval or denial history.
- **Invitations:** Send, edit, resend, expire, and revoke registration invitations. Invitations create Public User accounts, not automatic staff access.
- **Authentication:** Email-first sign-in does not disclose account status. Existing members request a time-limited email setup link; approved invitations also provide a setup link. New accounts start as Public Users, and email verification is required for personal settings and APIs. Password resets and password confirmation are available.

After deploying the signup security changes, verify email delivery and reissue outstanding invitations using the admin resend action to invalidate previously exposed links.

Role enforcement is configurable, and legacy access compatibility remains available. Role-based access summaries are labeled as previews when enforcement is disabled.

### Staff dashboard

- **Permission-aware overview:** Relevant message, prayer request, member, access-request, and invitation summaries.
- **Upcoming activity:** Calendar entries and authorized Service or Event information.
- **Church business:** Next board meeting information, recent minutes, saved drafts, and pending Event approval requests.
- **Quick navigation:** Links into the associated records and workflows.

### Congregation and leadership

- **Member records:** Names, contact preferences, household details, membership dates, birthdays, anniversaries, and notes.
- **Care and safety information:** Emergency contacts, allergies or additional needs, and security-clearance records.
- **Member directory:** Search, role and status filters, expandable details, and customizable printing.
- **Church Status:** Active, Inactive, Transferred, or Deceased; status is separate from account access and board appointment.
- **Role assignments:** Shared responsibilities managed from Members or Users.
- **Board appointments:** Appointment controls with membership-duration eligibility.
- **Board Rules:** Minimum eligibility in days or calendar months, including a zero waiting period; changing the rule does not automatically remove sitting members.
- **Leadership hub:** Access to Users, Roles & Permissions, Board Rules, and authorized leadership functions.

### Worship services and planning

- **Service records:** Named, dated planning drafts with an optional start time and pastor (a member or a guest), including multiple services on the same date. The pastor picker starts with members carrying a Pastor role, with options to browse all members or enter a guest; assignments do not grant access. New service and series forms default to the next future Site Profile service weekday (never today) in the application timezone, and the configured service time. Dates and times can be changed; missing or invalid weekday settings leave the date blank with a warning. Existing service dates and times are not changed. Start blank or preview and select placements and tasks from a template or another service; importing another service offers placements only or placements with their items. A selected member's name is saved with the service so it remains visible if the member is removed. Start-time changes update the linked calendar entry without changing its publication state.
- **Service order:** Add and reorder flow items, link songs, record durations, track readiness, and assign responsible members, including members without accounts. A titled song group is one order block; its songs retain individual responsibilities and can be reordered or moved between groups. Removing a group offers either keeping its songs or explicitly removing them. Group readiness reflects its songs, and unassigned counts include individual song responsibilities. Move items up or down, or directly to a numbered position; stale order changes are rejected for review. Each item can have a reference, source or version, and details; scripture items identify the reference and translation. These details appear in the internal summary and in Word drafts when the item is selected. Shared preparation notes remain separate and are excluded from Word drafts.
- **Planning workspace:** Navigate through Overview, Service, Team, and More; service-order items and preparation tasks show compact summaries with expandable editors. Service-order item and song forms close after a successful save, but remain open on errors. Existing section links remain available.
- **Preparation tasks:** Separate checklists with due dates, member assignees, progress states, and overdue summaries.
- **People and responsibilities:** Group work by member, filter personal assignments, and record acceptance or decline for assigned items and tasks. Once answered, use Change response to revise it; reassignments reset the response. A linked account can respond or update its member's work when it has service-view access; planners can respond on a member's behalf. Assignments do not grant access or automatically send email. A planner can email one member's current assigned order items, tasks and message preparation to their member-record email, or print individual or combined responsibility sheets; private notes are excluded. Mail delivery requires a configured mail transport.
- **Message planning:** Review shared title, speaker, readings, summary, outline, and series-part details; expand the editor to make changes. Choose a linked member as speaker or enter a guest name, including when planning a series. A linked speaker's current name appears in planning and new public reviews; published snapshots do not change until republished. If the member is removed, the name saved when the speaker was last selected or saved remains. Existing speaker names are not automatically linked. Assign preparation separately to a member, including someone without an account; selecting a speaker does not assign preparation. Assignments do not grant access or automatically send email. Member choices show current church roles; matching names and roles include a directory identifier where available, and indistinguishable records must be updated before they can be newly selected. Authorized viewers can open separate private pastoral notes from the Message section.
- **Series:** Group services and preview a batch before creating it. Edit each draft's name, date, time, pastor, and shared message details, or leave fields following the common defaults. Message details are shared with service-plan viewers, not private pastoral notes. In a service workspace, expand the series actions to link, change, or create a series.
- **Imports and templates:** Open "Import or use a service template" on a service's overview to reuse selected service-order placements and preparation tasks, or build templates from scratch in the Service templates library. Bulk selection is available for each group, up to 200 placements and 200 tasks at a time; when creating a service from a larger source, only the first 200 in each group are initially selected. For each source-service item, choose Skip, Placement only, or Placement and content; bulk actions set the mode for selected items, with individual overrides. Content includes item references, sources, details, and linked songs, but not assignments, preparation notes, attendance, or confirmed usage. Reordered or edited source items require a refreshed preview. Placement-only templates, including song groups and their individual song placements, can be created and edited directly and save reusable labels and timing, not specific service content or song links; older templates remain stored but apply generic placements until explicitly updated from a service. Select a song in an existing song placement without changing confirmed CCLI usage.
- **Related content:** Review linked Announcements and Events and expand the actions to link more or create a draft announcement, without automatically publishing them.
- **Attendance:** Record service totals and optional category counts.
- **Bulletin & slides:** Find the Word draft, saved Word/PDF files, and Canva exports together under More. Choose a Word layout, select content, then preview the selected text and download the editable draft. The preview does not show the finished layout or text already present in an uploaded template; review the downloaded document before sharing. The download is not saved or published and does not record song usage. Service editors can save separate Word or PDF files for review; files are not converted automatically. Word files stay private, while reviewed PDFs require explicit approval and an enabled public service page to be public.
- **Planning printouts:** The internal printable service summary is separate and includes service-order and preparation-task responsibilities. Service-order items are unnumbered in the summary and Word drafts. For grouped songs in Word drafts, selecting a song also includes its group heading, but not other songs or their lyrics. Bulk-selecting draft content can include draft announcements and private events, so review it before sharing.
- **Word document templates:** Template managers can open Manage Word templates from the Word draft to upload reusable `.docx` layouts. Service editors can select a layout and populate its listed `{{placeholder}}` tags with explicitly selected content. Dates and times in generated documents use the browser's locale. Unselected fields are blank; template text, images and hidden content are retained, so review the template and resulting file before sharing. Uploading or removing a layout does not change existing drafts, service-order templates or approved files.
- **Private pastoral notes:** Encrypted notes with separately managed access, distinct from shared planning notes.
- **Canva exports:** Review saved files and expand the export action to start a bulletin PDF or slides PowerPoint export. Approve or withdraw public availability separately.
- **Public service pages:** A service publisher reviews the service details, approved files, and selected order titles, message details, series name and part, links to other enabled public services, and linked public announcements and events. Publish page saves the reviewed snapshot and makes the page visible together; later planning changes require an update. Service name, date and time changes appear immediately on a visible page. The page can be hidden separately, and streaming and file approvals remain independent. Enabled past pages remain in the public service list. Events remain upcoming through the end of their final calendar day in their own timezone, and newly reviewed snapshots display their date range. Older snapshots without an end date continue to show only the reviewed start date. From the day after a service date in the application timezone, previously published announcements and events remain in its history even after expiry or completion. Previously selected expired items are retained on republish unless explicitly removed, including while still hidden on current or future service pages. Items previously removed from a snapshot cannot be recovered automatically. Announcements and events are always hidden if withdrawn, deleted or unlinked; events are also hidden if cancelled, private, or in a non-public, inactive or deleted category. Series links disappear if a linked page is hidden or either service leaves the series. Series descriptions and event internal details stay private. Song groups stay together. Planning notes, assignments, attendance, and lyrics are excluded.

### Songs and CCLI usage

- **Song library:** Compact Library, Books, Usage, and Settings views. Add songs directly or while planning a service; search titles, writers, CCLI numbers, books, hymn numbers, and arrangements. Favorites and recently used songs help with selection. Optional details stay collapsed. Page numbers are no longer used.
- **Books:** Set up a book and edition independently of songs. The book is immediately available in song forms, including an inline Add book action for library managers. A song can have different hymn numbers in multiple books; a newly assigned book/number cannot conflict with another saved song. Archive books or songs without removing existing service links or usage history.
- **Imports:** Download the CSV template, upload up to 200 UTF-8 rows (2 MB), preview, select rows, and confirm before saving. Use semicolons between Scripture references. Existing matches are identified; a failed import saves no partial rows. CSV lyric permissions start unreviewed. An optional starter preview contains three specific [Open Hymnal](https://openhymnal.org/) public-domain versions with lyrics, credits, and source links; the importer must review their US status. Adding a book does not retrieve its contents automatically.
- **Service song planning:** Use the shared song form and book/writer suggestions when adding or filling a placement. Creation requires song-creation access; linking existing songs does not. Select a key (a planning note, not automatic transposition), a Scripture reference, and verses or repeated chorus sections per placement without changing the library's defaults. Linked titles follow library renames unless the placement has a custom title. Stale song and placement edits are rejected.
- **Lyrics and files:** Save church-supplied lyric text, using optional `[Verse 1]` / `[Chorus]` headings or blank-line sections. Private PDF, DOCX, TXT, and PPTX uploads are limited to 20 MB. PDFs can be reviewed; Office files can be downloaded. TXT imports open an editable preview and never overwrite lyrics automatically. PDF/Office conversion and OCR are not included. Lyric edits clear output permissions unless explicitly re-confirmed; changed section headings/counts reset placement section choices to the song's defaults.
- **Permissions and output:** Record the source, rights type, copyright notice, and permitted print/in-house-screen uses. CCLI-covered songs also require writers, a song number, and a current church copyright license in Song settings. Unreviewed or expired permissions block new slide/sheet output and exclude lyrics from printable service and Word-draft payloads. These checks record church review; they do not verify CCLI coverage or grant rights. Permission evidence stays private; output carries song credits and copyright notices.
- **Slides and song sheets:** Browser presentations start with credit slides and wrap lyrics into at most four lines of 44 display columns per slide. Arrow keys navigate; B blacks out the screen. Print individual song sheets or a selected worship-team packet with optional service order, references, and text sizing; Save as PDF uses the browser. Viewing, printing, and importing do not record usage automatically.
- **Public worship:** In a service's Public page review, explicitly select song titles and selected Scripture references for the worship block beneath its livestream. Only the published snapshot appears; edits require republishing, and hiding the public service page hides the block. Lyrics, song files, keys, and private team or permission notes are never included. Scripture references only are supported; no Bible-text provider or synchronized public slideshow is connected.
- **Usage tracking:** Separate print, digital, and streaming counts with dated usage history.
- **Usage review:** Confirm or correct service-linked records and record manual print or digital usage.
- **Printing:** Prepare song and usage summaries. Users with song-library access can opt in to lyrics separately for each item in the internal printable service summary or Word draft; selecting all draft content does not select lyrics. Printing and generating a draft do not record song usage or publish lyrics.

Usage tracking supports church recordkeeping; it does not automatically submit licensing reports to CCLI. Usage can be filtered and exported as CSV. SongSelect integration and automatic reporting require separately approved access and are not implemented.

Deploy with the normal safe migrations. The song-library migration preserves meeting minutes and existing songs/service links, backfills book entries, and removes only the obsolete song page-number column. No database reset is required. Library print permissions default to unreviewed for existing songs.

### Events and participation

- **Event planning:** Titles, categories, dates, times, timezones, locations, lifecycle states, and audience settings.
- **Planning guides:** Reusable templates with configurable fields.
- **Public content:** Separate public descriptions and locations from internal planning information.
- **Tasks and notes:** Assigned work, due dates, progress, planning notes, and recorded decisions.
- **Participants:** RSVP status, party sizes, attendance counts, and volunteer assignments.
- **Guest sign-ups:** Email confirmation, self-service management links, and cancellation.
- **Volunteer and item commitments:** Public sign-up options for designated roles and requested supplies or contributions.
- **Tracked items:** Target and recorded quantities for supplies, attendance, donations, costs, or other needs.
- **Expenses:** Vendors, categories, amounts, payment and reimbursement status, and receipt attachments.
- **Approval workflows:** Approval requests, eligible-voter lists, online or manually recorded ballots, tallies, and Minutes-linked ratification.
- **Publication:** Independent publishing controls and calendar projections.
- **Reminders:** Scheduled email reminders for eligible confirmed participants within the upcoming 24-hour window.
- **History:** Event changes and related planning decisions.

### Calendars and announcements

- **Calendar views:** Browse one-time events, reminders, and recurring schedules with 12-hour AM/PM time labels. Calendar and recurring-section guidance is available through their help icons instead of a separate instruction box.
- **Recurrence tools:** Create and edit weekly, monthly Nth-weekday, or yearly same-date schedules, repeating every 1-12 weeks/months/years. Choose a start date to anchor the pattern and preview the next three dates before saving. Changing notes or times preserves that anchor. Monthly patterns skip months without the chosen fifth weekday; February 29 yearly schedules skip non-leap years. Existing schedules retain their dates and patterns. Deploy with the normal safe migrations to add the recurrence frequency and widen schedule timestamps for dates beyond 2038; no database reset is needed.
- **Series end dates:** Optionally set an inclusive end date; leave it blank for an open-ended series. Previews, admin and public calendars, dashboard listings, and printouts honor the cutoff.
- **Occurrence exceptions:** From a recurring schedule's **Exceptions** button or a calendar occurrence's **Change this occurrence** action, skip one original date or reschedule it with its own optional times. The new date must stay within the series start/end dates; moving to the same date changes only the times, and blank time fields mean no time. Restore an exception to reinstate the original date and series times. Series edits that would invalidate an exception are rejected until that exception is restored. Deploy the additive recurrence end-date/exception migration with `php artisan migrate`; no existing occurrences are removed.
- **Schedule coordination:** Visibility settings, responsible users, and Service or Event references.
- **Public display:** Publication-aware calendar and carousel content, separate from internal planning notes.
- **Calendar printing:** Select schedule categories and display options.
- **Announcements:** Create, edit, publish, and delete notices with display dates and expiry.
- **Service associations:** Link announcements to services and include authorized content in planning printouts.

### Church minutes

- **Structured meeting workflow:** Meeting details, attendance, officer roles, agenda, reports, business, and adjournment.
- **Drafts:** Save work in progress and continue from the last step.
- **Editor locks:** Coordinate editing and protect against conflicting updates.
- **Board check-in:** Snapshot the appointed roster and record attendance without rewriting earlier meetings.
- **Business records:** Ordered agenda items, updates, carry-forward business, statuses, and Event approval references.
- **Motions and votes:** Yes/no totals, named abstentions and recusals, vote guidance, and informational quorum status.
- **Meeting approvals:** Record approval of previous regular or special meeting minutes.
- **Documents:** Treasurer's reports and supporting business attachments with private downloads and restoration.
- **History:** Revisions, protected-change reasons, deletion, and restoration.
- **Next meeting:** Link meeting schedules and dashboard summaries.
- **Printing:** Official reading/signature copies or notes copies with writing space.

### Donations and giving

- **Donation checkout:** Public giving with fund selection and configured PayPal, Stripe, or Square gateways.
- **Fund management:** Names, descriptions, active status, and display order.
- **Donation dashboard:** Transaction history, donor information, payment status, and giving totals.
- **Payment verification:** Saved checkout identity, expected amount and currency, and duplicate-payment protection.
- **Receipts:** Email receipts following successful payment completion.
- **Giving statements:** Personal donation histories and printable donor summaries.
- **Administrative protections:** Separate gateway/fund management from donation viewing; completed gifts cannot be deleted through the record-removal action.

Payment reconciliation currently supports USD. PayPal includes verified capture webhooks; Stripe and Square completion relies on checkout returns. Automated refunds, chargebacks, and abandoned-checkout reconciliation are not included.

### Communications and notifications

- **Contact inbox:** Search and filter messages, open details, track read/unread and replied status, mark spam, delete records, and print selected messages.
- **Prayer List:** Review requests, accept them for sharing, mark fulfillment, view submission details, and customize printouts.
- **In-app notifications:** Paginated history, unread counts, periodic refresh, read controls, and dismissal.
- **Delivery preferences:** Dashboard, email, both, or no delivery for supported notification categories.
- **Event activity:** Notices for publishing and participant changes, plus assigned Event tasks, subject to current recipient access.
- **Transactional email:** Invitations, contact receipts, Event confirmation/management messages, RSVP reminders, and completed-payment receipts.
- **Login risk alerts:** Administrative notices for detected risk signals.

### Settings and presentation

- **General Settings:** Church name, address, contact details, service times, and social links.
- **About content:** Public introductory text and beliefs.
- **Branding:** Application logo, print header, and public banner images.
- **Maintenance mode:** A public-facing maintenance screen.
- **Integration settings:** Payment gateway configuration and streaming integration status.
- **Personal preferences:** Profile, password, appearance, and notification settings.

## Integrations

| Integration | Current functions |
|---|---|
| YouTube | Embedded livestreams and recordings; live/offline state tracking through signed streaming webhooks and manual controls. |
| Canva | Connected-account PDF and PowerPoint exports with private review and independent publication approval. |
| PayPal | Checkout, verified payment completion, signed return/cancel links, and verified capture webhooks. |
| Stripe and Square | Checkout and verified completion through signed return links. |
| Email | Invitations, receipts, Event participation messages, reminders, and supported notifications. |

The application stores video references and stream metadata, not hosted video files. Canva exports are initiated explicitly rather than automatically synchronized with design changes. Integration delivery requires the corresponding services to be configured.

## Security and privacy

- **Server-side authorization:** Explicit endpoint requirements and record policies, with permission-aware controls in role-based mode.
- **Administrative boundaries:** Separate system settings, account administration, operational roles, and private pastoral access.
- **Encrypted data:** Selected member, contact, participation, credential, and pastoral-note fields use application-level encryption.
- **Protected documents:** Private file access checks and cache protections, separate from intentionally published Service files.
- **Signed integrations:** Signature validation for streaming/payment callbacks and token-protected participation links.
- **Public form protection:** Rate limits, validation, and honeypot checks on supported forms.
- **Security and audit records:** Public/admin activity logging, access changes, board appointments, and workflow history.
- **Login risk scoring:** Repeated failures, device changes, and optional geographic signals with configurable retention and alert thresholds.

File access protection does not imply that uploaded files themselves are encrypted. Publishing, payment verification, and email delivery are distinct operations.

## Technology stack

| Area | Technologies |
|---|---|
| Backend | PHP 8.2+, Laravel 12, Eloquent ORM |
| Frontend | React 19, TypeScript 5, Inertia.js 2 |
| Build tooling | Vite 8, Laravel Vite plugin |
| Styling and components | Tailwind CSS 4, shadcn/ui, Radix UI, Headless UI, MUI |
| Icons and interaction | Lucide, React Icons, React Datepicker, React Easy Crop |
| Routing and authentication | Laravel routing, Ziggy, session authentication, Laravel Sanctum |
| Data and storage | Configurable Laravel database connections; SQLite default; Laravel filesystem storage |
| Content protection | Laravel encryption and HTML Purifier |
| Background facilities | Laravel scheduler, queues, mail, and notifications |
| Backend testing | Pest, PHPUnit, Mockery, isolated SQLite and test storage |
| Frontend testing | Node.js test runner, React server rendering, Vite |
| Code quality | TypeScript checks, ESLint, Prettier, Laravel Pint |

## Project structure

| Location | Purpose |
|---|---|
| [app/](app/) | Controllers, models, policies, services, mail, notifications, and console commands |
| [resources/js/](resources/js/) | React pages, shared components, layouts, hooks, and frontend utilities |
| [resources/views/](resources/views/) | Blade application and email templates |
| [routes/](routes/) | Web, account settings, API, and scheduled-command definitions |
| [database/](database/) | Migrations, factories, and seed data |
| [config/](config/) | Application, integration, storage, and security configuration |
| [tests/](tests/) | Backend workflows, authorization regressions, and frontend rendering tests |

## Project status

myChurch is an actively developed beta. This README describes implemented features and their current scope, not a deployment guide or a claim that every integration has been verified in a live environment.
