<p align="center">
  <img src="assets/serayu-mind.png" alt="Serayu Mind - agent skills by Serayu Digital" width="100%">
</p>

# Serayu Mind

**Agent skills that score what they produce.**

Serayu Mind is a family of 20 open source skill packs by
[Serayu Digital](https://serayudigital.com/). Each pack covers one platform
or one business domain, and each one is built around the same idea: a draft
is not finished until it has been scored, its weakest part has been named,
and the one concrete fix for that part is on the table.

This repository is the catalog. Pick the pack for the platform or domain you
work in, install it, and start from its orchestrator skill.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/serayudigital)

---

## What every pack contains

The structure is shared, the content is not. Every pack is written for the
needs of its own platform or domain, so the specialists, workflows, examples,
scoring dimensions and tools differ from pack to pack.

- **24 skills** - 1 orchestrator that routes the work and runs a 7 stage QC
  pipeline, plus 23 specialists for that platform or domain.
- **Brand Memory** - 11 files in `shared/brand-memory/` that hold who you
  are, who you talk to, what you sell and what you may not claim. Every skill
  reads them, so no skill asks who you are talking to twice.
- **The Intelligence Layer** - scoring on 7 independent dimensions, each
  broken into weighted components you can edit, plus 5 specs that hold the
  reasoning behind recurring decisions.
- **9 local tools** - Python, standard library only, no network and no API
  key. They read the numbers and drafts you supply and give back a decision.
- **Tests** - every pack ships with its own test suite, standard library
  only.

Scoring is not optional in any pack. A score always names the weakest
component and a concrete fix for it, never just a total number.

---

## The catalog

### Social platforms

| Pack | Platform | What it is for | Install | Status |
| --- | --- | --- | --- | --- |
| [InstaMind](https://github.com/serayudigital/instamind) | Instagram | Reels, carousels, captions, Stories and profile work, scored before you post. | `/plugin marketplace add serayudigital/instamind`<br>`/plugin install instamind@serayu-mind` | Ready |
| [TubeMind](https://github.com/serayudigital/tubemind) | YouTube | Titles, thumbnails, scripts, Shorts and channel strategy built on your own analytics. | `/plugin marketplace add serayudigital/tubemind`<br>`/plugin install tubemind@serayu-mind` | Ready |
| [FaceMind](https://github.com/serayudigital/facemind) | Facebook | Page posts, Groups, Events, Shop and Stories, with community rules respected. | `/plugin marketplace add serayudigital/facemind`<br>`/plugin install facemind@serayu-mind` | Ready |
| [ThreadMind](https://github.com/serayudigital/threadmind) | Threads | Conversational posts, one topic tag, replies and quote posts as curation. | `/plugin marketplace add serayudigital/threadmind`<br>`/plugin install threadmind@serayu-mind` | Ready |
| [XMind](https://github.com/serayudigital/xmind) | X | Posts within the weighted character limit, threads, longform, Communities and Spaces. | `/plugin marketplace add serayudigital/xmind`<br>`/plugin install xmind@serayu-mind` | Ready |
| [LinkedMind](https://github.com/serayudigital/linkedmind) | LinkedIn | Posts that survive the see more cut, document carousels, profile and connection notes without a pitch. | `/plugin marketplace add serayudigital/linkedmind`<br>`/plugin install linkedmind@serayu-mind` | Ready |
| [TikMind](https://github.com/serayudigital/tikmind) | TikTok | Hooks in the first seconds, sound and trend judgement, LIVE shows, Shop and Spark Ads with a stop rule. | `/plugin marketplace add serayudigital/tikmind`<br>`/plugin install tikmind@serayu-mind` | Ready |
| [RedditMind](https://github.com/serayudigital/redditmind) | Reddit | Subreddit rules and culture first, titles as an anti-clickbait contract, disclosure beside every link. | `/plugin marketplace add serayudigital/redditmind`<br>`/plugin install redditmind@serayu-mind` | Ready |
| [PinMind](https://github.com/serayudigital/pinmind) | Pinterest | Pins as visual search, boards as searchable shelves, seasonal planning with lead time. | `/plugin marketplace add serayudigital/pinmind`<br>`/plugin install pinmind@serayu-mind` | Ready |
| [DiscordMind](https://github.com/serayudigital/discordmind) | Discord | Announcements, welcome flows, events, channel architecture, roles and humane moderation. | `/plugin marketplace add serayudigital/discordmind`<br>`/plugin install discordmind@serayu-mind` | Ready |
| [TelegramMind](https://github.com/serayudigital/telegrammind) | Telegram | Channel broadcasts, silent versus sound rhythm, pinned posts, groups, topics, bots and Mini Apps. | `/plugin marketplace add serayudigital/telegrammind`<br>`/plugin install telegrammind@serayu-mind` | Ready |
| [WhatsMind](https://github.com/serayudigital/whatsmind) | WhatsApp | Opt-in broadcast, Channels, Status, catalog, labels and consent discipline. | `/plugin marketplace add serayudigital/whatsmind`<br>`/plugin install whatsmind@serayu-mind` | Ready |
| [SnapMind](https://github.com/serayudigital/snapmind) | Snapchat | Ephemeral Stories, Spotlight for strangers, lenses, streaks as a habit, safety on Snap Map. | `/plugin marketplace add serayudigital/snapmind`<br>`/plugin install snapmind@serayu-mind` | Ready |
| [BluesMind](https://github.com/serayudigital/bluesmind) | Bluesky | Posts and threads that survive being quoted alone, custom feeds, starter packs, lists and labelers. | `/plugin marketplace add serayudigital/bluesmind`<br>`/plugin install bluesmind@serayu-mind` | Ready |
| [MastMind](https://github.com/serayudigital/mastmind) | Mastodon | Choosing an instance, the fediverse, content warnings as courtesy, CamelCase hashtags for discovery. | `/plugin marketplace add serayudigital/mastmind`<br>`/plugin install mastmind@serayu-mind` | Ready |

### Business domains

| Pack | Domain | What it is for | Install | Status |
| --- | --- | --- | --- | --- |
| [SEOMind](https://github.com/serayudigital/seomind) | SEO | Search intent read from the results page, topical clusters, technical audits, honest schema, ethical link earning. | `/plugin marketplace add serayudigital/seomind`<br>`/plugin install seomind@serayu-mind` | Ready |
| [SalesMind](https://github.com/serayudigital/salesmind) | Sales | Qualification, discovery, polite outreach without spam, honest objection handling, pipeline from your own data. | `/plugin marketplace add serayudigital/salesmind`<br>`/plugin install salesmind@serayu-mind` | Ready |
| [MarketMind](https://github.com/serayudigital/marketmind) | Marketing | Positioning, campaigns, funnels, content and growth experiments judged on your own numbers. | `/plugin marketplace add serayudigital/marketmind`<br>`/plugin install marketmind@serayu-mind` | Ready |
| [BrandMind](https://github.com/serayudigital/brandmind) | Branding | Brand strategy, identity, voice, naming and consistency checks across touchpoints. | `/plugin marketplace add serayudigital/brandmind`<br>`/plugin install brandmind@serayu-mind` | Ready |
| [AdsMind](https://github.com/serayudigital/adsmind) | Advertising | Ad strategy, creative, copy and budget discipline across Meta, Google and TikTok, with a loss budget and a stop rule. | `/plugin marketplace add serayudigital/adsmind`<br>`/plugin install adsmind@serayu-mind` | Ready |

---

## How to choose

- **Start from where the work happens.** If the output is a post, a video or
  a message on one platform, use that platform pack. Its specialists know
  that platform's formats, limits and community norms.
- **Use a domain pack for the work behind the post.** SEO, sales, marketing,
  branding and advertising packs cover the decisions that sit underneath any
  single platform.
- **Install one pack first.** Fill in its Brand Memory, run its orchestrator
  on a real draft, and read the score. Add a second pack when a second
  platform or domain becomes real work, not before.
- **Packs combine, they do not merge.** A TikTok video that sells through
  WhatsApp can use TikMind for the video and WhatsMind for the chat that
  follows. Each pack keeps its own Brand Memory, so keep the facts in them
  consistent.

---

## Shared principles

Every pack in this catalog follows the same rules, and the rules are part of
the product:

- **No performance predictions.** A score describes the draft against stated
  criteria. It does not promise reach, ranking, sales or growth.
- **No invented numbers.** Volumes, metrics and algorithm rules are never
  made up. Where a number matters, the pack asks for your own data.
- **No scraping.** Research starts from what you can see and supply yourself.
- **No automatic posting.** The packs prepare and score work. Publishing
  stays a human decision.
- **No promised results.** Every score names its weakest component and a
  concrete fix, so the next step is always yours to judge.

---

## What this will not do

- It will not post, upload, message or spend money on your behalf.
- It will not scrape platforms or buy data about other people.
- It will not guarantee that any post, page, campaign or pitch performs.
- It will not replace knowing your audience. It makes that knowledge
  explicit, scored and reusable.

---

## License

MIT. See [LICENSE](LICENSE). Each pack in the catalog is MIT licensed too.

---

Developed by Serayu Digital

Smarter Agents. Better Work.
