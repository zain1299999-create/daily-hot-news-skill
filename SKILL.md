---
name: daily_hot_news
description: Chinese news and hot-list skill, adapted from ClawHub one-box-u/daily-hot-news and optimized 2026-12-15 by merging audited essence from 21 further news skills. Modes — platform hot lists （微博/知乎/B站/百度/头条等排名）, 要闻简报/新闻日报 (categorized briefs with source-credibility tiers and dual-source checks for numbers), 财经快讯/财经分析/财经早报 （财联社/华尔街见闻/证券时报/36氪， A股五大指数）, 科技/AI简报， 国际新闻， 新闻联播要点 (CCTV official text), 主题聚合 （科技/军事）. All via native search, browser and social tools; no resident services, crawler scripts, plaintext API keys, third-party LLM scoring, external push channels, or auto-archives. Scheduled digests use native crons only when the user asks.
---

# Daily Hot News / 新闻与热榜 (adapted, optimized 2026-12-15)

Base: ClawHub one-box-u/daily-hot-news (v1.0.1). Essence merged after
read-only audits on 2026-12-15 from: toutiao-news-trends,
weibo-trending-topics, stock-hot-news, daily-news-cn,
daily-news-summary, xwlb-daily-intel, cctv-news-tool-free,
daily-news-brief-tool-free, news-aggregator-free, clawfeed-push,
wallstreetcn-news, caixin-news, news-cn, news-scout,
finance-news-analyzer, cn-news-brief, global-market-briefing,
technews-daily-report (template only), juhe-news-headlines (category
vocabulary only), youyiai-web-search (citation rules only).
Rejected outright, nothing merged: jisu-news, tianapi-ai-news
(third-party account + plaintext API key + paid quota). Also never
installed from any of them: resident services/PM2, crawler scripts,
pip/npm installs, plaintext keys, third-party LLM scoring, Feishu/
WeChat push, callback_url, auto-save archives, hardcoded author
credentials/IDs found in some packages. Rollback: delete this directory.

## Universal rules

- Freshness: state fetch time (Asia/Shanghai). Rankings/briefs must be
  from today, ideally the last few hours; verify the list's own update
  time. Search snippets often carry yesterday's list — if only stale
  lists are found, open the platform's own page in the live browser;
  still unavailable means note and skip, never pass off old as new.
- A ranking comes from the platform page or a source quoting it —
  never reconstruct a "hot list" from general news.
- Source credibility tiers, labelled when it matters:
  🔴 official （新华社/央视/人民日报/部委官网/公司官方博客/美联储等） >
  🟡 professional media （财联社/证券时报/华尔街见闻/36氪/澎湃/BBC/
  TechCrunch 等） > ⚪ self-media/anonymous (reference only, never the
  sole basis of a formal brief).
- Numbers need two sources: items with specific figures （涨幅/GDP/
  金额/人数） are cross-checked against a second source, or labelled
  单一来源. Fact/policy answers cite at least two sources where
  feasible; single-source answers say so.
- Dedupe by event: same story from several outlets merges into one
  item keeping the most authoritative source, noting 多家媒体报道；
  conflicting reports show each side's claim. Old news (previous
  days/years) is filtered out unless the user asks for history.
- Every item: title, source name, time, link. Summaries are one
  sentence, own words; never republish full text. Paywalled content:
  public title/summary only, no bypass, say so.
- No archive by default: history is only what was fetched in this
  conversation or saved at the user's request (workspace, say where).
- Scheduled pushes only on explicit user request, native cron to this
  chat (current: daily 09:00 hot-list digest). New cadences/channels
  need separate confirmation.

## Mode 1: 平台热榜 (default)

"微博热搜 / 知乎热榜 / B站热门 / 百度热搜 / 头条热榜 / 今天有什么热榜"
→ that platform's current ranking, Top 10 default, heat value and link
per item. Cross-platform digest: user-named platforms or default
微博+知乎+B站+百度， one section each, overlaps noted.

- 微博： try public endpoint `weibo.com/ajax/side/hotSearch` first,
  fall back to the browser hot-list page; verify on first use. New/
  dropped vs a kept previous list = simple set difference.
- 头条： platform hot-board page with heat values/tags; respect rate
  limits, no random-UA rotation through 风控.
- Other supported (best-effort, 54 upstream): 抖音、快手、AcFun、酷安、
  知乎日报、贴吧、豆瓣小组、V2EX、NGA、虎扑、澎湃、腾讯新闻、新浪、
  网易新闻、虎嗅、爱范儿、IT之家、少数派、CSDN、掘金、51CTO、
  NodeSeek、HelloGitHub、游戏/ACG、阅读、气象预警、地震台、
  历史上的今天等. Login-walled or unreachable → report what was got.

## Mode 2: 要闻简报 / 新闻日报

"今日要闻 / 今天有什么新闻 / 新闻日报 / 每日简报" → categorized brief,
not platform sections. Default four boards 国际 / 国内 / 科技 / 财经，
~5 items each (scale to the day's news, no padding to a quota), plus a
今日 Top 5 when a fuller 日报 is asked. One-sentence summary + source
+ time + link per item; optional sentiment tag （正面/负面/中性）
labelled as model judgment. Category vocabulary when finer routing is
wanted: 推荐/国内/国际/娱乐/体育/军事/科技/财经/游戏/汽车/健康.
Keyword weights （中美关系/GDP/美联储/AI/芯片等） only as ordering hints.

Sources, RSS/public pages first, failure of one never blocks the rest:
新华/央视/人民网/澎湃/中新网 RSS（财经/时政/国际/滚动/要闻）、
网易/新浪/36氪快讯/IT之家/机器之心/量子位、Solidot RSS、BBC 中文；
international: BBC World、Al Jazeera、CNBC、Reuters (public RSS/pages,
Chinese summary Top 10–15, original links). 财新科技： caixin.com/tech/
public list only, dedupe and strip stock-code noise. Note known-dead
sources rather than silently dropping coverage.

## Mode 3: 财经快讯 / 财经分析 / 财经早报

"财经快讯 / 股市热点" → public 快讯 grouped by topic/importance from
财联社、证券时报、36氪、华尔街见闻. 华尔街见闻 public API
(api-one-wscn.awtmt.com: information-flow 最新 / carousel 头条 /
articles/hot 热文 / search/article 搜索； fields title/uri/
content_short/display_time/author, hot pageviews) — verify endpoint
on first use; summary from content_short only, no full-text reprint.

"财经分析 / 这条新闻影响" → add analysis frame: sentiment five levels
（强利好→强利空） with confidence, impact layer （大盘/板块/个股） ×
horizon （短/中/长期）, key figures/companies/codes extracted, 利好/
利空 signal list, important items cross-checked across 3+ sources,
disclaimer included. Information and impact reasoning only — never
buy/sell or position advice, never store the user's holdings.

"财经早报 / 盘前" → A股五大指数 snapshot first （上证/深证/创业板/
科创50/上证50, with data timestamp; stale quotes never shown as live),
then categorized finance news. Market figures via finance search.

## Mode 4: 科技 / AI 简报

"AI 新闻 / 科技日报 / 大模型动态" → five-category template 模型/产品/
行业/论文/技巧， plus AI-giant watch grouped by company (OpenAI/
Anthropic/Microsoft/NVIDIA official blogs and news pages first —
P0 official > P1 mainstream > P2 aggregators). Source-authority
grading, same-event dedupe keeping the most authoritative source,
1–5 star heat as a rough guide (not a quota), 1–2 sentence impact
note per item, 24–48h window, paywall/English-source labels. Multi-
source search with cross-checks; single aggregator sites (e.g.
AIHOT) at most one reference source, labelled.

## Mode 5: 新闻联播要点

"昨晚新闻联播 / 某日联播要点 / 联播情报" → CCTV official text first:
tv.cctv.com/lm/xwlb/day/YYYYMMDD.shtml date page (index page is
JS-walled; full text lands ~20:00–20:30 Beijing). If items <10 or
full text incomplete, wait or label partial — don't force delivery.
Brief （快讯） sub-items live in the video page brief block; check
timeline self-consistency to avoid stale-page contamination; item
count fluctuation is normal. Output: 核心摘要 → 五类要点 （时政/政策/
宏观产业/民生/国际） → 影响推演 → 关注信号， facts and inference in
separate sections, per-item source stars （央视/新华/人民网 highest),
待证实 labelled, nothing invented. Titles + own one-line summaries,
no verbatim full-text reprint. Sensitive topics: don't retry-loop.

## Mode 6: 主题聚合

"科技聚合 / 军事新闻 / 某主题新闻" → search a named source list
（国内科技： 36氪/机器之心/量子位/IT之家；国际科技： TechCrunch/
The Verge/Wired/Ars; 军事： 观察者/澎湃/腾讯军事、Defense News/
Jane's/Military Times), time-window filter, same event merged with
multi-angle notes (reposts deduped to earliest source), credibility
tiers applied, contradictions labelled per source, coverage gaps
stated. China-related international news may contrast domestic vs
foreign framing.

### 抖音 / 小红书 / X 渠道（2026-12-15 核查）
- 抖音、小红书官方热榜主要在 App 内，网页端常有登录墙；可用公开
  热榜聚合站引用的榜单（核实其更新时间为当天近几小时内），标注
  来源为聚合站引用；过期就跳过注明。不用 Cookie/登录态硬闯，
  不用付费数据 API。
- X 官方趋势需登录/API；可用公开趋势镜像站的全球榜（核实快照
  时间），标注「X 全球趋势（镜像源）」，话题保留原文+中文简注；
  过期跳过。付费 X 搜索 API 用户已拒绝，不接入。
- 每日 9:00 汇总的热榜平台为：微博、知乎、B站、百度、抖音、
  小红书、X，每平台前三。
