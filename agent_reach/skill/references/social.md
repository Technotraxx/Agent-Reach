# Social media & communities

XiaoHongShu, Twitter/X, Bilibili, V2EX, Reddit.

## XiaoHongShu / XHS (multi-backend)

XiaoHongShu has three backends. **First run `agent-reach doctor --json` to see which `active_backend` xiaohongshu is on**, then use the matching command group.

### Backend A: OpenCLI (preferred on desktop, reuses the browser login session)

```bash
# Search notes
opencli xiaohongshu search "query" -f yaml

# Read note body + engagement data (use the full URL from search results, including xsec_token)
opencli xiaohongshu note "NOTE_URL" -f yaml

# Comments (supports nested replies)
opencli xiaohongshu comments NOTE_ID -f yaml

# Home recommendation feed
opencli xiaohongshu feed -f yaml

# Public notes on a user's profile page
opencli xiaohongshu user USER_ID -f yaml
```

> Requires Chrome to be open with the OpenCLI extension installed. An AUTH_REQUIRED error means XiaoHongShu is not logged in in the browser; just have the user log in once in Chrome.

### Backend B: xiaohongshu-mcp (server scenario)

```bash
# When not logged in: check status first, then fetch a QR code for the user to scan
mcporter call 'xiaohongshu.check_login_status()' --timeout 120000
mcporter call 'xiaohongshu.get_login_qrcode()' --timeout 120000

# Search
mcporter call 'xiaohongshu.search_feeds(keyword: "query")' --timeout 120000

# Note detail + comments (take feed_id and xsec_token from search results)
mcporter call 'xiaohongshu.get_feed_detail(feed_id: "...", xsec_token: "...")' --timeout 120000
```

> The first call automatically downloads a headless browser (~150MB), so always include `--timeout 120000`. When not logged in, search will hang, so call check_login_status first.

### Backend C: xhs-cli (legacy fallback, upstream discontinued as of 2026-03)

```bash
xhs search "query"          # Search
xhs read NOTE_ID_OR_URL     # Read note (must use the URL/ID from search results, not a bare note_id)
xhs comments NOTE_ID_OR_URL # Comments
xhs hot                     # Trending
xhs feed                    # Recommendations
```

> Known to be unstable: `xhs user` / `xhs user-posts` / `xhs favorites` may return API error (upstream is discontinued and unmaintained). New users are advised to go straight to backend A/B.

### General notes

> **xsec_token restriction**: XiaoHongShu enforces an xsec_token mechanism, so **you cannot read with a bare note_id directly**. Correct flow: search/feed first to get results, then read using the full URL/ID from the results. This is the same across all three backends.
>
> **Rate control**: high-frequency requests (batch search, deep comment paging) trigger CAPTCHAs; this platform restriction cannot be bypassed. Wait 2-3 seconds between operations.
>
> **Write operations (posting/commenting/liking)**: read-only is recommended. xhs-cli v0.6.x write operations may return 406 due to signature issues.

## Twitter/X (twitter-cli)

### Stable commands

```bash
# Home timeline (most stable)
twitter feed -n 20

# Read a single tweet (with replies)
twitter tweet URL_OR_ID

# Read a long-form post / X Article
twitter article URL_OR_ID

# User timeline
twitter user-posts @username -n 20

# User profile
twitter user @username
```

### Commands that may be unstable

```bash
# Search tweets (Twitter frequently changes GraphQL endpoints, may 404)
twitter search "query" -n 10

# likes (after 2024 you can only see your own, platform restriction)
twitter likes
```

### Retry chain when search fails (run in order, stop on success)

1. Retry once directly (intermittent failures are common): `twitter search "query" -n 10`
2. Upgrade and try again: `pipx upgrade twitter-cli && twitter search "query" -n 10`
3. Switch to the OpenCLI fallback (desktop, reuses the browser login session): `opencli twitter search "query" -f yaml`
4. If none work, route around it with stable commands like `twitter feed` / `twitter user-posts @somebody`

### Important notes

> **Install**: `pipx install twitter-cli` (make sure it is v0.8.5+)
>
> **Authentication**: recommended to export via Cookie-Editor and set the environment variables `TWITTER_AUTH_TOKEN` + `TWITTER_CT0`. Automatic extraction is not available in SSH/Docker/headless environments.
>
> **IP anti-bot controls**: do not make frequent calls from VPS/datacenter IPs, especially followers/following, as there is an account-ban risk. Use a residential proxy or a local environment.
>
> **OpenCLI fallback**: if OpenCLI is installed on the desktop, the full set `opencli twitter search/article/user-posts -f yaml` is available (uses the browser login session, no cookie environment variables needed).
>
> **Output format**: recommended to use `--yaml` or `--json` for structured output, which is friendlier for AI agents.

## Bilibili

> ⚠️ **Do not use yt-dlp to read Bilibili** (anti-bot controls now fully block it with 412, no workaround in testing). Use bili-cli / OpenCLI.

```bash
# Search / trending / video detail (bili-cli, read-only, no login needed)
bili search "query" --type video -n 5
bili hot -n 10
bili video BVxxx

# Subtitles (OpenCLI, requires desktop Chrome)
opencli bilibili subtitle BVxxx
```

> For detailed commands (audio transcription, direct API fallback) see [references/video.md](video.md).

## V2EX (public API)

No authentication required; call the public API directly.

### Trending topics

```bash
curl -s "https://www.v2ex.com/api/topics/hot.json" -H "User-Agent: agent-reach/1.0"
```

### Node topics

```bash
# node_name e.g.: python, tech, jobs, qna, programmers
curl -s "https://www.v2ex.com/api/topics/show.json?node_name=python&page=1" -H "User-Agent: agent-reach/1.0"
```

### Topic detail

```bash
# Get topic_id from the URL, e.g. https://www.v2ex.com/t/1234567
curl -s "https://www.v2ex.com/api/topics/show.json?id=TOPIC_ID" -H "User-Agent: agent-reach/1.0"
```

### Topic replies

```bash
curl -s "https://www.v2ex.com/api/replies/show.json?topic_id=TOPIC_ID&page=1" -H "User-Agent: agent-reach/1.0"
```

### User info

```bash
curl -s "https://www.v2ex.com/api/members/show.json?username=USERNAME" -H "User-Agent: agent-reach/1.0"
```

### Python usage example

```python
from agent_reach.channels.v2ex import V2EXChannel

ch = V2EXChannel()

# Get trending posts
topics = ch.get_hot_topics(limit=10)
for t in topics:
    print(f"[{t['node_title']}] {t['title']} ({t['replies']} replies)")

# Get node posts
node_topics = ch.get_node_topics("python", limit=5)

# Get post detail + replies
topic = ch.get_topic(1234567)
print(topic["title"], "—", topic["author"])

# Get user info
user = ch.get_user("Livid")
```

> **Node list**: https://www.v2ex.com/planes

## Reddit (multi-backend, login required)

**Reddit has no zero-config path**: the anonymous `.json` endpoint is now blocked (403), and the official API has essentially stopped approving manual review applications since 2025-11. Both backends rely on a login session, so first run `agent-reach doctor --json` to see reddit's `active_backend`. Access from mainland China requires a proxy.

### Backend A: OpenCLI (preferred on desktop, reuses the browser login session)

```bash
# Search posts
opencli reddit search "query" -f yaml

# Read full post + comments
opencli reddit read POST_ID -f yaml

# Browse subreddit / hot / Popular
opencli reddit subreddit LocalLLaMA -f yaml
opencli reddit hot -f yaml
opencli reddit popular -f yaml

# subreddit meta info (subscriber count, description)
opencli reddit subreddit-info LocalLLaMA -f yaml
```

> Requires Chrome to be open and logged in to reddit.com in the browser.

### Backend B: rdt-cli (legacy/server fallback, upstream discontinued as of 2026-03)

```bash
rdt search "query" --limit 10   # Search posts
rdt read POST_ID                # Read full post + comments
rdt sub python --limit 20       # Browse subreddit
rdt popular --limit 10          # Browse trending
rdt all --limit 10              # Browse /r/all
```

> **Install**: `pipx install 'git+https://github.com/public-clis/rdt-cli.git'` (the PyPI version is outdated, install v0.4.2+ from GitHub). Run `rdt login` first before you can search and read (on a server with no browser, write the Cookie manually, see the doctor prompt).
> Recommended to use `--yaml` output, which is friendlier for AI agents.

### Advanced option: official API + PRAW (only for users who already have credentials)

Users who registered a Reddit script app before 2025-11 (holding a client_id/client_secret) can use PRAW via the official API (100 QPM free). New applications require manual review and personal projects are essentially never approved, so **do not recommend new users take this route**.
