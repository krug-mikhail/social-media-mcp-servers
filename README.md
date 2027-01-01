# Social media MCP servers

Which hosted MCP servers let Claude, ChatGPT, Cursor or another assistant **schedule and publish posts** on Instagram, TikTok, LinkedIn, YouTube and the rest, and what each one gives you for free. Taken from the vendors' own pages, checked on **31 December 2026 and 1 January 2027**.

> **Disclosure:** we make one of them, Warmr. It is marked "ours", and its weak points are listed below like everyone else's.

| Server | Free plan with MCP | Networks | Address |
|---|---|---|---|
| [Buffer](https://buffer.com/mcp) | 3 channels, 10 queued posts each | 11 | `https://mcp.buffer.com/mcp` |
| [Metricool](https://metricool.com/metricool-mcp-claude/) | 20 posts a month, no LinkedIn or X | 11 | `https://ai.metricool.com/mcp` |
| [Pallyy](https://pallyy.com/features/mcp) | 15 posts a month, images only | 10 | `https://app.pallyy.com/mcp` |
| [Warmr](https://warmr.pt-pro.ch/en/ai-assistant) (ours) | 12 posts a month per network | 4 | `https://warmr.pt-pro.ch/app/mcp` |
| [Postproxy](https://postproxy.dev/mcp/) | 10 posts a month | 11 | `https://mcp.postproxy.dev/mcp` |
| [PostSyncer](https://postsyncer.com/ai-mcp) | 2 accounts, 10 posts a month | 12 | `https://postsyncer.com/mcp` |
| [Upload-Post](https://www.upload-post.com/mcp/) | 10 uploads a month, no TikTok or X | 22 | `https://mcp.upload-post.com/mcp` |
| [RepeatPost](https://www.repeatpost.com/mcp) | 3 channels, 10 queued posts each | not checked | `https://api.repeatpost.com/mcp` |
| [Socialync](https://www.socialync.io/features/mcp) | 3 posts a month, no X | 9 | `https://mcp.socialync.io/mcp` |
| [Postiz](https://docs.postiz.com/mcp/introduction) | Self-hosted, or 7-day trial | 13 | `https://mcp.postiz.com/mcp-oauth-dynamic` |
| [PostEverywhere](https://posteverywhere.ai/mcp.md) | No, 7-day trial | 10 | `https://mcp.posteverywhere.ai` |
| [Blotato](https://www.blotato.com/mcp) | No, 7-day trial with a card | 9 | `https://mcp.blotato.com/mcp` |
| [Publer](https://publer.com/help/en/article/how-to-set-up-and-use-publers-mcp-server-14orlq0/) | No, MCP needs a paid plan ⚠️ | 12 | `https://mcp.publer.com` |

The networks column counts everything a server can publish to. Free plans may cover fewer. Servers with a free plan come first.

⚠️ Publer's own pages disagree: the help centre says the Enterprise plan, a blog post says Business.

The same data, with the network names, prices and source links, is in [`servers.json`](servers.json).

## Which one to pick

- **You want many networks for free:** Buffer. Pick any 3 channels, X included.
- **You want statistics too:** Metricool keeps 30 days of them on the free plan, without LinkedIn and X.
- **You want your own server:** Postiz. It is open source (AGPL-3.0), and the hosted version is paid.
- **You post a little on Instagram, TikTok, LinkedIn and YouTube:** Warmr counts 12 posts a month on each network separately.
- **You only post images:** Pallyy's free plan is enough. It does not take videos.

## What Warmr cannot do

No Facebook, X, Threads or Pinterest. One account per network on the free plan. No LinkedIn statistics. YouTube means Shorts only. The support team speaks French and English.

## Good to know

- **Claude's free plan allows one custom connector** ([source](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)). Eleven of these servers are also in Claude's own connector directory, so look there first.
- **Instagram needs a professional account** (business or creator). No tool can publish to a personal one through the official API.
- **Ask what happens before a post goes out.** Some servers publish as soon as the assistant calls the tool. Test with a draft first.

## Connect one in Claude Code

```bash
claude mcp add --transport http buffer https://mcp.buffer.com/mcp
```

Change the name and the address for another server. Your assistant opens the vendor's sign-in page the first time.

## Something wrong or missing?

Open an issue with a link to the vendor's page. We list servers that publish posts, have an official page about their MCP server, and work without installing anything (Postiz is the exception, because you can do both).

Related: [official publishing limits of each network](https://github.com/krug-mikhail/social-publishing-limits), as JSON.

Made by PT-PRO in Lausanne, the team behind [Warmr](https://warmr.pt-pro.ch/en/ai-assistant?utm_source=github).
