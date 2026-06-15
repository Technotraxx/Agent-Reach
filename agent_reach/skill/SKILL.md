---
name: agent-reach
description: >
  MUST USE when user wants to research/search/look up/find anything
  on the internet — e.g. "do a full-web research on X" / "research X for me" /
  "look up X" / "search X" / "see what people think of X" / "what discussions
  are there about X" / research this topic.

  Also MUST USE when user mentions any platform or shares any URL/link:
  XiaoHongShu/xiaohongshu/xhs, Twitter/X, Bilibili, Reddit, V2EX,
  LinkedIn/jobs/recruiting, YouTube, GitHub code search, Xiaoyuzhou Podcast,
  Xueqiu/stock quotes, RSS feeds, or any web URL.

  13 platforms, multi-backend routing (OpenCLI / per-platform CLIs / APIs).
  Zero config for 6 channels. Run `agent-reach doctor --json` to see which
  backend serves each platform right now.

  NOT for: writing reports / data analysis / translation and other content
  processing (this skill only FETCHES internet content); posting / commenting /
  liking and other write operations; platforms that already have a dedicated
  skill (use that dedicated skill first).

  【Routing】SKILL.md contains the routing table and common commands; for
  complex cases read the matching category file under references/*.md as needed.
  Categories: search / social (XiaoHongShu/Twitter/Bilibili/V2EX/Reddit) / career(LinkedIn) / dev(github) / web(web pages/articles/RSS) / video(YouTube/Bilibili/podcasts).
triggers:
  - research: research/full-web research/research for me/look into/deep dive
  - search: search/look up/find/search for/help me search/see what people say
  - social:
    - XiaoHongShu: xiaohongshu/xhs/XiaoHongShu/红书
    - Twitter: twitter/X/x.com/tweets
    - Bilibili: bilibili/b站/哔哩哔哩
    - V2EX: v2ex
    - Reddit: reddit
  - career: recruiting/positions/job hunting/linkedin/LinkedIn/find a job
  - dev: github/code/repo/gh/issue/pr/branch/commit
  - web: web page/link/article/rss/read this/open this
  - video: youtube/video/podcast/subtitles/Xiaoyuzhou/transcription/yt
  - finance: Xueqiu/stocks/stock/xueqiu/quotes/funds
metadata:
  openclaw:
    homepage: https://github.com/Panniantong/Agent-Reach
---

# Agent Reach — internet capability router

13 platforms, multiple backends. **When this skill exists, you must use it to access these platforms — do not invent your own approach.**

## Standing rules (apply for the whole session)

1. **Health-check before acting**: for multi-backend platforms (XiaoHongShu/Reddit/Bilibili/Twitter), first run
   `agent-reach doctor --json` and pick the command group based on each platform's `active_backend` field.
2. **Announce what you are using**: before starting work, say "using agent-reach, platform X / backend Y".
3. **On failure, follow the retry chain in references/** — do not guess commands.
4. **For full-web research tasks**: combine multiple platforms (Exa search + Twitter/Reddit for discussions + XiaoHongShu/Bilibili for Chinese-language context), collect in parallel, then synthesize.
5. **Watch versions for the user**: after finishing a substantial research / multi-platform task, run
   `agent-reach check-update` on the side (fast, one API call). If a new version exists, append one line to your wrap-up:
   "Agent Reach has a new version vX.Y.Z, copy this line to me to update: 帮我更新 Agent Reach：
   https://raw.githubusercontent.com/Panniantong/agent-reach/main/docs/update.md".
   Do not interrupt the current task to update, and do not repeatedly remind about the same version.

## Routing table

| User intent | Category | Details |
|---------|------|---------|
| Web search / code search | search | [references/search.md](references/search.md) |
| XiaoHongShu/Twitter/Bilibili/V2EX/Reddit | social | [references/social.md](references/social.md) |
| Recruiting/positions/LinkedIn | career | [references/career.md](references/career.md) |
| GitHub/code | dev | [references/dev.md](references/dev.md) |
| Web pages/articles/RSS | web | [references/web.md](references/web.md) |
| YouTube/Bilibili/podcast subtitles | video | [references/video.md](references/video.md) |

## Zero-config quick commands

```bash
# Exa web search
mcporter call 'exa.web_search_exa(query: "query", numResults: 5)'

# Read any web page
curl -s "https://r.jina.ai/URL"

# GitHub search
gh search repos "query" --sort stars --limit 10

# YouTube subtitles (NOTE: never use yt-dlp for Bilibili, see video.md)
yt-dlp --write-sub --skip-download -o "/tmp/%(id)s" "URL"

# V2EX trending
curl -s "https://www.v2ex.com/api/topics/hot.json" -H "User-Agent: agent-reach/1.0"

# Bilibili search (bili-cli, no login needed)
bili search "query" --type video -n 5
```

## Login-backed platforms (pick command by doctor's active_backend)

```bash
# Twitter search (twitter-cli preferred; retry chain on failure in social.md)
twitter search "query" -n 10

# Reddit (no zero-config path: OpenCLI or rdt-cli, login required)
opencli reddit search "query" -f yaml   # desktop
rdt search "query" --limit 10            # legacy/server

# XiaoHongShu (desktop prefers OpenCLI)
opencli xiaohongshu search "query" -f yaml
```

## Environment check

```bash
# Check available channels and the currently active backend for each platform
agent-reach doctor --json
```

## Workspace rules

**Do not create files in the agent workspace.** Use `/tmp/` for temporary output and `~/.agent-reach/` for persistent data.

## Detailed references

Based on the user's needs, read the matching detailed reference:

- [Search tools](references/search.md) — Exa AI search
- [Social media](references/social.md) — XiaoHongShu, Twitter, Bilibili, V2EX, Reddit (multi-backend command groups)
- [Career & recruiting](references/career.md) — LinkedIn
- [Dev tools](references/dev.md) — GitHub CLI
- [Web reading](references/web.md) — Jina Reader, RSS
- [Video & podcasts](references/video.md) — YouTube, Bilibili, Xiaoyuzhou

## Configure a channel

If a channel needs configuration, fetch the install guide:
https://raw.githubusercontent.com/Panniantong/agent-reach/main/docs/install.md

The user only needs to provide cookies; the agent handles the rest of the configuration.
