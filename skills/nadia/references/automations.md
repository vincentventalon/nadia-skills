# Comment a word, get the link in DM

Someone comments a word under an Instagram post, Nadia sends them a DM
with the link. This **poses** an existing template on one post; the texts
of the DMs are written once, in the template, in the Nadia app.
**Nothing is posed before the user's explicit yes on the plan of step 5.**

The tools: `automationList`, `automationPoseTool`, `automationCatchUpTool`,
`automationDeleteTool` and `automationRunsTool`.

This chapter covers Instagram: channels whose `platform` is
`instagram-standalone` or `instagram` (connected through a Facebook Page),
read with `integrationList`. Nadia also poses automations on a Facebook Page
(Messenger), and on TikTok Business and Threads, where only the public reply
goes out. Which one: the one the user named; only one: that one;
several and none named: ask (numbered, with their workspace).

## 1. The template

`automationList` with no argument: the templates. Keep those with
`ready: true` (active, nothing blocking) whose `trigger` is `post_comment`
or `story_reply`. Pick by name with the user ("Lead magnet", "Lien"…); one
only: say it and use it. Then read what it needs: `variables` (one value
each), `variableHints` (their description and an example) and
`keywordsRequired`. Its DM texts are in the template, in the Nadia app
(Automations): name the template, and tell the user that is where they read
or change what people will receive.

**No fitting template**: say so and stop. Templates are built in the Nadia
app (Automations).

## 2. The word

When `keywordsRequired` is `false`, the template starts on any comment:
no word. Otherwise one word people will type, short, as said in the video
or the caption ("GUIDE", "LIEN"), plus 2 to 4 likely typos or variants
(`guid`, `guides`). **Never a word of the topic itself**: under a video
about unemployment, "chômage" would DM half the comments. A story needs no
word: without one, every reply to the story starts it.

## 3. The values

One value per name of `variables` (its `variableHints` say what goes
there); `{account}` and the like are filled by Nadia.

- A button title: **20 characters at most** (Instagram's limit).
- A link: one the user can still change later is best (a short link they
  own), since a DM already sent cannot be edited. Never invent one: the
  user gives it.

## 4. Which post

- **Being scheduled** (`schedule-post.md`): the automation rides in the
  Instagram post's `settings`; Nadia checks it at scheduling (refused if
  incomplete) and poses it when the post goes live:

  ```json
  [{"key": "post_type", "value": "post"},
   {"key": "automationFlowId", "value": "<template id>"},
   {"key": "automationKeywords", "value": ["GUIDE", "guid", "guides"]},
   {"key": "automationVariables", "value": {"lien": "https://…", "bouton": "Le guide", "ressource": "le guide en PDF"}}]
  ```

- **Scheduled, not out yet**: find it with `postsListTool` (its channel and
  the dates around it), by its text and date. `automationList` with the
  channel and its `postId` says what it already carries (`scheduled`).
  Never delete and schedule it again to add an automation: its link would
  change.
- **Already live**: `commentsListTool` with the channel and
  `kind: "publications"` (recent posts and reels: `id`, `caption`,
  `permalink`, `publishedAt`), or `kind: "stories"` (the stories live now:
  a story lives 24 h, the only window to pose on it). Find it by caption
  and date. An automation already on it (`automationList` with the channel
  and that id as `postId`): say so; changing its words or values is
  `automationPoseTool` with `action: "updatePose"` and its `poseId`, not a
  second pose.

## 5. The plan, and the yes

Show: the post (caption start + link, or its date when scheduled), the
template, the word and its variants, each variable and its value. Ask
"On pose ?" / "Shall I set it up?". Only a clear yes goes on.

## 6. Pose it

- A post being scheduled: put the settings above in the call of
  `schedule-post.md` step 6.
- A post scheduled, not out yet: `automationPoseTool` with
  `action: "pose"`, `flowId`, `postId`, `keywords`, `variables`.
- A post or story already live: `automationPoseTool` with
  `action: "pose"`, `flowId`, `integrationId`, `mediaId` (the id from
  `commentsListTool`), `kind` (`post` or `story`), `keywords`, `variables`.

A refusal: show Nadia's message, fix what it names, show the new plan, ask
again.

## 7. Check

`automationList` with the channel and the publication's id (or the Nadia
`postId`) as `postId`: the pose is there with its words and `ready: true`;
`issues` says what would stop it. Tell the user, and that a comment from
another account is the real test. Later:

- who got the DM: `automationRunsTool` with the `poseId` (one row per
  person, with the step they reached);
- comments missed or left before it was posed, only on the user's request
  (each run may send a public reply and DMs to those people):
  `automationCatchUpTool` with the `poseId` and `action: "poll"` (read the
  comments now), `"catchUp"` (answer those already there: with the
  default settings its first call sends at once, so count them first with
  `commentsListTool` and get the user's yes) or `"replay"` with the `commentIds` named
  (from `commentsListTool`, `kind: "comments"`);
- pause it: `automationPoseTool`, `action: "updatePose"`, `active: false`;
  take it off: `automationDeleteTool`, `action: "removePose"`, its
  `poseId`. Both only on the user's request.
