# Source registry

Tier 1 is read every run and must be covered before collection stops. Tier 2 is read every run as extra signal. Tier 3 is read on the first run of each month. `status` is `active`, `paused`, or `excluded`. `last_yield` is the number of candidates whose evidence cited the source in the most recent run. The routine updates `last_yield` and `note`; Stephen edits everything else.

`how_read` values: `reddit` (the official Reddit API, only when credentials are set; otherwise the row is skipped and the `tavily` rows cover Reddit), `tavily` (Reddit posts through the Tavily search API restricted to reddit.com; needs `TAVILY_API_KEY`), `hn` (Algolia API), `rss` (feed URL in `queries`), `fetch` (plain page fetch), `search` (web search with the queries listed).

## Reddit

Reddit's RSS feeds ended on 2026-11-13, its `.json` endpoints return 403 from the cloud sandbox, and web search returns no Reddit pages. Self-serve app registration stopped in late 2025, so API credentials exist only if Reddit approves an application (developer request form, submitted 2026-10-27). With `REDDIT_CLIENT_ID` and `REDDIT_CLIENT_SECRET` set on the cloud environment, the routine reads every row below through the official API at `oauth.reddit.com` (100 requests a minute, every subreddit's top listing and every query). Without them the routine skips these rows and reads Reddit through the Tavily rows in the next section. A skipped row is not a failure. `last_yield` then counts the candidates citing that subreddit through Tavily.

| source | type | tier | how_read | queries | status | last_yield | note |
|---|---|---|---|---|---|---|---|
| r/ClaudeAI | reddit | 1 | reddit | claude, "claude code", revenue, "saved me", clients | active | 0 | |
| r/ClaudeCode | reddit | 1 | reddit | revenue, MRR, clients, "built a", "saved me" | active | 1 | |
| r/Anthropic | reddit | 1 | reddit | claude, "use case", revenue | active | 0 | |
| r/claude | reddit | 1 | reddit | "use claude", revenue, "saved me" | active | 0 | |
| r/claudexplorers | reddit | 1 | reddit | planning, family, kids, "saved me", workflow | active | 0 | |
| r/ClaudeHomies | reddit | 1 | reddit | planning, family, kids, "saved me", workflow | active | 0 | |
| r/indiehackers | reddit | 1 | reddit | claude, "claude code", MRR | active | 0 | |
| r/SideProject | reddit | 1 | reddit | claude, "claude code" | active | 0 | |
| r/SaaS | reddit | 1 | reddit | claude, "claude code" | active | 0 | |
| r/microsaas | reddit | 1 | reddit | claude, "claude code" | active | 0 | |
| r/VibeCodingSaaS | reddit | 1 | reddit | claude, MRR | active | 0 | |
| r/NoCodeSaaS | reddit | 1 | reddit | claude | active | 0 | |
| r/Entrepreneur | reddit | 1 | reddit | claude, "ai agent" revenue | active | 0 | |
| r/EntrepreneurRideAlong | reddit | 1 | reddit | claude, "ai" revenue | active | 0 | |
| r/startups | reddit | 1 | reddit | claude, "claude code" | active | 0 | |
| r/smallbusiness | reddit | 1 | reddit | claude, "ai saved" | active | 0 | |
| r/sweatystartup | reddit | 1 | reddit | claude, ai | active | 0 | |
| r/Business_Ideas | reddit | 1 | reddit | claude, ai | active | 0 | |
| r/freelance | reddit | 1 | reddit | claude, "ai clients" | active | 0 | |
| r/Upwork | reddit | 1 | reddit | claude, "ai" | active | 0 | |
| r/consulting | reddit | 1 | reddit | claude, "ai" | active | 0 | |
| r/passive_income | reddit | 1 | reddit | claude, ai | active | 0 | |
| r/digitalnomad | reddit | 1 | reddit | claude, "ai income" | active | 0 | |
| r/ChatGPTCoding | reddit | 1 | reddit | claude, "claude code", revenue, clients | active | 0 | |
| r/vibecoding | reddit | 1 | reddit | claude, MRR, revenue, "saved me" | active | 0 | |
| r/aipromptprogramming | reddit | 1 | reddit | claude, revenue | active | 0 | |
| r/AI_Agents | reddit | 1 | reddit | claude, revenue, clients | active | 0 | |
| r/LLMDevs | reddit | 1 | reddit | claude, "in production", revenue | active | 0 | |
| r/AgentsOfAI | reddit | 1 | reddit | claude, revenue | active | 0 | |
| r/AiBuilders | reddit | 1 | reddit | claude, revenue | active | 0 | |
| r/PromptEngineering | reddit | 1 | reddit | claude, "saved me", workflow | active | 0 | |
| r/automation | reddit | 1 | reddit | claude, "saved me", clients | active | 0 | |
| r/n8n | reddit | 1 | reddit | claude, clients, revenue | active | 0 | |
| r/Parenting | reddit | 1 | reddit | claude, "ai" planning, schedule | active | 0 | |
| r/daddit | reddit | 1 | reddit | claude, "ai" planning | active | 0 | |
| r/Mommit | reddit | 1 | reddit | claude, "ai" planning | active | 0 | |
| r/getdisciplined | reddit | 1 | reddit | claude, "ai" planning | active | 0 | |
| r/personalfinance | reddit | 1 | reddit | claude, "ai" budget | active | 0 | |
| r/budget | reddit | 1 | reddit | claude, ai | active | 0 | |
| r/MealPrepSunday | reddit | 1 | reddit | claude, ai | active | 0 | |
| r/travel | reddit | 1 | reddit | claude, "ai itinerary" | active | 0 | |
| r/HomeImprovement | reddit | 1 | reddit | claude, ai | active | 0 | |
| r/homeschool | reddit | 1 | reddit | claude, ai | active | 0 | |
| r/ProductManagement | reddit | 2 | reddit | claude, "ai" workflow, "saved me" | active | 0 | |
| r/dataengineering | reddit | 2 | reddit | claude, "claude code" | active | 0 | |
| r/datascience | reddit | 2 | reddit | claude, "claude code" | active | 0 | |
| r/analytics | reddit | 2 | reddit | claude, ai | active | 0 | |
| r/BusinessIntelligence | reddit | 2 | reddit | claude, ai | active | 0 | |
| r/ExperiencedDevs | reddit | 2 | reddit | claude, "claude code" | active | 0 | |
| r/productivity | reddit | 2 | reddit | claude, "ai" workflow | active | 0 | |
| r/ChatGPT | reddit | 2 | reddit | "make money", "saved me", planning | active | 0 | |
| r/ChatGPTPro | reddit | 2 | reddit | workflow, "saved me", revenue | active | 0 | |
| r/OpenAI | reddit | 2 | reddit | claude, "switched to claude" | active | 0 | |
| r/ArtificialInteligence | reddit | 2 | reddit | claude, "use case", revenue | active | 0 | |
| r/artificial | reddit | 2 | reddit | claude, "use case" | active | 0 | |
| r/cursor | reddit | 2 | reddit | claude, revenue, clients | active | 0 | |
| r/Substack | reddit | 2 | reddit | claude, ai | active | 0 | |
| r/content_marketing | reddit | 2 | reddit | claude, ai | active | 0 | |
| r/copywriting | reddit | 2 | reddit | claude, ai clients | active | 0 | |
| r/SEO | reddit | 2 | reddit | claude, "claude code" | active | 0 | |
| r/blogging | reddit | 2 | reddit | claude, ai | active | 0 | |
| r/selfpublish | reddit | 2 | reddit | claude, ai | active | 0 | |
| r/Etsy | reddit | 2 | reddit | claude, ai | active | 0 | |
| r/printondemand | reddit | 2 | reddit | claude, ai | active | 0 | |
| r/singularity | reddit | - | - | - | excluded | 0 | speculation, not use |
| r/MakeMoneyOnline | reddit | - | - | - | excluded | 0 | low quality |
| r/beermoney | reddit | - | - | - | excluded | 0 | low quality |
| r/ClaudeAIJailbreak | reddit | - | - | - | excluded | 0 | off purpose |

## Reddit through the Tavily search API

Used when `TAVILY_API_KEY` is set on the cloud environment. Each query is restricted to reddit.com and the past week, returns up to 20 posts with an excerpt, and the routine spends at most 40 searches a run (free plan: 1,000 a month). Google's Custom Search JSON API was tried first and is closed to new customers.

| source | type | tier | how_read | queries | status | last_yield | note |
|---|---|---|---|---|---|---|---|
| Google: Claude money | search | 1 | tavily | "claude code" (MRR OR revenue OR clients OR "paying customers") | active | 0 | W52: Tavily returned 0 reddit.com results for every query (10 row queries plus 3 checks); key works without the domain filter; Reddit not covered |
| Google: Claude built | search | 1 | tavily | "built with claude" OR "claude code" ("I built" OR shipped OR launched) | active | 0 | W52: Tavily returned 0 reddit.com results for every query (10 row queries plus 3 checks); key works without the domain filter; Reddit not covered |
| Google: Claude saved time | search | 1 | tavily | claude ("saved me" OR "hours a week" OR "my workflow") | active | 0 | W52: Tavily returned 0 reddit.com results for every query (10 row queries plus 3 checks); key works without the domain filter; Reddit not covered |
| Google: Claude freelance | search | 1 | tavily | claude (upwork OR freelance OR consulting OR clients) | active | 0 | W52: Tavily returned 0 reddit.com results for every query (10 row queries plus 3 checks); key works without the domain filter; Reddit not covered |
| Google: Claude family | search | 1 | tavily | claude (kids OR family OR parenting OR household OR "meal plan") | active | 0 | W52: Tavily returned 0 reddit.com results for every query (10 row queries plus 3 checks); key works without the domain filter; Reddit not covered |
| Google: Claude planning | search | 1 | tavily | claude (budget OR trip OR itinerary OR schedule OR "weekly review") | active | 0 | W52: Tavily returned 0 reddit.com results for every query (10 row queries plus 3 checks); key works without the domain filter; Reddit not covered |
| Google: Claude agents | search | 1 | tavily | claude (agent OR automation OR n8n OR MCP) (clients OR revenue OR "saved me") | active | 0 | W52: Tavily returned 0 reddit.com results for every query (10 row queries plus 3 checks); key works without the domain filter; Reddit not covered |
| Google: Claude data work | search | 1 | tavily | claude (dashboard OR SQL OR "data pipeline" OR analytics OR PRD) ("I built" OR "saved me") | active | 0 | W52: Tavily returned 0 reddit.com results for every query (10 row queries plus 3 checks); key works without the domain filter; Reddit not covered |
| Google: Claude side project | search | 1 | tavily | claude ("side project" OR "micro saas" OR "indie") (users OR revenue) | active | 0 | W52: Tavily returned 0 reddit.com results for every query (10 row queries plus 3 checks); key works without the domain filter; Reddit not covered |
| Google: Claude content | search | 2 | tavily | claude (newsletter OR substack OR youtube OR etsy) (revenue OR subscribers OR sales) | active | 0 | W52: Tavily returned 0 reddit.com results for every query (10 row queries plus 3 checks); key works without the domain filter; Reddit not covered |

## Forums and aggregators

| source | type | tier | how_read | queries | status | last_yield | note |
|---|---|---|---|---|---|---|---|
| Hacker News | forum | 1 | hn | claude, "claude code", anthropic | active | 10 | W52: Algolia API read (claude, claude code, anthropic stories plus ask_hn, show_hn; 509 stories) with URL-encoded numericFilters (raw > now returns 400), plus item text and comment trees |
| Indie Hackers | forum | 1 | search | site:indiehackers.com claude | active | 0 | W52: search found one undated post; page returned 403 |
| Product Hunt | forum | 1 | search | site:producthunt.com "claude code" OR "built with claude" | active | 0 | W52: search found no in-window first-hand pages |
| Medium | blog | 2 | search | site:medium.com claude (earned OR revenue OR "saved me" OR clients) | active | 0 | W52: search found no in-window first-hand pages |
| Dev.to | blog | 2 | rss | https://dev.to/feed/tag/claude | active | 24 | W52: dev.to API by 13 tags, 6,588 in-window posts; API returned 429 partway |
| LinkedIn | social | 2 | search | site:linkedin.com/posts claude (revenue OR clients OR "saved me") | active | 0 | W52: search found no in-window first-hand pages |

## Newsletters

Read the feed, keep items dated in the window. When a feed fails, search `site:<domain> claude` for the past two weeks and note the failure.

| source | type | tier | how_read | queries | status | last_yield | note |
|---|---|---|---|---|---|---|---|
| One Useful Thing | newsletter | 1 | rss | https://www.oneusefulthing.org/feed | active | 0 | W52: feed read; no in-window items |
| Every | newsletter | 1 | search | site:every.to claude | active | 0 | W52: search found no in-window first-hand pages |
| Latent Space | newsletter | 1 | rss | https://www.latent.space/feed | active | 0 | W52: feed read; news roundups, no first-hand items |
| Lenny's Newsletter | newsletter | 1 | rss | https://www.lennysnewsletter.com/feed | active | 0 | W52: feed read; no first-hand Claude items in window |
| Product Growth | newsletter | 1 | rss | https://news.aakashg.com/feed | active | 1 | W52: feed read directly |
| Product with Attitude | newsletter | 1 | rss | https://karozieminski.substack.com/feed | active | 0 | W52: feed read; no first-hand items |
| The AI Maker | newsletter | 1 | rss | https://aimaker.substack.com/feed | active | 2 | W52: feed read directly |
| The Pragmatic Engineer | newsletter | 1 | rss | https://newsletter.pragmaticengineer.com/feed | active | 0 | W52: feed read; no first-hand items |
| Simon Willison's weblog | blog | 1 | rss | https://simonwillison.net/atom/everything/ | active | 0 | W52: feed read; no first-hand Claude items |
| Ben's Bites | newsletter | 1 | rss | https://www.bensbites.com/feed | active | 0 | W52: feed read; no first-hand items |
| The Rundown AI | newsletter | 1 | search | site:therundown.ai claude | active | 0 | W52: not searched separately; related search rows found nothing in window |
| Superhuman AI | newsletter | 1 | search | site:superhuman.ai claude | active | 0 | W52: not searched separately; related search rows found nothing in window |
| The Neuron | newsletter | 1 | search | site:theneurondaily.com claude | active | 0 | W52: not searched separately; related search rows found nothing in window |
| Starter Story | newsletter | 1 | search | site:starterstory.com claude | active | 0 | W52: search found no in-window first-hand pages |
| Growth Unhinged | newsletter | 1 | search | site:growthunhinged.com claude | active | 0 | W52: not searched separately; related search rows found nothing in window |
| Justin Welsh | newsletter | 1 | search | site:justinwelsh.me claude | active | 0 | W52: not searched separately; related search rows found nothing in window |
| Behind the Craft | newsletter | 1 | rss | https://creatoreconomy.so/feed | active | 1 | W52: feed read directly (Duet episode paywalled after summary) |

## Anthropic first-party

| source | type | tier | how_read | queries | status | last_yield | note |
|---|---|---|---|---|---|---|---|
| Customer stories | anthropic | 1 | fetch | https://www.anthropic.com/customers | active | 0 | W52: /customers redirects to claude.com/customers; no dated user stories |
| News | anthropic | 1 | fetch | https://www.anthropic.com/news | active | 0 | W52: page read; model, policy and research news, no user reports |
| Economic Index | anthropic | 1 | fetch | https://www.anthropic.com/research | active | 0 | W52: research page read; studies, not user reports |
| Claude Code changelog | anthropic | 1 | fetch | https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md | active | 0 | W52: read 2.1.353 |

## Social and video, search only

| source | type | tier | how_read | queries | status | last_yield | note |
|---|---|---|---|---|---|---|---|
| X revenue threads | social | 2 | search | site:x.com "claude code" (MRR OR revenue OR "$" OR clients) | active | 0 | W52: not searched separately; one X thread cited via HN |
| X accounts | social | 2 | search | site:x.com (alexalbert__ OR bcherny OR levelsio OR marc_louvion OR gregisenberg OR swyx OR emollick OR danshipper OR simonw) claude | active | 0 | W52: not searched separately |
| YouTube | video | 2 | search | site:youtube.com "claude code" (business OR money OR "per month" OR clients) | active | 1 | W52: search found no in-window first-hand pages; one video cited via HN |
| YouTube channels | video | 2 | search | site:youtube.com claude (Greg Isenberg OR "Starter Story" OR "AI Jason" OR "Matt Wolfe" OR "Riley Brown" OR "Cole Medin" OR IndyDevDan OR "Nate Herk" OR "Craig Hewitt" OR "Matthew Berman") | active | 0 | W52: not searched separately |
| Podcasts | audio | 2 | search | ("How I AI" OR "Lenny's Podcast" OR "My First Million" OR "Latent Space" OR "AI & I" OR "Indie Hackers Podcast" OR "Startup Ideas Podcast") claude | active | 0 | W52: not searched separately |

## Demand side, monthly

| source | type | tier | how_read | queries | status | last_yield | note |
|---|---|---|---|---|---|---|---|
| Upwork | demand | 3 | search | site:upwork.com "claude" (job OR hiring) | active | 0 | what buyers pay for; W50: search returned job listings and undated pages only |
| Fiverr | demand | 3 | search | site:fiverr.com claude | active | 0 | W50: search returned gig listings only |
| Gumroad | demand | 3 | search | site:gumroad.com claude | active | 0 | prompt packs, templates; W50: search returned listings and undated pages only |
| Lemon Squeezy | demand | 3 | search | site:lemonsqueezy.com claude | active | 0 | W50: search returned third-party pages only |
| Acquire.com | demand | 3 | search | site:acquire.com claude OR "built with ai" | active | 0 | exits; W50: search returned no acquire.com listings tied to Claude |
| Google Trends | demand | 3 | fetch | https://trends.google.com/trends/explore?q=claude%20code | active | 0 | W50: skipped, prior runs returned HTTP 429 |

## Excluded platforms

Discord, Skool, Slack, and Facebook groups are not readable by the routine. TikTok has no readable transcripts. Content-farm domains that repackage the same claims are dropped when seen. Excluded domains: fbpe.org.
