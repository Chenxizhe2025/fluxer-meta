# Threads desktop interaction map

This map turns the issue requirements into implementation-facing states and
events. It is written to support desktop frontend, API, and instance-admin
review from the same contract.

## Core entities

| Entity | Required fields | Notes |
| --- | --- | --- |
| Parent channel | communityId, channelId, name, permissions | Threads inherit notification settings and permissions from this channel. |
| Thread | threadId, parentChannelId, communityId, name, state, createdAt, creatorUserId, creatorUsername, expiresAt | Treat as a channel-like sub-resource. |
| Thread membership | threadId, userId, joinedAt, leftAt, visibilityState | Visibility state can be joined, preview, hidden, or admin. |
| Thread message | messageId, threadId, parentChannelId, authorId, content, createdAt | Message links include community, channel, thread, and message ids. |
| Audit event | eventType, actorId, targetThreadId, parentChannelId, communityId, timestamp, metadata | Required for moderation and bot ingestion. |

## Thread states

| State | User meaning | Sidebar behavior | Message behavior | Allowed transitions |
| --- | --- | --- | --- | --- |
| Open | Normal active thread | Joined members see a persistent row; previewers see a temporary row | Users can send messages | Close, archive, delete |
| Closed | Paused thread | Joined members keep row with closed state | Sending a message reopens if user can send | Reopen, archive, delete |
| Archived | Moderator-retained history | Hidden from normal sidebar except joined/history surfaces | Normal users cannot reopen | Unarchive, delete |
| Deleted | Removed thread | Hidden | Links show deleted/unavailable state | None |

## Initiation paths

### Hover action

1. User focuses or hovers a message.
2. Client checks whether the user has thread-start permission and whether the
   message already starts a thread.
3. If no existing thread, render thread icon between reply and forward.
4. Tooltip reads `Start new thread`.
5. Activation opens the create modal with the parent message preview.
6. If a thread already exists, tooltip reads `Join thread`; activation opens the
   thread preview or joins directly, depending on membership.

### Message context menu

1. User opens the message menu.
2. Menu item mirrors the hover action copy.
3. Item is hidden when the user lacks permission.
4. Existing-thread state never offers secondary thread creation.

### Slash command

1. User types `/thread`.
2. Autocomplete appears only if the user has permission in the current channel.
3. Activation opens the create modal without a parent message preview.
4. Created thread appears in the current channel and sidebar as a joined thread.

## Create modal state

| State | Trigger | UI response |
| --- | --- | --- |
| Empty name | Modal opens | Disable confirm until the input has non-whitespace content. |
| Permission lost | Permission changes before confirm | Keep modal open, show inline error, log the failure. |
| Submitting | Confirm clicked | Disable fields, show spinner in confirm button. |
| Success | API returns thread | Close modal, render inline thread card, navigate to thread. |
| Failure | API error | Keep modal open, show error below actions. |

## Inline thread card

The card is attached to the parent message and remains compact. It should not
feel like a full channel preview; it is an entry point.

Required visible elements:

- connector line from parent message;
- thread icon;
- thread name;
- latest sender name and avatar;
- latest message excerpt;
- last message timestamp;
- state chip;
- primary action: `Open`, `Join`, `Reopen`, or `View archive` based on state and
  permission.

## Sidebar visibility

### Joined

- Persistent row under parent channel.
- Indented relative to channel title.
- Connected by a vertical line from the parent channel group.
- Ordered by thread creation time inside the parent channel.

### Preview

- Temporary row under parent channel.
- Uses lighter text and a `Preview` chip.
- Disappears when the user navigates away without joining.

### Closed

- Persistent for joined members.
- Uses `Closed` chip.
- Context menu includes `Reopen thread` for users who can send, and management
  actions for moderators.

### Archived

- Hidden from normal sidebar unless the current route is a direct link or admin
  preview.
- Context menu does not show `Leave thread`.
- Only manage-channel users see `Unarchive thread`.

## Thread browser dropdown

Open from the thread icon in the channel top bar.

### Ordering

1. Sort by last message timestamp descending.
2. Include open, closed, and archived threads.
3. Do not live-resort while the dropdown is open; update after close/reopen.

### Row actions

| State | Normal user | Thread member | Manage channel |
| --- | --- | --- | --- |
| Open | Join or Open | Open, Leave | Open, Close, Archive, Delete |
| Closed | Open preview | Open, Leave, Reopen by message | Open, Reopen, Archive, Delete |
| Archived | View if linked | View archive | View, Unarchive, Delete |

## Thread top bar

The top bar keeps channel anatomy but swaps channel identity for thread identity.

- Primary icon: thread icon instead of channel hash.
- Primary title: thread name.
- Secondary title: parent channel and community.
- Status chip appears only for closed or archived.
- Thread browser remains available from the parent channel, not inside the
  thread top bar unless the design later supports nested browsing.

## Rollout prompt

| Event | Behavior |
| --- | --- |
| Existing community first viewed by admin | Show popover attached to community name. |
| Admin clicks popover | Clear prompt for that admin/community pair. |
| Admin clicks community name | Clear prompt and continue normal menu behavior. |
| User lacks admin rights | Prompt never appears. |

## Instance-admin lookup

### Message tools

1. Admin enters an id.
2. Server resolves whether it is a channel id or thread id.
3. Label changes to `Browse Channel` or `Browse Thread`.
4. If thread, show provenance line:
   `Channel Name / Thread Name / Thread started by Username in Community`.
5. All entities are links to their admin views.
6. Audit data remains visible even when the thread is archived or deleted.

### Community channel tree

- Category rows are lightweight labels.
- Channel rows remain full-height primary rows.
- Thread rows are half-height, indented, and grouped under parent channels.
- Thread row type reads `Thread`.
- Row details include state, creator, creation time, and parent channel.

## Event contract

| Event | Emitted to clients | Emitted to bots | Audit entry |
| --- | --- | --- | --- |
| thread.create | Yes | Yes | Yes |
| thread.join | Yes | Yes | Yes |
| thread.leave | Yes | Yes | Yes |
| thread.close | Yes | Yes | Yes |
| thread.open | Yes | Yes | Yes |
| thread.archive | Yes | Yes | Yes |
| thread.unarchive | Yes | Yes | Yes |
| thread.delete | Yes | Yes | Yes |

## Empty and error states

| Surface | State | Copy |
| --- | --- | --- |
| Thread browser | No threads | `No threads yet` |
| Thread browser | Permission denied on action | `You do not have permission to manage this thread.` |
| Create modal | Name empty | `Name your thread before creating it.` |
| Create modal | Permission changed | `You no longer have permission to start a thread here.` |
| Admin lookup | Unknown id | `No channel or thread found for this ID.` |
| Archived direct link | Normal user cannot reopen | `This thread is archived.` |

## QA matrix

| Flow | Expected result |
| --- | --- |
| Hover message with permission | Thread icon appears between reply and forward. |
| Hover message without permission | Thread icon is hidden. |
| Existing thread starter | Copy changes from start to join. |
| Create from message | Inline card renders under parent and user enters joined thread. |
| Create with `/thread` | No parent preview appears, but thread is created in current channel. |
| Preview thread then click away | Sidebar preview row disappears. |
| Join preview thread | Sidebar row persists. |
| Close thread | Member row persists with closed chip. |
| Archive thread | Normal users lose reopen controls; moderators see unarchive. |
| Admin enters ThreadID | Browse label and provenance line switch to thread context. |

