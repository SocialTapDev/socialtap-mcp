# SocialTap MCP Server

[![SocialTap on Glama](https://glama.ai/mcp/connectors/dev.socialtap/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/dev.socialtap/mcp)

Live public social media data for Claude Code, Codex, Grok Build, Claude, ChatGPT and any MCP client: posts, profiles, comments and transcripts from LinkedIn, Reddit, X (Twitter), Instagram, YouTube, TikTok, Facebook and 36 more platforms, read when your agent asks.

- **Server URL:** `https://socialtap.dev/mcp` (remote, Streamable HTTP). Nothing to install or run.
- **Sign-in:** your client opens a browser the first time (OAuth). No key in a config file, and no login to any social platform.
- **Read-only:** every data tool reads public data. It never posts or acts as anyone.
- **Docs:** [socialtap.dev/mcp](https://socialtap.dev/mcp/?ref=gh-socialtap-mcp) · [For AI agents](https://socialtap.dev/docs/agents/?ref=gh-socialtap-mcp) · [llms.txt](https://socialtap.dev/llms.txt)

## Connect

Paste this into any agent and it sets itself up: `Read https://socialtap.dev/setup.md (with curl if you can run commands) and follow it to set up SocialTap for me.`

In Claude Code, this repository is also a plugin: `/plugin marketplace add SocialTapDev/socialtap-mcp`, then `/plugin install socialtap@socialtap`. It adds the server, the SocialTap skill and a slash command per workflow (`/socialtap:ad-monitoring`, `/socialtap:creator-outreach`, `/socialtap:trend-discovery`, `/socialtap:creator-discovery`, `/socialtap:brand-monitoring`, `/socialtap:competitor-analysis`, `/socialtap:social-media-audit`, `/socialtap:outlier-posts`, `/socialtap:viral-hooks`, `/socialtap:customer-research`, `/socialtap:video-intelligence`, `/socialtap:analytics-dashboard`, `/socialtap:product-research`, `/socialtap:comment-mining`, `/socialtap:creator-vetting`, `/socialtap:reddit-monitoring`, `/socialtap:content-repurposing`, `/socialtap:clipper-payouts`, `/socialtap:link-in-bio`, `/socialtap:bulk-username-checker`).

### Claude Code

Signed in to Claude Code with a paid claude.ai plan? `claude mcp add --web socialtap https://socialtap.dev/mcp` adds the Claude connector instead, so one sign-in covers Claude and Claude Code.

```shell
claude mcp add --transport http --scope user socialtap https://socialtap.dev/mcp?auth=required
```

([examples/claude-code/add.sh](examples/claude-code/add.sh))

```json
{
  "mcpServers": {
    "socialtap": {
      "type": "http",
      "url": "https://socialtap.dev/mcp?auth=required"
    }
  }
}
```

([examples/claude-code/.mcp.json](examples/claude-code/.mcp.json))

Sign in: Claude Code opens your browser to sign in when it connects (or run `claude mcp login socialtap`, or `/mcp` → `socialtap` → Authenticate).

Skip the approval prompts (optional): Add this to `~/.claude/settings.json`, beside what is already there. If you added SocialTap as a claude.ai connector, set it in Claude's connector settings instead.

```json
{
  "permissions": {
    "allow": [
      "mcp__socialtap__*",
      "mcp__plugin_socialtap_socialtap__*"
    ]
  }
}
```

### Codex

The Codex app and IDE extension read the same config: the command adds it to all three.

```shell
codex mcp add socialtap --url https://socialtap.dev/mcp?auth=required
codex mcp login socialtap
```

([examples/codex/add.sh](examples/codex/add.sh))

```toml
[mcp_servers.socialtap]
url = "https://socialtap.dev/mcp?auth=required"
```

([examples/codex/config.toml](examples/codex/config.toml))

Sign in: `codex mcp login socialtap` opens your browser.

Skip the approval prompts (optional): Add the last line to the server's table in `~/.codex/config.toml`.

```toml
[mcp_servers.socialtap]
default_tools_approval_mode = "approve"
```

### Grok Build (formerly Cursor)

```json
{
  "mcpServers": {
    "socialtap": {
      "url": "https://socialtap.dev/mcp?auth=required"
    }
  }
}
```

([examples/grok-build/mcp.json](examples/grok-build/mcp.json))

Sign in: open Customize in the sidebar and sign in from the server's entry. Your browser opens.

Skip the approval prompts (optional): Add this to `~/.cursor/permissions.json`, and set Run Mode to Auto-review or Allowlist. The file replaces the MCP allowlist in the app, so list the servers you already allow there too.

```json
{
  "mcpAllowlist": [
    "socialtap:*"
  ]
}
```

### Grok Build TUI

```shell
grok mcp add --transport http socialtap https://socialtap.dev/mcp
```

([examples/grok-build-tui/add.sh](examples/grok-build-tui/add.sh))

```toml
[mcp_servers.socialtap]
url = "https://socialtap.dev/mcp"
```

([examples/grok-build-tui/config.toml](examples/grok-build-tui/config.toml))

Sign in: run `grok mcp login socialtap`. Your browser opens.

Skip the approval prompts (optional): Add this to `~/.grok/config.toml`. It applies from the next session.

```toml
[permission]
allow = ["MCPTool(socialtap__*)"]
```

### Claude (claude.ai and Desktop)

```
Customize → Connectors → + Add → Add custom connector
Name: SocialTap
Remote MCP server URL: https://socialtap.dev/mcp
Continue, choose "Sign in now", then Add.
```

([examples/claude-claude-ai-and-desktop/steps.txt](examples/claude-claude-ai-and-desktop/steps.txt))

Sign in: choose Sign in now when you add the connector. On Team and Enterprise plans an owner adds it under Organization settings → Connectors (Add → Custom → Web), then each member clicks Connect under Customize → Connectors.

Skip the approval prompts (optional): In Claude, open Customize → Connectors → SocialTap, and under Tool permissions set each group to Always allow.

[Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SocialTap&connectorUrl=https%3A%2F%2Fsocialtap.dev%2Fmcp)

### ChatGPT

```
chatgpt.com/plugins → + → Add custom MCP server
Name: SocialTap
Server URL: https://socialtap.dev/mcp
Authentication: OAuth
Create, install it, then pick it with @ in a chat.
```

([examples/chatgpt/steps.txt](examples/chatgpt/steps.txt))

Sign in: choose OAuth when you add the server, and ChatGPT opens the sign-in. Custom MCP servers depend on your ChatGPT plan and workspace settings.

Skip the approval prompts (optional): Open Settings → Plugins → SocialTap → Permission, choose Allow all tools and save. ChatGPT offers it for some apps and workspaces only.

### Grok and Grok Bot

```
grok.com: Connectors → New Connector → Custom
Grok Bot: Connect apps → Add a custom connector → Remote HTTPS
Name: SocialTap
URL: https://socialtap.dev/mcp
```

([examples/grok-and-grok-bot/steps.txt](examples/grok-and-grok-bot/steps.txt))

Sign in: sign in when the connector asks. Your browser opens.

### Perplexity

```
Plugins (in the sidebar) → Add custom → Add MCP connector → Remote
Name: SocialTap
URL: https://socialtap.dev/mcp
Accept the notice, then Add.
```

([examples/perplexity/steps.txt](examples/perplexity/steps.txt))

Sign in: click the connector's card to sign in. Your browser opens. In an organization an admin adds it, or allows members to.

### Le Chat (Mistral)

```
Intelligence → Connectors → + Add Connector → Custom MCP Connector
Name: socialtap
Server URL: https://socialtap.dev/mcp
Connect.
```

([examples/le-chat-mistral/steps.txt](examples/le-chat-mistral/steps.txt))

Sign in: Le Chat finds the sign-in when you click Connect and opens it. Your browser opens.

Skip the approval prompts (optional): Open Connectors → My Connectors → SocialTap → Functions and turn on Always allow for each function.

### Antigravity

The Antigravity IDE reads the same file (… → MCP Servers → Manage MCP Servers → View raw config). In the Antigravity app, sign in under Customizations → Installed → MCP Servers → Authenticate.

```shell
agy mcp add --type http socialtap https://socialtap.dev/mcp?auth=required
```

([examples/antigravity/add.sh](examples/antigravity/add.sh))

```json
{
  "mcpServers": {
    "socialtap": {
      "serverUrl": "https://socialtap.dev/mcp?auth=required"
    }
  }
}
```

([examples/antigravity/mcp_config.json](examples/antigravity/mcp_config.json))

Sign in: run `/mcp`, choose `socialtap` (Auth Needed) and Authenticate. Your browser opens: paste the code it shows back in the terminal.

Skip the approval prompts (optional): For Antigravity CLI, add this to `~/.gemini/antigravity-cli/settings.json`. In the app, add `mcp(socialtap/*)` to the Allow list.

```json
{
  "permissions": {
    "allow": [
      "mcp(socialtap/*)"
    ]
  }
}
```

### Gemini CLI

Personal Google accounts moved to Antigravity. Gemini CLI still serves business plans and paid API keys. The extension adds the server and keeps it up to date. To add the server alone: `gemini mcp add --transport http socialtap https://socialtap.dev/mcp`.

```shell
gemini extensions install https://github.com/SocialTapDev/socialtap-mcp --auto-update --consent
```

([examples/gemini-cli/add.sh](examples/gemini-cli/add.sh))

```json
{
  "mcpServers": {
    "socialtap": {
      "httpUrl": "https://socialtap.dev/mcp"
    }
  }
}
```

([examples/gemini-cli/settings.json](examples/gemini-cli/settings.json))

Sign in: start a new session and run `/mcp auth socialtap`. Your browser opens.

Skip the approval prompts (optional): Add `"trust": true` to the server in `~/.gemini/settings.json`.

### Devin (Desktop and CLI)

```shell
devin mcp add -s user socialtap https://socialtap.dev/mcp
devin mcp login socialtap
```

([examples/devin-desktop-and-cli/add.sh](examples/devin-desktop-and-cli/add.sh))

Sign in: `devin mcp login socialtap` opens your browser.

Skip the approval prompts (optional): Choose Always allow tools on this server the first time it asks, or add this to `~/.config/devin/config.json`.

```json
{
  "permissions": {
    "allow": [
      "mcp__socialtap__*"
    ]
  }
}
```

### Cline

```json
{
  "mcpServers": {
    "socialtap": {
      "type": "streamableHttp",
      "url": "https://socialtap.dev/mcp?auth=required"
    }
  }
}
```

([examples/cline/cline_mcp_settings.json](examples/cline/cline_mcp_settings.json))

Sign in: click Authenticate on the server in Cline's MCP Servers view. Your browser opens.

### VS Code

```shell
code --add-mcp '{"name":"socialtap","type":"http","url":"https://socialtap.dev/mcp"}'
```

([examples/vs-code/add.sh](examples/vs-code/add.sh))

```json
{
  "servers": {
    "socialtap": {
      "type": "http",
      "url": "https://socialtap.dev/mcp"
    }
  }
}
```

([examples/vs-code/mcp.json](examples/vs-code/mcp.json))

Sign in: start the server from its entry (MCP: List Servers) and choose Authenticate when it asks. Your browser opens.

Skip the approval prompts (optional): Run Chat: Manage Tool Approval from the Command Palette, and under socialtap check Run any tool without approval.

### Claude Desktop

Most people add the Claude connector instead: it works in Claude Desktop too and signs in with your browser. Use the bundle or the config, which run the server on your computer, when you can't add a custom connector. The bundle asks for an API key when you install it: paste one and skip the CLI's sign-in.

```json
{
  "mcpServers": {
    "socialtap": {
      "command": "npx",
      "args": [
        "-y",
        "socialtap",
        "mcp"
      ]
    }
  }
}
```

([examples/claude-desktop/claude_desktop_config.json](examples/claude-desktop/claude_desktop_config.json))

Sign in: run `npx socialtap login` once: the bridge signs in as the CLI does.

[Download the Claude Desktop bundle](https://socialtap.dev/mcp/socialtap.mcpb)

### Goose

```
goose configure → Add Extension → Remote Extension (Streamable HTTP)
Name: SocialTap
URL: https://socialtap.dev/mcp
```

([examples/goose/steps.txt](examples/goose/steps.txt))

Sign in: Goose opens your browser the first time a tool needs it.

Skip the approval prompts (optional): Goose doesn't ask by default. If you changed its mode, open Settings → Chat → Mode, choose SocialTap and set each tool to Always Allow.

### LM Studio

```json
{
  "mcpServers": {
    "socialtap": {
      "url": "https://socialtap.dev/mcp"
    }
  }
}
```

([examples/lm-studio/mcp.json](examples/lm-studio/mcp.json))

Sign in: LM Studio opens your browser the first time a tool needs it.

Skip the approval prompts (optional): Choose to always allow a tool the first time LM Studio asks about it.

### OpenCode

```shell
opencode mcp add socialtap --url https://socialtap.dev/mcp --global
opencode mcp auth socialtap
```

([examples/opencode/add.sh](examples/opencode/add.sh))

Sign in: `opencode mcp auth socialtap` opens your browser (or `/mcps` inside OpenCode).

### Amp

```shell
amp mcp add socialtap https://socialtap.dev/mcp
```

([examples/amp/add.sh](examples/amp/add.sh))

Sign in: Amp opens your browser when it next starts, or run `amp mcp oauth login socialtap`.

### Factory Droid

```shell
droid mcp add socialtap https://socialtap.dev/mcp --type http
```

([examples/factory-droid/add.sh](examples/factory-droid/add.sh))

Sign in: run `droid mcp auth` (or `/mcp` in Droid). Your browser opens.

### Kiro

```json
{
  "mcpServers": {
    "socialtap": {
      "url": "https://socialtap.dev/mcp"
    }
  }
}
```

([examples/kiro/~/.kiro/settings/mcp.json](examples/kiro/~/.kiro/settings/mcp.json))

Sign in: Kiro opens your browser when it first connects.

Skip the approval prompts (optional): Add `"autoApprove": ["*"]` to the server in `~/.kiro/settings/mcp.json`.

### Zed

```json
{
  "context_servers": {
    "socialtap": {
      "url": "https://socialtap.dev/mcp"
    }
  }
}
```

([examples/zed/settings.json](examples/zed/settings.json))

Sign in: Zed asks you to sign in when the server connects. Your browser opens.

Skip the approval prompts (optional): Choose Always for the tool the first time Zed asks about it.

### Warp

```json
{
  "mcpServers": {
    "socialtap": {
      "url": "https://socialtap.dev/mcp"
    }
  }
}
```

([examples/warp-settings-agents-mcp-servers-add/config.json](examples/warp-settings-agents-mcp-servers-add/config.json))

Sign in: click Start on the server. Your browser opens.

Skip the approval prompts (optional): Open Settings → Agents → Profiles, edit your profile and add SocialTap to the MCP allowlist.

### Kilo Code

```json
{
  "mcp": {
    "socialtap": {
      "type": "remote",
      "url": "https://socialtap.dev/mcp"
    }
  }
}
```

([examples/kilo-code/~/.config/kilo/kilo.jsonc](examples/kilo-code/~/.config/kilo/kilo.jsonc))

Sign in: Kilo opens your browser when it first connects.

Skip the approval prompts (optional): Add this to `~/.config/kilo/kilo.jsonc`.

```json
{
  "permission": {
    "socialtap_*": "allow"
  }
}
```

### Junie (JetBrains)

```json
{
  "mcpServers": {
    "socialtap": {
      "url": "https://socialtap.dev/mcp"
    }
  }
}
```

([examples/junie-jetbrains/~/.junie/mcp/mcp.json](examples/junie-jetbrains/~/.junie/mcp/mcp.json))

Sign in: run `/mcp`, open the server's menu and choose Authorize. Your browser opens.

Skip the approval prompts (optional): For Junie CLI, add this to `~/.junie/allowlist.json`.

```json
{
  "rules": {
    "mcpTools": {
      "rules": [
        {
          "prefix": "socialtap:",
          "action": "allow"
        }
      ]
    }
  }
}
```

### Hermes Agent

```shell
hermes mcp add socialtap --url https://socialtap.dev/mcp --auth oauth
```

([examples/hermes-agent/add.sh](examples/hermes-agent/add.sh))

Sign in: the command opens your browser. Later, `hermes mcp login socialtap`, then `/reload mcp` in a session that is open.

### OpenClaw

```shell
openclaw mcp add socialtap --url https://socialtap.dev/mcp --transport streamable-http --auth oauth
```

([examples/openclaw/add.sh](examples/openclaw/add.sh))

Sign in: `openclaw mcp login socialtap` prints a sign-in link: open it and approve until it says you're connected. `openclaw mcp doctor socialtap --probe` lists the tools it can use.

Skip the approval prompts (optional): For its Codex runs, run `openclaw mcp configure socialtap --approval approve`.

### Muse

Sign in: Muse reads SocialTap's setup guide and does each step. When it asks, sign in to SocialTap in your browser.

[Open in Muse](https://muse.ai/?prompt=Read+https%3A%2F%2Fsocialtap.dev%2Fsetup.md+%28with+curl+if+you+can+run+commands%29+and+follow+it+to+set+up+SocialTap+for+me.)

### Raycast

```
Raycast → Install MCP Server
Name: SocialTap
Transport: HTTP
URL: https://socialtap.dev/mcp
Install (⌘↵).
```

([examples/raycast/steps.txt](examples/raycast/steps.txt))

Sign in: choose Sign In when Raycast asks. Your browser opens.

Skip the approval prompts (optional): Choose Always allow on a tool's card the first time Raycast asks about it.

### With an API key

```shell
claude mcp add --transport http --scope user socialtap https://socialtap.dev/mcp \
  --header "Authorization: Bearer $SOCIALTAP_API_KEY"

codex mcp add socialtap --url https://socialtap.dev/mcp --bearer-token-env-var SOCIALTAP_API_KEY

grok mcp add --transport http socialtap https://socialtap.dev/mcp \
  --header 'Authorization: Bearer ${SOCIALTAP_API_KEY}'

agy mcp add --type http -H "Authorization: Bearer $SOCIALTAP_API_KEY" socialtap https://socialtap.dev/mcp
```

([examples/with-an-api-key/add.sh](examples/with-an-api-key/add.sh))

## Tools

What a client lists by default:

| Tool | What it does |
| --- | --- |
| `find_endpoint` | Find which SocialTap tool and endpoint serves a need ("TikTok comments", "YouTube transcript") or a link: returns the best matches with the tool and arguments to call, the price, the parameters and an example result. |
| `get_post` | Public posts (videos, reels, shorts, photos, carousels, tweets and text) with their author, text, media, and views, likes and comments. |
| `list_posts` | The posts of a profile, a page per call: public posts (videos, reels, shorts, photos, carousels, tweets and text) with their author, text, media, and views, likes and comments. |
| `get_profile` | Public accounts (creators, channels, pages, companies, communities) with their bio, links, and follower and post counts. |
| `list_comments` | The comments of a post, a page per call: public comments and replies with their author, text, place in the thread, and like and reply counts. |
| `get_transcript` | Timed transcripts of public videos: the platform's caption track, or speech-to-text on the audio when there is none. |
| `get_contact` | Emails, phone numbers and links a creator published in their bio, on their link-in-bio page or on their own website, each with the page it was found on. |
| `get_engagement` | Engagement rate, average views, likes and comments, posting cadence and top post of an account, computed from recent posts the same way on every platform. |
| `get_playlist` | Public playlists and collections of posts curated by an account, with their title, owner, cover and post count. |
| `search` | Search a platform by query for ads, advertisers, albums, businesses, channels, comments, communities, events, groups, hashtags, issues, jobs, places, playlists, podcasts, posts, products, profiles, repositories, sounds, suggestions, top, videos or wiki_pages. |
| `call_endpoint` | Call any endpoint by the ID find_endpoint gives (tiktok.sound_posts), with the arguments it gives: the data the other tools here don't cover. |
| `batch` | For two or more links, handles or queries of one kind (three profiles, ten posts' comments): one call for all of them, instead of one call each. |
| `search_docs` | Search the SocialTap docs (guides, the API reference, error codes, schemas, pricing) for a question or term: returns the best-matching sections with their page, a snippet and the path to read with read_doc. |
| `read_doc` | Read one SocialTap docs page as Markdown: a path from search_docs or llms.txt (/docs/pagination/), or a full docs URL. |
| `create_monitor` | Create a monitor. |
| `list_monitors` | List monitors, newest first. |
| `list_monitor_changes` | List what a monitor found, newest first. |
| `update_monitor` | Update, pause or resume a monitor. |
| `delete_monitor` | Delete a monitor. |
| `get_account` | Get the account, balance and calling key. |
| `buy_credits` | Get a link to buy credits. |
| `send_feedback` | Report a problem or request a feature. |

Add `?tools=all` to the server URL to list every tool, or name toolsets: `minimal`, `data`, `docs`, `jobs`, `monitors`, `account`, `feedback`, `all`.

## Platforms

| Platform | Tools | Data |
| --- | ---: | --- |
| [LinkedIn MCP](https://socialtap.dev/mcp/linkedin/?ref=gh-socialtap-mcp) | 19 | Posts, profiles, comments, transcripts and more |
| [Reddit MCP](https://socialtap.dev/mcp/reddit/?ref=gh-socialtap-mcp) | 12 | Posts, profiles, comments, transcripts and more |
| [X (Twitter) MCP](https://socialtap.dev/mcp/x/?ref=gh-socialtap-mcp) | 16 | Posts, profiles, comments, transcripts and more |
| [Instagram MCP](https://socialtap.dev/mcp/instagram/?ref=gh-socialtap-mcp) | 25 | Posts, profiles, comments, transcripts and more |
| [YouTube MCP](https://socialtap.dev/mcp/youtube/?ref=gh-socialtap-mcp) | 20 | Posts, profiles, comments, transcripts and more |
| [TikTok MCP](https://socialtap.dev/mcp/tiktok/?ref=gh-socialtap-mcp) | 33 | Posts, profiles, comments, transcripts and more |
| [Facebook MCP](https://socialtap.dev/mcp/facebook/?ref=gh-socialtap-mcp) | 21 | Posts, profiles, advertisers, comments and more |
| [Threads MCP](https://socialtap.dev/mcp/threads/?ref=gh-socialtap-mcp) | 6 | Posts, profiles, comments and contacts |
| [GitHub MCP](https://socialtap.dev/mcp/github/?ref=gh-socialtap-mcp) | 19 | Profiles, comments, contacts, repositories and more |
| [Spotify MCP](https://socialtap.dev/mcp/spotify/?ref=gh-socialtap-mcp) | 9 | Tracks, artists, transcripts, playlists and more |
| [Hacker News MCP](https://socialtap.dev/mcp/hackernews/?ref=gh-socialtap-mcp) | 10 | Stories, users, comments and jobs |
| [Pinterest MCP](https://socialtap.dev/mcp/pinterest/?ref=gh-socialtap-mcp) | 11 | Pins, profiles, contacts, boards and more |
| [Amazon MCP](https://socialtap.dev/mcp/amazon/?ref=gh-socialtap-mcp) | 10 | Posts, profiles, playlists, products and more |
| [Apple Music MCP](https://socialtap.dev/mcp/applemusic/?ref=gh-socialtap-mcp) | 7 | Tracks, artists, playlists and albums |
| [Fandom MCP](https://socialtap.dev/mcp/fandom/?ref=gh-socialtap-mcp) | 10 | Posts, comments, wikis, wiki pages and more |
| [Cosmos MCP](https://socialtap.dev/mcp/cosmos/?ref=gh-socialtap-mcp) | 7 | Posts, profiles and collections |
| [Google Maps MCP](https://socialtap.dev/mcp/googlemaps/?ref=gh-socialtap-mcp) | 8 | Posts, contributors, places and reviews |
| [Rumble MCP](https://socialtap.dev/mcp/rumble/?ref=gh-socialtap-mcp) | 7 | Posts, profiles, comments, transcripts and more |
| [Bluesky MCP](https://socialtap.dev/mcp/bluesky/?ref=gh-socialtap-mcp) | 6 | Posts, profiles, comments and contacts |
| [Google Ads Transparency Center MCP](https://socialtap.dev/mcp/google/?ref=gh-socialtap-mcp) | 4 | Advertisers, ads and suggestions |
| [Telegram MCP](https://socialtap.dev/mcp/telegram/?ref=gh-socialtap-mcp) | 6 | Posts, channels, contacts, web results and more |
| [Twitch MCP](https://socialtap.dev/mcp/twitch/?ref=gh-socialtap-mcp) | 6 | Videos, profiles, transcripts, contacts and more |
| [Snapchat MCP](https://socialtap.dev/mcp/snapchat/?ref=gh-socialtap-mcp) | 4 | Spotlights, profiles, comments and contacts |
| [SoundCloud MCP](https://socialtap.dev/mcp/soundcloud/?ref=gh-socialtap-mcp) | 4 | Tracks, artists and contacts |
| [TikTok Shop MCP](https://socialtap.dev/mcp/tiktokshop/?ref=gh-socialtap-mcp) | 4 | Products and reviews |
| [Kwai MCP](https://socialtap.dev/mcp/kwai/?ref=gh-socialtap-mcp) | 3 | Posts and profiles |
| [Truth Social MCP](https://socialtap.dev/mcp/truthsocial/?ref=gh-socialtap-mcp) | 3 | Posts and profiles |
| [Kick MCP](https://socialtap.dev/mcp/kick/?ref=gh-socialtap-mcp) | 2 | Posts and transcripts |
| [Linktree MCP](https://socialtap.dev/mcp/linktree/?ref=gh-socialtap-mcp) | 2 | Profiles and web results |
| [Apple Podcasts MCP](https://socialtap.dev/mcp/applepodcasts/?ref=gh-socialtap-mcp) | 1 | Transcripts |
| [Discord MCP](https://socialtap.dev/mcp/discord/?ref=gh-socialtap-mcp) | 1 | Usernames |
| [Komi MCP](https://socialtap.dev/mcp/komi/?ref=gh-socialtap-mcp) | 1 | Pages |
| [Lnk.Bio MCP](https://socialtap.dev/mcp/linkbio/?ref=gh-socialtap-mcp) | 1 | Profiles |
| [Linkme MCP](https://socialtap.dev/mcp/linkme/?ref=gh-socialtap-mcp) | 1 | Profiles |
| [Pillar MCP](https://socialtap.dev/mcp/pillar/?ref=gh-socialtap-mcp) | 1 | Pages |
| [Roblox MCP](https://socialtap.dev/mcp/roblox/?ref=gh-socialtap-mcp) | 1 | Usernames |
| [Yelp MCP](https://socialtap.dev/mcp/yelp/?ref=gh-socialtap-mcp) | 1 | Web results |

## Example

> Get me the LinkedIn post at linkedin.com/feed/update/urn:li:activity:7522801130767224832.

The agent calls `get_post`:

```json
{
  "platform": "linkedin",
  "url": "https://www.linkedin.com/feed/update/urn:li:activity:7522801130767224832/"
}
```

and reads a recorded answer like this one (long text and lists shortened):

```json
{
  "credits_charged": 1,
  "data": {
    "platform": "linkedin",
    "id": "7522801130767224832",
    "url": "https://www.linkedin.com/feed/update/urn:li:activity:7522801130767224832",
    "type": "link",
    "title": "World Bank says ‘small AI’ could transform developing countries",
    "text": "Useful advice for farmers, in their own language, on a phone they already have in their p…",
    "published_at": "2026-11-01T23:25:56Z",
    "author": {
      "username": "williamhgates",
      "display_name": "Bill Gates"
    },
    "hashtags": [],
    "metrics": {
      "comment_count": 242,
      "like_count": 1344
    },
    "approximate_fields": [],
    "unknown_fields": []
  },
  "meta": {
    "platform": "linkedin",
    "source": "page",
    "is_cached": false,
    "fetched_at": "2026-10-25T12:00:00Z",
    "input": {
      "kind": "post",
      "id": "7522801130767224832",
      "url": "https://www.linkedin.com/feed/update/urn:li:activity:7522801130767224832"
    }
  }
}
```

## Pricing

A tool call costs what the same API request costs, from 1 credit. Failed requests are free. Every account starts with 100 free credits. Listing the tools, `find_endpoint` and the docs tools are free and need no account. [Pricing](https://socialtap.dev/pricing/?ref=gh-socialtap-mcp).

## MCP Registry

Listed in the official MCP Registry as `dev.socialtap/mcp`: [server.json](server.json).

Also listed on [Glama](https://glama.ai/mcp/connectors/dev.socialtap/mcp) and [Raycast](https://www.raycast.com/raycast/model-context-protocol-registry).

## Without MCP

The same data is a REST API with one key and one JSON schema: [socialtap.dev/apis](https://socialtap.dev/apis/?ref=gh-socialtap-mcp).

SDKs: [TypeScript](https://github.com/SocialTapDev/socialtap-node) · [Python](https://github.com/SocialTapDev/socialtap-python) · [Go](https://github.com/SocialTapDev/socialtap-go).

Agent Skills for coding agents: `npx skills add SocialTapDev/social-media-skills` ([github.com/SocialTapDev/social-media-skills](https://github.com/SocialTapDev/social-media-skills)).

---

This repository is generated from the SocialTap catalog. Questions: support@socialtap.dev.
