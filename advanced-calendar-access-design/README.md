# Advanced Calendar Access Design

Proposal for [issue #22](https://github.com/fluxerapp/fluxer-meta/issues/22): join-by-link VCs, temporary accounts, and password-protected VCs for calendar events.

This package is intentionally narrower than the full calendar product spec. It defines the access layer that lets an event link safely admit existing Fluxer users, community outsiders, and zero-email guests during the event window.

## Included prototype

- [`index.html`](index.html) is a static, responsive prototype covering the organizer setup panel, guest join page, in-call temporary-account state, expired link state, and moderator audit view.

## Product model

An event voice link is a time-bound access grant attached to a calendar event location.

- Existing community member: opens the Fluxer client directly if the member can see the linked VC.
- Existing Fluxer account outside the community: joins the community when the linked channel is open to everyone; otherwise gets temporary VC-only access for the event window.
- Guest without an account: enters a display name, optional event password, and receives a temporary account scoped to that single VC.
- Expired or early link: lands on a stateful page explaining when access opens or that the event is over.

## Core flows

1. Organizer creates or edits an event and enables external access.
2. Organizer chooses whether guests can join with a temporary account.
3. Organizer optionally adds a password that applies only to temporary guest access.
4. Fluxer generates a signed event voice link with an event id, channel id, access mode, and expiry.
5. Guest opens the link.
6. Server evaluates event timing, password requirement, account status, community/channel permissions, and abuse state.
7. Guest enters the VC muted and camera off by default.
8. When the event ends, the temporary account can remain in the active call but cannot rejoin after leaving.
9. On hang-up, the guest is invited to convert the temporary account into a full account and friend the link exporter.

## Required states

| State | Guest surface | Server behavior |
| --- | --- | --- |
| Too early | Event countdown and reminder CTA | Reject VC token minting until start time |
| Password required | Name + password form | Rate limit by event link and IP hash |
| Wrong password | Inline error, keep event context visible | Increment failed attempt counter |
| Active event | Join CTA, opens client when installed | Mint temporary VC grant until event end |
| No client | Browser call fallback or install prompt | Keep guest token scoped to event VC |
| Event over | "Event is over" page with exporter name | Reject new grants and destroy unused temporary sessions |
| Guest left after event | Account conversion prompt | Prevent rejoin with old temporary grant |
| Moderator lock | "Link paused by moderators" | Reject all temporary grants until unlocked |

## Temporary account constraints

- No email, phone, or password required before entering the event.
- Cookie-backed session expires at the event end plus a short cleanup grace period.
- Can read and send text-in-voice messages.
- Cannot upload images, media, files, or embeds.
- Cannot DM, friend, join other rooms, search users, or edit community profile.
- Always displays a temporary badge in the client and admin views.
- Emits audit events for creation, join, leave, failed password, moderator lock, and conversion.

## Password behavior

The event password protects temporary guest access only.

- Existing members still rely on normal channel permissions.
- Password can be set, changed, or removed by the event owner or users with manage events permission.
- Changing the password invalidates unused temporary grants but does not kick guests already in the VC.
- Moderators can lock the link without learning the plaintext password.
- Store only a password hash plus metadata for last changed by/time.

## API and events

Suggested server records:

```ts
type EventVoiceAccess = {
  eventId: string
  channelId: string
  exporterUserId: string
  opensAt: string
  closesAt: string
  allowTemporaryGuests: boolean
  passwordHash?: string
  temporaryRoleId?: string
  lockedByModerator?: boolean
  revokedAt?: string
}

type TemporaryVoiceGrant = {
  grantId: string
  eventId: string
  channelId: string
  displayName: string
  sessionCookieHash: string
  createdAt: string
  expiresAt: string
  leftAt?: string
  convertedUserId?: string
}
```

Audit event names:

- `event_voice_link.created`
- `event_voice_link.password_changed`
- `event_voice_link.locked`
- `event_voice_link.unlocked`
- `temporary_guest.created`
- `temporary_guest.joined_voice`
- `temporary_guest.left_voice`
- `temporary_guest.rejoin_denied`
- `temporary_guest.converted`

## Implementation checklist

- Add event voice access settings to create/edit event.
- Add guest join page with early, active, password, locked, and expired states.
- Mint temporary VC grants only inside the event window.
- Apply temporary role or equivalent channel ACL that is automatically removed.
- Badge temporary users in voice participant lists and admin panels.
- Add rate limits for password attempts and link opens.
- Add audit log rows consumable by bots.
- Add conversion prompt after guest hang-up.
- Add server tests for early, active, expired, password, lock, and rejoin-denied cases.
