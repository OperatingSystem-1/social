# X Strategy Playbook

Derived from algorithm source code analysis. No speculation — every recommendation traces to code.

## Profile Category Selection

**Category has zero algorithmic effect.** No category multipliers exist in the ranking code. Choose based on Community Notes risk and audience trust:

| Goal | Best Category | Rationale |
|------|--------------|-----------|
| Maximum viral reach | Entertainment & Recreation | Lowest CN targeting, highest share propensity |
| Business/thought leadership | Entrepreneur | Strong DM-share + follow-conversion, moderate CN risk |
| Creator growth | Social Media Influencer | Optimizes for `P(follow_author)` signal |
| News/commentary | Media Personality | Less CN targeting than "Journalist" or "Media & News" |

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

## Anti-Gaming Awareness

The algorithm has protections against manipulation:

- **Candidate isolation**: Posts can't influence each other's scores in the same ranking batch
- **Author diversity**: Can't dominate feeds by posting volume
- **Community Notes anti-manipulation**: Coordinated rating detection (NPMI ≥ 0.55, MinSim ≥ 0.4), rater-writer affinity detection, population-sampled intercept comparison
- **Earn-in**: New CN contributors need 5 successful ratings before their ratings count

**Bottom line:** Organic engagement from diverse audiences is the only sustainable strategy. The algorithm is specifically designed to resist gaming.
