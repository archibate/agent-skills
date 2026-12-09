# Known-site routes

| Domain / Pattern | Preferred path |
|---|---|
| `github.com` / `gist.github.com` | File via `raw.githubusercontent.com`; metadata via `gh repo view`; issue/PR via `gh issue view` / `gh pr view`; search: `api.github.com/search/{code,issues,repositories}?q=` (anonymous) — see `references/github.md` |
| `x.com` / `twitter.com` / `t.co` | `curl -sL https://api.fxtwitter.com/<user>/status/<id> \| jq` |
| `bilibili.com` | `bilibili-api` — fetches video title, description, comments |
| `youtube.com` / `youtu.be` | `yt-dlp --dump-json --skip-download` for title/description/metadata; `yt-dlp --write-auto-sub --sub-lang en --skip-download` for transcript |
| `arxiv.org` | `jina read https://arxiv.org/abs/<ID>` for abstract/metadata or `jina read https://arxiv.org/pdf/<ID>` for full text; `jina pdf <ID>` for figures/tables/equations — see `references/jina.md` |
| `ssrn.com` | Jina and plain `curl` are blocked; use the SSRN-specific Scrapling retrieval route — see `references/ssrn.md` |
| `mp.weixin.qq.com` (微信公众号) | Read `references/scrapling.md`; use `scripts/scrapling extract get <url> <output.md> --ai-targeted`; no browser needed |
| `www.cnblogs.com` (博客园) | Plain defuddle works — server-rendered HTML with the article body inline. For a user's post index: `curl -sL 'https://www.cnblogs.com/<user>/rss'` (Atom feed) |
| `blog.csdn.net` (CSDN) | Read `references/scrapling.md` — plain `curl` returns a JS-skeleton (content is JS-loaded) and defuddle hits 404 anti-bot. For a summary-only index: `curl -sL 'https://blog.csdn.net/<user>/rss/list'` returns RSS with 摘要 (not full bodies) |
| `zhihu.com` / `zhuanlan.zhihu.com` (知乎) | `scripts/fetch_zhihu.py <url>` — see `references/zhihu.md` |
| `juejin.cn` (掘金) | Read `references/scrapling.md` — Nuxt SPA; escalate to the `$computer-use` private browser if stealthy-fetch returns only shell |
| `segmentfault.com` (思否) | Read `references/scrapling.md` — custom HTTP 468 anti-bot; escalate to the `$computer-use` private browser if stealthy-fetch fails |
| `weibo.com` (微博) | Read `references/scrapling.md` — JS-rendered status pages; escalate to the `$computer-use` private browser if stealthy-fetch returns only chrome |
| `xiaohongshu.com` (小红书) | Read `references/scrapling.md` — aggressive anti-bot; escalate to the `$computer-use` private browser if stealthy-fetch fails |
| `douban.com` / `movie.douban.com` (豆瓣) | Desktop returns an anti-bot `载入中…` shell. Use the mobile host with an iPhone UA: `curl -sL -A 'Mozilla/5.0 (iPhone; CPU iPhone OS 16_0 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/16.0 Mobile/15E148 Safari/604.1' 'https://m.douban.com/movie/subject/<id>/' \| defuddle parse --markdown` — full server-rendered body (评分, 简介, 影评). If blocked, read `references/scrapling.md` |
| `58.com` (58 同城) | Rental listing pages challenge every cookie-less visitor with a NetEase Yidun captcha (click-the-characters or slider), whatever the IP, plain `curl` included. Use the `$computer-use` private browser with a named profile and have the user pass the captcha over screen sharing; it may ask twice in a row. Later sessions with that profile go straight in; the `xxzl*` cookies last a year |
| `y.qq.com` (QQ 音乐) | Hard — `stealthy-fetch` returns the homepage shell instead of song data. Use the `$computer-use` private browser with a named profile the user has logged into, or ask them to paste |
| `music.163.com` (网易云音乐) | Plain defuddle for basic info — `<title>` has song + artist. For lyrics / comments / playlists use the community-maintained `NeteaseCloudMusicApi` (self-hosted Node proxy over the internal API) |
| `wallstreetcn.com` (华尔街见闻) | Plain defuddle works — server-rendered with `_articleBody_…` class; no auth needed for public articles |
| `www.v2ex.com` (V2EX) | `curl -sL 'https://www.v2ex.com/api/topics/show.json?id=<id>' \| jq` — returns topic + full content; `api/replies/show.json?topic_id=<id>` for replies |
| `gitee.com` | **Known file path**: `curl -sL 'https://gitee.com/<owner>/<repo>/raw/<ref>/<path>'`. **Repo metadata**: `curl -sL 'https://gitee.com/api/v5/repos/<owner>/<repo>' \| jq`. Shape mirrors GitHub |
| `instagram.com` | `instaloader` CLI |
| `reddit.com` | Post + comments via Atom: `curl -sL 'https://www.reddit.com/r/<sub>/comments/<id>/.rss'` — the post is the first `<entry>` and each comment its own entry, full body in `<content>`, no auth. `.json` (403), `r.jina.ai`, and public redlib mirrors are blocked or CAPTCHA'd; scrapling's `stealthy-fetch` gets a CAPTCHA page too. On 429, wait and retry. Fall back to the OAuth API (PRAW / snoowrap) or the `$computer-use` private browser |
| `stackoverflow.com` / `*.stackexchange.com` / `superuser.com` / `serverfault.com` / `askubuntu.com` | Stack Exchange API; search: `/2.3/search/advanced?intitle=<q>` or `?q=<q>` — see `references/stackexchange.md` |
| `*.fandom.com` | Read `references/scrapling.md` — Fandom sits behind Cloudflare, plain `curl` returns the "Just a moment..." challenge regardless of path or User-Agent |
| Any other MediaWiki site — Wikipedia, Arch Wiki, cppreference, `*.wiki.gg`, etc. | Wikimedia-run wikis use the REST API + `prop=extracts`; third-party wikis use `?action=raw` or `api.php?action=parse`; search: `api.php?action=query&list=search&srsearch=<q>` (or `action=opensearch`) — see `references/mediawiki.md` |
| `www.rfc-editor.org` / any RFC | `curl -sL 'https://www.rfc-editor.org/rfc/rfc<N>.txt'` — canonical plaintext, no chrome. `.html` and `.json` also available (the JSON has metadata like obsoleted-by, authors, status) |
| `peps.python.org` | Individual PEP: `curl -sL 'https://peps.python.org/pep-<N>/'` (clean HTML). All PEPs indexed: `curl -sL 'https://peps.python.org/api/peps.json' \| jq` — number, title, status, authors, created date |
| `docs.claude.com` / `docs.anthropic.com` (Anthropic & Claude Code docs) | Append `.md` to the URL. Indexes: `platform.claude.com/llms.txt` (+ `llms-full.txt`) for API/SDK pages; `code.claude.com/llms.txt` for Claude Code |
| `news.ycombinator.com` | `curl -sL 'https://hn.algolia.com/api/v1/items/<id>' \| jq` — returns story + full comment tree as nested JSON; search: `hn.algolia.com/api/v1/search?query=<q>` (and `/search_by_date`) |
| `pypi.org` | `curl -sL 'https://pypi.org/pypi/<package>/json' \| jq -r '.info.description'` for README; `.info.summary` / `.info.version` for metadata |
| `npmjs.com` / `registry.npmjs.org` | `npm view <package> readme` for README; `curl -sL 'https://registry.npmjs.org/<package>' \| jq` for full metadata; search: `registry.npmjs.org/-/v1/search?text=<q>` |
| `lobste.rs` | append `.json` to the story URL (e.g. `lobste.rs/s/<id>.json`), fetch with `curl` |
| `dev.to` | `curl -sL 'https://dev.to/api/articles/<id>' \| jq -r '.title, .body_markdown'` — `<id>` is the numeric article ID |
| `*.substack.com` | `<subdomain>.substack.com/feed` — RSS with full post HTML in `<content:encoded>` |
| `medium.com` / `*.medium.com` | `curl -sL 'https://medium.com/feed/@<user>'` — RSS returns the last ~10 posts with full `content:encoded` HTML. Direct article URLs return a ~4KB paywall shell. If a public piece isn't in the user's recent feed, read `references/scrapling.md`; do not bypass paywalls |
| `bsky.app` | `curl -sL 'https://public.api.bsky.app/xrpc/app.bsky.feed.getPostThread?uri=<at-uri>' \| jq` — no auth needed for public posts; convert `bsky.app/profile/<handle>/post/<rkey>` to `at://<handle>/app.bsky.feed.post/<rkey>` |
| `gitlab.com` | **Known file path** (preferred): `curl -sL https://gitlab.com/<owner>/<repo>/-/raw/<ref>/<path>`. **Repo metadata / MR / issue bodies**: `curl -sL 'https://gitlab.com/api/v4/projects/<owner>%2F<repo>' \| jq` (URL-encode the slash in the project path); search: `api/v4/search?scope=projects&search=<q>` |
| `codeberg.org` / any Gitea or Forgejo instance | **Known file path**: `curl -sL https://codeberg.org/<owner>/<repo>/raw/branch/<ref>/<path>`. **Metadata**: `curl -sL 'https://codeberg.org/api/v1/repos/<owner>/<repo>' \| jq` |
| `crates.io` | `curl -sL 'https://crates.io/api/v1/crates/<crate>' \| jq` for metadata; `.../<version>/readme` for README |
| `issues.chromium.org` | Jina and plain `curl` often return only a sign-in/CAPTCHA shell. Search the issue ID with WebSearch or `$web-search` for public snippets; otherwise use the `$computer-use` private browser |
| `formulae.brew.sh` / any `brew` formula | `curl -sL 'https://formulae.brew.sh/api/formula/<name>.json' \| jq` — name, desc, versions, deps, caveats |
| `aur.archlinux.org` | `curl -sL 'https://aur.archlinux.org/rpc/v5/info/<pkg>' \| jq -r '.results[0]'` — Name, Version, Description, Maintainer, Depends, URL; search: `rpc/v5/search/<pkg>` |
| `doi.org` / any bare DOI | `curl -sL 'https://api.crossref.org/works/<doi>' \| jq -r '.message \| .title[0], (.author[].family \| tostring)'` — reliable for title + authors + citation metadata (abstract hit-or-miss). For full text, resolve the DOI to its publisher URL, then use `jina read <publisher-url>` — see `references/jina.md`; fall back to the ladder if retrieval fails |
| Any Discourse forum (`discuss.python.org`, `meta.discourse.org`, `forum.rust-lang.org`, `discuss.pytorch.org`, etc.) | Append `.json` to the topic URL: `curl -sL '<forum>/t/<slug>/<id>.json' \| jq` — returns topic + all posts in `post_stream.posts`; search: `<forum>/search.json?q=<q>` |
| `huggingface.co` | README via `<repo>/raw/main/README.md`; metadata via `/api/models`, `/api/datasets`, `/api/papers`; search: `/api/models?search=<q>` (and `/api/datasets?search=`) — see `references/huggingface.md` |
| `web.archive.org` / any Wayback lookup | **Find closest snapshot**: `curl -sL 'https://archive.org/wayback/available?url=<url>&timestamp=<YYYYMMDD>' \| jq`. **Fetch raw archived response**: `curl -sL 'https://web.archive.org/web/<timestamp>id_/<url>'` — the `id_` suffix strips Wayback's toolbar injection and returns the original response body |
| `store.steampowered.com` | `curl -sL 'https://store.steampowered.com/api/appdetails?appids=<appid>&cc=us&l=en' \| jq -r '.["<appid>"].data'` — name, short_description, release_date, developers, categories, price |
| `speedrun.com` | `curl -sL 'https://www.speedrun.com/api/v1/games/<slug>' \| jq` — game metadata; further endpoints at `/games/<id>/categories`, `/runs?game=<id>` for leaderboards |
| Any WordPress site (self-hosted or `*.wordpress.com`) | `curl -sL '<site>/wp-json/wp/v2/posts?per_page=10' \| jq` for recent posts; `/wp-json/wp/v2/posts/<id>` for a single post (`.content.rendered` has the HTML body); search: `wp-json/wp/v2/posts?search=<q>`. Works on any WP install with the REST API enabled — still the default |
| `openlibrary.org` | `curl -sL 'https://openlibrary.org/works/OL<id>W.json' \| jq` for works; `/isbn/<isbn>.json` for ISBN lookup; `/authors/OL<id>A.json` for authors. Note: `.description` is sometimes a string, sometimes `{type, value}` — handle both |
| `gutenberg.org` (Project Gutenberg) | `curl -sL 'https://www.gutenberg.org/cache/epub/<id>/pg<id>.txt'` — full plaintext of out-of-copyright books |

## Extraction routes

These routes apply when the requested operation matches; ordinary page-text fetching keeps the fallback ladder.

| Requested operation | Preferred path |
|---|---|
| Anti-bot / Cloudflare / Turnstile challenge; blocked 403/503 response | The `$computer-use` private browser; if still blocked, read `references/scrapling.md` and set up its dependencies only when selecting that backend |
| PDF figures, tables, or equations | `jina pdf <url>`; use `--type figure,table` to select figures/tables — read `references/jina.md` |
| Page links or images | `jina read <url> --links --images` — read `references/jina.md` |
| Page screenshot | `jina screenshot <url> -o page.png` — read `references/jina.md` |
| Publication or update date estimate | `jina datetime <url>` — read `references/jina.md` |
