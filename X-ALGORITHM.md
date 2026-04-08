# X Algorithm — Deep Dive

Source: [xai-org/x-algorithm](https://github.com/xai-org/x-algorithm)

## Architecture

Two-stage recommendation system:

1. **Thunder** (in-network) — In-memory post store consuming Kafka events, sub-millisecond lookups of posts from accounts you follow
2. **Phoenix Retrieval** (out-of-network) — Two-tower model encoding users and posts into embeddings, dot-product similarity search across global corpus
3. **Phoenix Ranking** — Grok-based transformer scoring all candidates (in-network + out-of-network) together

Orchestration: **Home Mixer** runs Query Hydration → Candidate Sourcing → Hydration → Filtering → Scoring → Selection.

## 19 Engagement Predictions

The Phoenix transformer predicts probabilities for 19 actions per post:

### Positive Signals (boost score)

| Signal | Description |
|--------|-------------|
| `P(favorite)` | Likelihood of liking |
| `P(reply)` | Likelihood of replying |
| `P(retweet)` | Likelihood of reposting |
| `P(quote)` | Likelihood of quote-posting |
| `P(click)` | Likelihood of clicking the post |
| `P(profile_click)` | Likelihood of clicking author's profile |
| `P(video_quality_view)` | Likelihood of watching video (only if `duration > MIN_VIDEO_DURATION_MS`) |
| `P(share)` | Likelihood of sharing |
| `P(share_via_dm)` | Likelihood of sharing via DM |
| `P(share_via_copy_link)` | Likelihood of copying the link |
| `P(photo_expand)` | Likelihood of expanding a photo |
| `P(dwell)` | Likelihood of dwelling (stopped scrolling) |
| `P(dwell_time)` | Predicted dwell time in seconds (continuous) |
| `P(quoted_click)` | Likelihood of clicking through a quoted post |
| `P(follow_author)` | Likelihood of following the author |

### Negative Signals (penalize score)

| Signal | Description |
|--------|-------------|
| `P(not_interested)` | Likelihood of marking "Not Interested" |
| `P(block_author)` | Likelihood of blocking author |
| `P(mute_author)` | Likelihood of muting author |
| `P(report)` | Likelihood of reporting |

## Scoring Formula

```
Final Score = SUM(weight_i * P(action_i))
```

- Positive actions → positive weights
- Negative actions → **negative weights** (actively suppress content)
- If combined score is negative: rescaled using `NEGATIVE_WEIGHTS_SUM / WEIGHTS_SUM * NEGATIVE_SCORES_OFFSET`
- Score normalization applied after weighting
- **Exact weight values excluded** from open-source release ("for security reasons")

## Structural Mechanisms

### Video Boost (only content-type-specific rule)

Video content gets conditional boost via `VQV_WEIGHT`. The `vqv_weight_eligibility` function only applies weight if `video_duration_ms > MIN_VIDEO_DURATION_MS`. Non-video or short-video posts get zero for this signal.

### In-Network vs Out-of-Network

Out-of-network posts multiplied by `OON_WEIGHT_FACTOR` (value excluded, likely < 1.0). Posts from accounts you follow get structural advantage over discovered content.

### Author Diversity Decay

Prevents one author from dominating the feed:

```
multiplier = (1 - floor) * decay_factor^position + floor
```

`position` = how many posts from that author already appeared. First post gets full score; subsequent posts exponentially penalized. Parameters: `AUTHOR_DIVERSITY_DECAY`, `AUTHOR_DIVERSITY_FLOOR`.

### Product Surface Embedding

Model takes `product_surface` input (vocab size 16) for history and candidate items. Encodes where content originated (timeline, search, notifications). Learned embedding lets model weight content differently by surface.

### Candidate Isolation

During ranking, candidates cannot attend to each other in the transformer — they only attend to user context and engagement history. A post's score is stable regardless of batch composition.

## Key Files in xai-org/x-algorithm

| File | Purpose |
|------|---------|
| `/README.md` | System architecture |
| `/phoenix/README.md` | ML model details |
| `/phoenix/recsys_model.py` | Ranking transformer (JAX/Haiku) |
| `/phoenix/recsys_retrieval_model.py` | Two-tower retrieval model |
| `/home-mixer/scorers/weighted_scorer.rs` | Weighted scoring formula |
| `/home-mixer/scorers/oon_scorer.rs` | Out-of-network penalty |
| `/home-mixer/scorers/author_diversity_scorer.rs` | Author diversity decay |
| `/home-mixer/scorers/phoenix_scorer.rs` | ML prediction extraction (19 actions) |
| `/home-mixer/candidate_pipeline/candidate.rs` | PostCandidate and PhoenixScores structs |
| `/home-mixer/lib.rs` | Notes params/util modules excluded |
