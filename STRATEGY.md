# X Strategy Playbook

Derived from algorithm source code analysis. No speculation — every recommendation traces to code.

## Account Setup

### Profile Configuration

- **Account type:** Creator (algorithm optimizes creator accounts for `P(follow_author)` signal, more lenient author diversity decay, different `product_surface` embedding distribution paths)
- **Category:** Science & Technology (OS-1 is an AI platform — signals credibility to target audience)
- **Plan:** Premium, Annual billing ($4/month with 50% discount). Premium+ not worth 5x cost at this stage.

### Premium Features That Map to Algorithm Signals

- **Boosted replies** → direct lift on `P(reply)` in other accounts' threads
- **Verified checkmark** → improves `P(follow_author)` and `P(profile_click)` trust signals
- **Get paid to post** → revenue share unlocked

## Profile Category Selection

**Category has zero algorithmic effect.** No category multipliers exist in the ranking code. Choose based on Community Notes risk and audience trust:

| Goal | Best Category | Rationale |
|------|--------------|-----------|
| Maximum viral reach | Entertainment & Recreation | Lowest CN targeting, highest share propensity |
| Business/thought leadership | Entrepreneur | Strong DM-share + follow-conversion, moderate CN risk |
| Creator growth | Social Media Influencer | Optimizes for `P(follow_author)` signal |
| News/commentary | Media Personality | Less CN targeting than "Journalist" or "Media & News" |
| AI/tech product | Science & Technology | Credibility with target audience, moderate CN risk |

### Community Notes Risk by Category

**High risk** (frequent noting, misinformation claims):
- Media & News Company
- Journalist
- Science & Technology

**Low risk** (rarely noted):
- Entertainment & Recreation
- Musician
- Fashion Company

## Content Format Optimization

### Video is the only format with an explicit algorithmic boost

The `VQV_WEIGHT` (Video Quality View) signal only activates when `video_duration_ms > MIN_VIDEO_DURATION_MS`. No equivalent boost exists for text or images.

**Format ranking:** Video > Text > Images (from algorithm code)

### What "engagement" actually means to the algorithm

The model tracks 19 separate signals. Not all engagement is equal:

**Highest-impact actions** (likely highest weights based on code structure):
1. Retweet / Quote — direct amplification
2. Reply — conversation depth
3. DM share / Copy link — private sharing tracked separately, valued highly
4. Follow after viewing — converts viewers to followers
5. Dwell time — attention without action still counts

**Actions that destroy reach** (negative weights):
1. Block — heavy penalty
2. Mute — heavy penalty
3. Report — heavy penalty
4. Not Interested — active suppression

## Posting Tactics

### 1. Space posts out (Author Diversity Decay)

```
multiplier = (1 - floor) * decay_factor^position + floor
```

Each subsequent post from the same author in a feed gets exponentially penalized. Your 1st post gets full score; your 3rd or 4th gets fraction of that. **Don't rapid-fire posts.**

### 2. Grow followers, not impressions (OON Weight Factor)

Out-of-network posts are multiplied by `OON_WEIGHT_FACTOR` (likely < 1.0). Posts shown to followers get structural advantage over discovered content. **Follower count directly increases your reach ceiling.**

### 3. Optimize for shares, not likes

DM shares (`P(share_via_dm)`) and copy-link shares (`P(share_via_copy_link)`) are separate high-weight signals from generic likes. Content that people forward privately is scored higher than content they merely like.

### 4. Avoid triggering negative signals

One block or mute carries negative weight that may outweigh many likes. Content that polarizes — even if it gets high engagement — can net-negative if it triggers blocks/mutes from a portion of viewers.

### 5. Dwell time matters independently

Both binary dwell (stopped scrolling) and continuous dwell time (how long) are separate signals. Long-form content that holds attention is rewarded even without explicit engagement. Threads and detailed posts benefit from this.

### 6. Follow-conversion content gets boosted

`P(follow_author)` is a scored signal. Posts that make new people follow you get algorithmic reward. Introductory content, "who I am" threads, and expertise demonstrations benefit here.

### 7. Don't put links in primary tweets

External links get deprioritized — lower `P(click)` prediction because algorithm assumes people will leave the platform. Put links in a reply instead. Premium boosted replies ensures the link reply surfaces.

## Posting Timing

### Algorithm is time-agnostic

No day/time weight in scoring formula. But timing matters indirectly through engagement velocity in the critical first minutes (seeds Phoenix out-of-network distribution).

### Best Windows (US tech/AI audience)

| Day | Time (ET) | Why |
|-----|-----------|-----|
| **Tue–Thu** | **8-10 AM** | Morning scroll. Highest `P(dwell)` — reading, not skimming |
| **Tue–Thu** | **12-1 PM** | Lunch break. High `P(reply)` — people have time to engage |
| **Sunday** | **7-9 PM** | Week-planning mode. High `P(share_via_dm)` — forwarding to colleagues |

### Worst Windows
- Friday afternoon / Saturday — lowest engagement density
- Late night — engagement trickles too slowly to seed out-of-network

### By Content Type

| Content | Best Time | Reason |
|---------|-----------|--------|
| Video | Lunch (12-1 PM) or evening (7-9 PM) | People won't watch during morning rush |
| Threads/long-form | Morning (8-10 AM) | High `P(dwell_time)` — morning readers invest attention |
| Hot takes/opinions | Morning (8-10 AM) | Seeds `P(reply)` + `P(quote)` chains through the day |
| Product demos | Tue-Wed morning | Decision-makers planning their week |

## Video Post Strategy (First Post Template)

### Structure (optimized for algorithm signals)

```
Hook (0-3s):    Pain point question — stops the scroll → P(dwell)
Pain (3-15s):   Show the problem — relatability → minimizes P(not_interested)
Solution (15-30s): Demo the fix — shareability → P(share_via_dm) + P(share_via_copy_link)
Proof (30-45s): Before/after metrics — credibility → P(follow_author)
CTA (45-50s):   "Link in comments" — drives P(reply) on your thread
```

### Thread Structure

```
Tweet 1: Video (hook + demo) — NO links
Tweet 2: Problem breakdown (condensed text)
Tweet 3: Link to repo — "it's open source"
```

Link in Tweet 3, not Tweet 1. External links depress reach. Premium boosted replies ensures Tweet 3 surfaces.

## Reply Strategy (Engaging Big Accounts)

### Why reply to big accounts

- Their followers are your target market (in-network audience exposure)
- Premium boosted replies surface your reply higher in threads
- `P(follow_author)` — sharp replies convert thread readers to your followers
- `P(profile_click)` — profile clicks from their audience train algorithm to show you to similar users

### Reply principles

1. **Add value, don't just agree** — "Great update!" triggers `P(not_interested)`. Insight gets `P(favorite)` + `P(reply)` chains
2. **Be first or be best** — early replies get more dwell time from thread readers
3. **Don't link in replies** — links suppress reply reach. Build curiosity → profile click → pinned post
4. **Trigger quote-posts** — write something someone else would quote with their own take

## Follow Strategy (Embedding Positioning)

The Phoenix two-tower model encodes user-post embeddings. Following + engaging positions your account in the AI/dev/startup embedding cluster. People who follow the same accounts get shown your content as out-of-network candidates.

### Tier 1 — Reply to daily (highest ROI)

| Account | Why |
|---------|-----|
| @claudeai | Your infra provider. Their audience = your users |
| @AnthropicAI | Same audience, broader reach |
| @OpenAI | Largest AI audience. Credit pain point resonates |
| @cursor_ai | Coding agent users = exact pain point audience |
| @windsurf_ai | Same market |
| @alexalbert__ | Claude relations lead, high engagement threads |
| @daborton | Anthropic CEO, massive reach |

### Tier 2 — Engage regularly (audience overlap)

| Account | Why |
|---------|-----|
| @cognition_labs (Devin) | AI coding agent, adjacent space |
| @OpenCodeAI | Open source coding agents |
| @GitHub | Copilot audience, git coordination resonates |
| @awscloud | Your infra (EKS), enterprise dev audience |
| @railway | Your hosting, dev audience |

### Tier 3 — Follow for embedding positioning

| Account | Why |
|---------|-----|
| @swyx | AI engineering thought leader |
| @karpathy | Massive AI/dev crossover audience |
| @levelsio | Indie hacker/builder, high virality |
| @naval | Startup/tech philosophy |
| @paulg | Startup audience |

### Follow Rules

- **Follow all tiers now** — positions embedding immediately
- **Don't just follow — engage** — silent following does almost nothing for embedding
- **Keep under ~200 focused follows** — too many dilutes in-network signal
- **Don't follow meme/viral accounts** — pollutes embedding away from tech/AI

## Community Notes Defense

### How notes reduce your reach
- CRH (Currently Rated Helpful) notes display publicly on your tweet
- X reduces algorithmic amplification of noted tweets
- CRNH notes penalize the note author 5x (not you)

### What triggers a note becoming CRH
- Cross-partisan agreement (people from different viewpoints agree it's helpful)
- Must have ≥ 4 net helpful ratings from the "minority" viewpoint
- Must pass anti-manipulation filters (no coordinated rating, no high-volume rater dependence)

### How to minimize CN risk
1. **Avoid factual claims you can't source** — `helpfulGoodSources` and `helpfulAddressesClaim` are top helpful tags
2. **Avoid content that reads as misleading** — many CRH rules only apply to notes claiming tweet is "MISINFORMED_OR_POTENTIALLY_MISLEADING"
3. **Entertainment/opinion content is rarely noted** — CN system is designed for factual accuracy, not taste
4. **If noted, don't coordinate counter-ratings** — NPMI, MinSim, and quasi-clique detection will catch coordinated behavior and filter those ratings
5. **Get numbers right** — if you claim "cuts tokens by 50%", verify it. One inaccurate metric = CN target.

## Anti-Gaming Awareness

The algorithm has protections against manipulation:

- **Candidate isolation**: Posts can't influence each other's scores in the same ranking batch
- **Author diversity**: Can't dominate feeds by posting volume
- **Community Notes anti-manipulation**: Coordinated rating detection (NPMI ≥ 0.55, MinSim ≥ 0.4), rater-writer affinity detection, population-sampled intercept comparison
- **Earn-in**: New CN contributors need 5 successful ratings before their ratings count

**Bottom line:** Organic engagement from diverse audiences is the only sustainable strategy. The algorithm is specifically designed to resist gaming.
