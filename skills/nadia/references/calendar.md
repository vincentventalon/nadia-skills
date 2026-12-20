# The calendar: read, move, change, delete

The posts already in Nadia: drafts, scheduled, published. Reading asks
nothing. **A change waits for the user's yes on what will change; a
deletion is done only on their request.**

## 1. Read

`postsListTool` with `startDate` and `endDate` (UTC, as
`2027-03-01T00:00:00Z`) gives the posts of the organization, each with its
`id`, its channel, its `publishDate` (UTC) and its `state` (`QUEUE`,
`DRAFT`, `PUBLISHED`, `ERROR`, `SENT_UNCONFIRMED`); `workspace` or `integrationId` narrows it.
`drafts: true` gives the drafts that have no date yet. One `postId` gives
that post in full, with its thread. A post that waits for an approval shows `approval.state: PENDING`.

Show one line per post, grouped by day, in the workspace's time zone:

| When (local) | Channel | State | Text (start) |
|---|---|---|---|

"What goes out this week", "what is left to schedule", "did Tuesday's post
go out": all are this call. Free slots of a channel: `findSlotTool` gives
the next one, `scheduleSlotsGetTool` the whole schedule.

## 2. Move

`postMoveTool` with the `postId` and the new date. A date without offset is
read in the time zone of the workspace of the post's channel. Say the old
and the new time before moving. A draft without a date is placed this way.
A post already published, already sent to the platform or failed cannot be
moved. On Google Business Profile the call is made twice (preview, then
the user's yes).

## 3. Change

`postUpdateTool` with the `postId` changes what a post is without rewriting
it: `status: "draft"` takes a scheduled post out of the queue,
`status: "schedule"` puts a draft back in it at its date (and relaunches a
post that failed), `thumbnail` or `thumbnailTimestamp` changes the cover of
its video, `thread` replaces the comments under it. To change
the text or the media of a post not out yet: schedule the new version
(`schedule-post.md`) once the user agreed to drop the old one.

Never delete and schedule again a post that carries an automation or whose
link was already shared: its link would change.

## 4. Approve

A post written by a Content Creator waits: `postApprovalTool` approves or
refuses it, on the user's word, after showing them the post. (Not in the
Claude apps nor ChatGPT: there, it is done in the Nadia app.)

## 5. Delete

`postDeleteTool` with the `postId`, only on the user's request and after
their yes on what will go. By default its first call deletes nothing and
shows what would go, and the second acts; a user who set Nadia to never ask
gets the deletion on the first call. Two different things, say which one
applies:

- a post **not published yet** (scheduled, draft, failed) is cancelled and
  never goes out;
- a post **already published** is only removed from Nadia and stays online,
  unless the user also asks to delete it on the network
  (`deleteOnPlatform: true`), which is final. Not every network allows it
  (never TikTok, nor a story): the answer says, post by post, what happened
  (`outcome`) and whether it could be deleted there (`deletableOnPlatform`).

It takes with it everything scheduled with it (its per-channel variations
and its thread).
