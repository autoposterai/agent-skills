# Auto Poster AI plugin for Claude

Draft, schedule, publish and analyze social media posts from Claude with [Auto Poster AI](https://autoposter.ai). Works with Instagram, TikTok, LinkedIn, X, Facebook, Threads, YouTube, Pinterest, Bluesky, Mastodon, Telegram, Discord, WordPress and Google Business Profile.

This folder is the Claude plugin build of [autoposterai/agent-skills](https://github.com/autoposterai/agent-skills). It contains **seven skills** (Markdown instructions in `skills/`) that teach Claude the posting workflows and tell it to ask before publishing, editing or deleting.

## Setup

1. Create an [Auto Poster AI account](https://app.autoposter.ai/signup) and connect at least one social account.
2. Add the **Auto Poster AI** connector from the Claude directory (https://claude.ai/directory/autoposter), or add the remote MCP server `https://agent.autoposter.ai/mcp` yourself. You sign in with OAuth. Nothing is installed or run on your machine.
3. Install this plugin. The skills use the connector's tools.

This plugin does not include or start the server itself.

## What the connector's tools can do

The Auto Poster AI connector has 16 tools. Some only read, some create drafts, and some **publish to your real social media accounts or delete posts**.

**Read only**
- `autoposter_list_accounts`: list your connected social accounts.
- `get_profile`: show the signed-in Auto Poster AI profile and workspace.
- `autoposter_get_rules`: read each platform's limits and formatting rules.
- `autoposter_list_posts`, `autoposter_get_post`, `autoposter_get_post_status`: read your posts and their status.
- `autoposter_list_media`: list your media library.
- `autoposter_get_analytics`: read post and account analytics.

**Create drafts and upload media (nothing is posted)**
- `autoposter_draft_post`: save a post as a draft.
- `autoposter_upload_media`, `autoposter_get_media_upload_url`, `autoposter_create_upload_link`: add images or video to your media library.

**Publish (sends content publicly)**
- `autoposter_publish_draft`: immediately publishes a draft to your connected social accounts.
- `autoposter_schedule_post`: schedules a post that will be published publicly to your connected social accounts at the chosen time.
- `autoposter_update_post`: changes the text, media, first comment or time of a draft or scheduled post. The old values are overwritten with no undo.

**Delete**
- `autoposter_delete_post`: deletes or cancels a draft, scheduled or pending post. This cannot be undone.

Publishing directly needs an API key or sign-in with publish permission. Without it, scheduled and published posts go to `pending_approval` and a person approves them in Auto Poster AI. The skills draft by default and show you the post before they publish, edit or delete anything.

## Skills

| Skill | What it does |
| --- | --- |
| `schedule-social-posts` | Draft, schedule or publish posts to one or many platforms, with media, threads and first comments |
| `repurpose-content` | Turn an article, URL or transcript into platform-specific posts |
| `announce-release` | Turn git commits and changelogs into launch announcements |
| `social-analytics-report` | Report on top posts, growth and what to post next |
| `manage-post-queue` | List, edit, approve, cancel and delete posts |
| `manage-media-library` | Upload images and videos and reuse library media |
| `check-accounts-and-rules` | List connected accounts, show the signed-in profile, check platform limits |

## Network and permissions

- **No network access of its own:** the plugin has no MCP server, hooks or scripts. The skills call the Auto Poster AI connector's tools, which you add and sign in to separately.
- **Credentials:** none. The plugin stores no credentials.
- **No code execution:** no hooks, scripts, commands or agents. This folder contains only Markdown, JSON and one PNG image.
- **Local access:** the `announce-release` skill asks Claude to run read-only `git describe` and `git log` in your current repository. No other skill touches your files.
- **Scope:** the connector reads and changes only the Auto Poster AI workspace you sign in to.

## Links

[Website](https://autoposter.ai) · [MCP server docs](https://agent.autoposter.ai/docs) · [Privacy policy](https://autoposter.ai/privacy) · [Support](https://autoposter.ai/contact)

## License

MIT. Copyright (c) 2026 Auto Poster AI. See the repository's LICENSE file.
