# Threads desktop/admin design spec

This package covers the desktop and instance-admin half of the Threads bounty in
fluxerapp/fluxer-meta#5. It is intentionally focused on the parts that were not
covered by the mobile-first package already submitted by another contributor:

- desktop thread initiation from message hover actions, message menus, and
  `/thread`;
- inline thread previews under parent messages;
- sidebar visibility for joined, previewed, closed, and archived threads;
- the thread top bar and thread browser dropdown;
- moderator/admin actions for close, reopen, archive, unarchive, delete, and
  leave;
- rollout and permissions states;
- instance-admin tools for browsing thread messages and auditing thread
  provenance.

The static prototype is in [`prototype.html`](prototype.html). It is a local,
reviewable design artifact with clickable state changes and no backend
dependency.

## Design principles

1. Threads are sub-channels, not forum topics. The desktop UI should reuse the
   channel skeleton and only introduce thread-specific affordances where they
   explain hierarchy or state.
2. Creation should start from the message being discussed. Hover and context
   actions should feel like normal message tools, while `/thread` provides the
   keyboard path.
3. Preview and membership must be visually distinct. Preview threads are
   temporary and should look less committed than joined threads in the sidebar.
4. Closed and archived are different states. Closed threads can be reopened by
   normal participation; archived threads require manage-channel permission.
5. Instance safety tools need provenance first. When an admin enters a ThreadID,
   the first visible result should explain parent channel, thread creator,
   community, and audit context before exposing message browsing controls.

## Desktop surfaces

### Message hover and context menu

- Add a thread icon between reply and forward in the hover action row.
- Tooltip text:
  - `Start new thread` when the message has no thread.
  - `Join thread` when the message already starts a thread.
- The message context menu includes the same action and state-aware copy.
- Users without thread-start permission do not see the hover icon, context menu
  action, or `/thread` command suggestion.

### Create thread modal

The modal contains:

- `Thread name` text input.
- `Keep open for` select, defaulting to `7 days`.
- Parent message preview when creation starts from a message.
- `Create thread` and `Cancel` actions.
- Permission race behavior: if permissions change before confirm, show an inline
  error and keep the modal open so the user does not lose the draft name.

### Inline thread preview

The preview sits directly below the parent message:

- primary-accent outline;
- left connector line from the parent message to the preview card;
- thread name;
- last message timestamp;
- latest message excerpt;
- latest sender avatar and name;
- explicit state chip for preview, joined, closed, or archived.

### Sidebar states

Joined threads appear under their parent channel and persist while open. Preview
threads appear under the parent channel only while the user is viewing them. If a
user clicks away without joining, the preview row disappears.

Closed threads remain visible for joined members and can be reopened by sending
a message or by a context action. Archived threads remain visible only through
history/admin surfaces unless a moderator unarchives them.

### Thread top bar

- Replace the channel `#` symbol with the thread icon.
- Show parent channel as secondary context, not as the primary title.
- Include a compact state indicator when the thread is closed or archived.
- Keep the same search, pinned, and member controls used by channels unless a
  control is explicitly replaced by the thread browser.

### Thread browser dropdown

The thread icon in the channel top bar opens a dropdown that replaces the
notifications control location. It lists open, closed, and archived threads in
last-message order. Each row includes:

- thread name;
- status;
- last message timestamp;
- latest message excerpt;
- latest sender avatar/name;
- context menu actions filtered by permission and state.

### Rollout prompt

Existing community admins see a small popover attached to the community name:

`Enable threads for your members!`

Clicking either the popover or the community name clears it. The prompt should
not block navigation.

## Instance-admin surfaces

### Message tools lookup

The existing `Browse Channel` affordance becomes state-aware:

- entering a ChannelID shows `Browse Channel`;
- entering a ThreadID shows `Browse Thread`;
- the result line shows `Channel Name / Thread Name / Thread started by
  Username in Community`, with each entity linked to the relevant admin page.

### Community channel tree

The communities page shows categories as lightweight labels and channels as
primary rows. Threads appear as half-height indented rows under their parent
channel with:

- `THREADNAME - THREADID`;
- type value `Thread`;
- creator and state metadata available in the row details.

## Permission contract

| Action | Everyone with thread permission | Thread member | Manage channel | Instance admin |
| --- | --- | --- | --- | --- |
| Start thread | Yes | Yes | Yes | No special override |
| Join open thread | Yes | Yes | Yes | No special override |
| Leave thread | No | Yes, if open or closed | Yes | No special override |
| Close thread | No | No | Yes | Via admin audit/action tools |
| Reopen closed thread | By sending a message | By sending a message | Yes | Via admin audit/action tools |
| Archive/unarchive | No | No | Yes | Via admin audit/action tools |
| Delete thread | No | No | Yes | Via admin audit/action tools |
| View anonymous moderation data | No | No | No | Yes |

## Implementation handoff

### API and data

- Treat threads as sub-channels in routes:
  `channels/:communityId/:channelId/:threadId/:messageId`.
- Store parent channel, thread id/name, creator id/name at creation time, and
  state (`open`, `closed`, `archived`, `deleted`) in channel-like records.
- Add `threadId` and `threadName` references to message records.
- Emit API events for create, join, leave, close, open, archive, unarchive, and
  delete.
- Bots should receive the same thread lifecycle events as users.

### Accessibility

- Hover actions must also be reachable from keyboard focus.
- The create modal traps focus and returns focus to the originating message.
- The thread browser supports arrow-key navigation, Escape close, and Enter to
  open/join.
- State chips use text plus color; color alone is not the only signal.

### Review checklist

- Start a thread from a message hover action.
- Start a thread from a message context menu.
- Start a thread through `/thread` with no parent preview.
- Join an existing thread from an inline preview.
- Leave a joined thread from the sidebar context menu.
- Open the thread browser and verify ordering by last message.
- Verify closed vs archived action availability.
- Verify admin ThreadID lookup changes the browse label and provenance line.
- Verify existing community rollout prompt clears without blocking navigation.

