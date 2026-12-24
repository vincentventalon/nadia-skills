# Nadia

[UseNadia](https://usenadia.com/?utm_source=antigravity&utm_medium=plugin&utm_campaign=nadia-skills)
schedules your posts on Instagram, Facebook, TikTok, YouTube, X, LinkedIn, Threads, Pinterest,
Bluesky, Mastodon, Google Business Profile, Discord and Telegram, and answers with a DM the people
who comment a word under your Instagram post. This plugin lets your agent do it for you.

## What it adds

| Component | What it does |
|---|---|
| `nadia` skill | One skill for everything, with one chapter per job. It schedules a post on your accounts: it reads your workspaces and their accounts from Nadia each time, offers the accounts of your latest post first, reads each network's rules, finds the next free slot and writes the text for each platform. On Instagram, it puts the "comment a word, get the link in DM" automation on a post scheduled or already live, and tells you who received the DM. It reads what waits in your inbox and answers your comments, DMs and Google reviews. It reads your calendar, moves or deletes a post, and tells you how each video is doing. |
| `nadia` MCP server | `https://app.usenadia.com/api/mcp-oauth`, the hosted Nadia server. You sign in with your Nadia account in the browser (OAuth); no key to copy. |

The skill schedules or sends nothing before your yes on the plan. The plugin has no script, no hook
and no rule; the Nadia server is the only address it contacts.

## What the Nadia server's tools can do

The tools act on your real accounts, with the rights of your Nadia account. The skill uses only
some of them, but once the plugin is installed your agent has them all.

- **Read** (changes nothing): your workspaces, connected accounts and their rules, posts and
  calendar, time slots, media library, ideas, statistics, comments, DMs, Google reviews,
  notifications, plan and billing.
- **Publish and send** (seen by other people): publish or schedule a post, now or at a date, edit
  it, move it, repost it at regular intervals, approve or refuse a member's post; send a DM on
  Instagram or Messenger in a conversation that already exists (it is read at once and cannot be
  taken back); comment a publication, reply in public to a comment, hide or unhide it; reply to a
  Google review; set, edit, turn on, pause or restart a "comment a word → DM" automation, which then
  replies and sends DMs on its own; register, edit, test or resend a webhook, so Nadia sends your
  events to the address you give; create or remove an Instagram ad partnership code on a post; set
  or turn on an account's auto-action, which then replies or reposts on its own; send a test of an
  automation's email; make a share link, a page anyone with its address can open; read an inbox
  again now, which lets waiting automations send their next DM.
- **Delete**: a post (a scheduled one is cancelled; a published one leaves Nadia and stays online,
  unless you also ask to delete it on the network, which is final); a comment on the network; your
  reply to a Google review; an idea card; an automation template or its use on a post; a webhook; a
  workspace (its accounts and their posts move to another workspace, nothing is disconnected); a
  media file or its subtitles; a post label; a signature; posts gone from their network; a share
  link or a connection link.
- **Write in Nadia only** (nothing goes out on a network): upload a file to your media library from
  an address or your computer, tag it, add subtitles; create or edit an idea card; change your time
  slots; mark an inbox line as handled; create or edit a workspace.
- **Pay**: no tool pays, buys or changes your plan. The only possible spending: on X, a post, a
  reply or a comment with a link beyond the ten included each month uses X credits you already bought, and it is refused if
  the balance is too low.
- **Change access** (always after your yes): invite a member (an email can go out), change their
  role or workspaces, remove them; add or remove a client reviewer; disconnect an account, which
  erases its posts, automations, inbox and statistics from Nadia. No tool creates an API key. One
  tool makes a link, valid for one hour, to the network's authorization
  page: it connects nothing until you authorize it yourself.

By default, deleting a post, an idea card, a webhook or a workspace takes two calls: the first does
nothing and shows what would be deleted, the second acts after your yes. Deleting a comment, an
automation, subtitles, an ad partnership code or a share link acts on the first call. You set this action by action in Nadia → Settings → AI agents →
Agent permissions. The full list, tool by tool, is in the
[tool reference](https://usenadia.com/docs/mcp/tools?utm_source=antigravity&utm_medium=plugin&utm_campaign=nadia-skills).

## Before you start

You need a Nadia account ([plans](https://usenadia.com/pricing?utm_source=antigravity&utm_medium=plugin&utm_campaign=nadia-skills))
with your social accounts connected in the app. The first time the agent uses Nadia, Antigravity
asks you to sign in to your Nadia account.

## Links

- [Set up the Nadia MCP server](https://usenadia.com/docs/mcp/setup?utm_source=antigravity&utm_medium=plugin&utm_campaign=nadia-skills)
- [Comment-to-DM automations](https://usenadia.com/docs/general/automations/comment-dm?utm_source=antigravity&utm_medium=plugin&utm_campaign=nadia-skills)
- [Privacy policy](https://usenadia.com/en/privacy) · [Terms](https://usenadia.com/en/terms) · [Contact](https://usenadia.com/en/contact)

Source: [github.com/vincentventalon/nadia-skills](https://github.com/vincentventalon/nadia-skills) (MIT).
