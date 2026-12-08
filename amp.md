# Association Management Platform

I built and maintain the Association Management Platform (AMP) so a student association can run its website and day-to-day operations from the same system. The Polish Student Association Groningen (PSAG) is its first production client. The event a committee prepares is the one members register for, organisers check people into, and the board sees in its reports.

[Launch demo](./amp-demo.html) · [Visit PSAG’s production website](https://psag.nl/)

## The public PSAG website

Visitors can find upcoming events, search the event archive, browse the calendar or programme, learn about the board and committees, and apply to join. The site also publishes documents, advisor profiles, photo galleries, a moderated sticker map, and community guides and FAQs.

Editors can compose, preview and publish pages, arrange homepage sections, and control where pages and documents appear. Members can submit Wiki contributions and questions. Editors can request changes, publish revisions, or restore an earlier version. PSAG’s branding, legal pages and site settings are configured for its installation.

![The live PSAG homepage with its stork illustration and links to join or find an event](assets/research/amp/psag-home.webp)

*Live PSAG homepage with the association’s own branding and content.*

![The live PSAG events page with ticket links, archive access and an upcoming pierogi workshop](assets/research/amp/psag-events.webp)

*Published events, ticket access and the archive on psag.nl.*

![The live PSAG monthly calendar with published events](assets/research/amp/psag-calendar.webp)

*The same association programme displayed on the public calendar.*

## From event draft to attendance

A committee organiser drafts an event, adds artwork, specifies who can attend, and sets ticket prices and capacity. The board reviews and publishes it to the website and calendar. Members and eligible guests can then book free or paid tickets. Guests can recover receipts, and staff can issue tickets for offline or door sales.

At the venue, an organiser scans the ticket QR code or enters the code manually. AMP validates the ticket and records attendance. Eligible member check-ins can award points, and organisers can reverse a mistaken check-in while preserving the record. The screenshots below follow one fictional booking through the same server-backed application PSAG uses.

![The Friday Social event editor with publishing, ticket and attendance controls](assets/research/amp/event-editor.webp)

*The organiser sets the event details, audience and ticket rules in the event workspace.*

![Friday Social’s registration panel showing a confirmed General admission booking](assets/research/amp/event-booked.webp)

*After booking, the member sees their status on the event page.*

![An active Friday Social ticket with a check-in QR code in the member portal](assets/research/amp/member-ticket.webp)

*The ticket stays in the member’s portal until they need it at the door.*

![The organiser’s check-in screen confirming that the fictional member was checked in](assets/research/amp/scanner-confirmed.webp)

*Entering the code from that ticket records the member’s attendance.*

## Membership and the member portal

The board reviews membership applications, manages membership periods, fees, renewals and benefits, and can invite, import or export members. Members can activate or recover their accounts and manage their profile and account settings. The board can look up membership and participation history under scoped access.

The member portal brings together the digital membership card, benefits, personal calendar, registrations, orders, tasks, points and notices. Members can use attendance points in the rewards shop. The platform also supports transactional email, opt-in web push and links for WhatsApp onboarding. The web app adapts to phones and supports installation with a limited offline fallback.

![The My PSAG dashboard showing a fictional member’s membership status, points, tickets and upcoming events](assets/research/amp/member-dashboard.webp)

*My PSAG brings the member’s current status and next actions into one place. This account uses fictional records.*

## Committee and board workspaces

Committees can plan programmes, schedule recurring meetings, record attendance, publish minutes and decisions, and assign follow-up tasks. The board manages committee terms and assignments and delegates access to specific tools. For example, an organiser can run check-in while the board retains authority over publication.

Workspaces also support committee folders and ZIP downloads, personal storage with revocable sharing, event galleries, archives and restores. Administrators manage storage quotas and capacity and can review protected activity records. Support reports can be routed to an issue tracker when configured.

![The Manage PSAG dashboard with finance, programme and membership tools](assets/research/amp/manage.webp)

*The Manage workspace gives staff access to the tools available to their role.*

![The AMP content workspace with page creation and About and Community settings](assets/research/amp/content.webp)

*Editors manage published pages and where they appear on the website.*

![The committee meetings workspace showing scheduled planning meetings](assets/research/amp/meetings.webp)

*Organisers can move from a meeting schedule to agendas, attendance, minutes and tasks.*

![The AMP storage workspace with shared boxes, personal boxes, archives and allowances](assets/research/amp/storage.webp)

*Shared and personal files are managed alongside committee storage allowances.*

## Payments, merchandise and reporting

Paid tickets and merchandise use Stripe Checkout. AMP uses signed payment callbacks to confirm purchases, issue tickets or order receipts, and keep the finance ledger in sync. Finance staff can review refunds, reconcile card payments against provider records, and reconcile offline and door sales. Merchandise has variants, stock and collection status. The rewards store tracks stock and debits points when members redeem items.

The board can analyse membership, sign-ups, registrations, attendance and payments and export data for reporting. Check-in feeds participation reporting directly from the registration it was recorded against.

![The Association analytics workspace with membership counts, filters and event and payment tabs](assets/research/amp/analytics.webp)

*The board can track participation and membership from records already created in the platform. This view uses synthetic figures.*

## Architecture and operations

AMP runs as one configured installation per association. The web app uses TypeScript, React and TanStack Start on Node. Better Auth manages sessions, and server-side checks govern access to records and actions. SQLite keeps membership, registration, finance, history and queued delivery records. Media can live on disk or in S3-compatible storage.

A separate worker picks up delivery jobs and records their status. I maintain the Docker Compose deployment behind Caddy, with versioned container releases, explicit schema migrations, health checks, telemetry, maintenance controls and encrypted backup and recovery. The recovery tooling covers both SQLite snapshots and private media.

![AMP runtime diagram showing browser requests through Caddy, the web process and SQLite, signed Stripe webhooks, and the delivery worker.](assets/research/amp/architecture.svg)

*The web process records event publication, registration and check-in in SQLite. It verifies Stripe webhooks before issuing paid tickets. A separate worker reads delivery jobs from the same database and stores the results.*

## Try AMP

Launch the browser demo as a visitor, member, committee organiser or board publisher at the fictional Lumen Campus Society. You can try publishing an event, booking a ticket and checking it in. The demo stores changes in your browser and simulates payments and message delivery. [See the demo capability guide](./tools/amp/coverage.html).
