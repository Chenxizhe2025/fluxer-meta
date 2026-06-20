# Events / Calendar Mobile Design

This package addresses the mobile design input requested in fluxerapp/fluxer-meta#3.

## Contents

- `index.html` - static mobile prototype and design review page.
- Mobile screens for the community calendar channel, event details, create/edit flow, My Journal calendar, external guest join, password-protected VC access, and admin safety review.

## Design Coverage

### Community Member

- Calendar channel appears above rooms as a first-class channel.
- Event cards show local time, location access, RSVP state, attendee preview, and ongoing/ended status.
- Event detail opens as a bottom sheet so mobile users keep channel context.
- RSVP can be toggled from both the community calendar and My Journal.
- One hour and five minute reminder states are represented in notification copy and event metadata.

### Event Creator

- Create/edit flow is split into mobile-sized steps: basics, schedule, location, recurrence, access, and review.
- Creator is automatically marked as attending and can later remove their own RSVP without deleting the event.
- Existing VC/link channel locations are selected from an access-aware picker.
- Password and temporary guest access are visible as optional advanced controls.

### External Guest

- Export flow separates "calendar subscription" from "single event invite".
- Temporary guest join screens cover early, live, password-required, and expired states.
- Temporary accounts are clearly labeled and restricted to the event voice channel.
- The post-call conversion prompt offers full account creation and friend request to the event exporter.

### Moderation And Safety

- Mobile admin review shows event creator, edit history, attendees, temporary accounts, password state, and channel access.
- Events and calendars are treated like channels for admin browsing.
- Audit log copy identifies event creation, edits, RSVP changes, temporary account creation, and external export actions.

## Interaction Decisions

- Use bottom sheets for event detail and lightweight status changes.
- Use full-screen flows for event creation and admin review because those forms need validation and audit context.
- Keep the "I'm Going" button sticky in the detail sheet to avoid scroll hunting.
- Show inaccessible locations as disabled rows with explicit access copy instead of hiding them.
- Let temporary guest links remain stable, with time and password gates determining the join outcome.

## Implementation Notes

- Store personal calendars on the user's home instance.
- Treat exported calendar URLs and one-off event invite URLs as separate resources with separate revocation/audit trails.
- Temporary accounts should be cookie-backed, event-scoped, and admin-visible.
- Event reminders should be generated from the attendee's local time zone while the event source keeps canonical UTC timestamps.
- Admin and bot APIs need parity for create, edit, delete, RSVP, export, temporary guest, and moderation actions.

## Open Questions

- Whether recurring event edits create future-only changes or rewrite the full series.
- Whether event password changes invalidate existing external invite links.
- How long completed event attendee records remain visible in mobile admin views.
- Whether personal My Journal calendar should include inaccessible community events after a user loses channel access.
