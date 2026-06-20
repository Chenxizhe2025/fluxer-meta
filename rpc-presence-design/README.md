# RPC Presence Design

This package addresses fluxerapp/fluxer-meta#8 by replacing the current TBD with a reviewable product and implementation proposal for rich presence.

## Contents

- `index.html` - static prototype and design review page.
- Desktop and mobile presence surfaces.
- Privacy and safety controls.
- Client, server, and bot/API notes.

## Product Goal

RPC presence lets Fluxer display what a user is actively doing, such as a game, song, stream, creative tool, or development app. The feature should feel lightweight in chat but strict about privacy because activity data can reveal sensitive software, projects, locations, or habits.

## Covered States

- Game activity with party size, elapsed time, join/spectate action, and safe artwork.
- Music activity with track, artist, progress, source app, and listen-along eligibility.
- Software activity with app name, optional project label, and user-controlled details.
- Hidden activity when a user disables visibility for a community, friend, or app.
- Stale activity when a client stops sending updates.
- Offline/idle fallback.

## UX Decisions

- Show presence as a compact row under the profile name in member lists and profile popouts.
- Use one expanded card in profile popouts and direct messages rather than filling chat with activity.
- Keep mobile cards action-first: join, listen, open profile, or hide.
- Default software presence to app name only. Window titles, project names, file names, and URLs must be opt-in.
- Let each activity app be individually allowed, denied, or allowed only for friends.

## Privacy And Safety

- New users see a first-run consent prompt before any activity is broadcast.
- Users can disable RPC globally, per app, per community, or per audience.
- Communities can disable rich presence surfaces in high-safety spaces.
- NSFW, private, or unknown app metadata should never auto-render artwork.
- Activity data should expire quickly and be removed from public views when stale.

## Implementation Notes

- Desktop client owns activity detection and sends signed activity updates to the user's home instance.
- Mobile client displays presence and can manage settings, but does not need to detect desktop apps.
- Server stores only the current sanitized activity plus short-lived audit metadata.
- Federation should send sanitized activity diffs, not raw local process or window data.
- Bots receive the same public activity events a user could see, never hidden details.

## Suggested Event Types

- `presence.rpc.started`
- `presence.rpc.updated`
- `presence.rpc.stopped`
- `presence.rpc.hidden`
- `presence.rpc.stale`
- `presence.rpc.preference_updated`

## Open Questions

- Whether listen-along should be native to Fluxer or deferred to provider links.
- Whether games can expose invite secrets, and how those secrets expire.
- Whether communities can opt out only from member-list display while keeping profile popout display.
- How instance moderators should inspect abusive custom app labels without exposing private activity to community moderators.
