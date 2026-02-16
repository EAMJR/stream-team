# Stream Team

> **The growth engine that turns streams into audiences — automatically**

## One-Sentence Pitch

We run the backend so streamers can focus on streaming. Every stream becomes 3-5 viral Shorts posted automatically while they sleep.

## What We Replace

| Big Streamer Team | Cost | What Stream Team Does |
|-------------------|------|------------------------|
| Video editor | $4k/mo | AI detects moments, auto-captions, formats |
| Social media manager | $3k/mo | Auto-posts to YouTube/TikTok |
| Analytics person | $2k/mo | Weekly report: "Post more Rust, +47% engagement" |
| Community manager | $2k/mo | Auto-Discord updates when stream starts |
| **Total** | **$16k/mo** | **We charge $199-299/mo** |

## The Problem

**Average Streamer:**
- Streams 4 hours
- Content dies (VOD buried)
- Spends 5 hours/week editing/posting
- Posts inconsistently
- Flies blind on what works

**Big Streamer:**
- Streams 4 hours
- Team clips 10 moments
- Posts 15x/week across platforms
- Tracks metrics, pivots content
- **Grows 3x faster**

## The Solution

**Tier 1: Clip Engine ($49/mo)**
- ☐ Auto-detect stream end
- ☐ AI analyzes chat, finds 3-5 peak moments
- ☐ Auto-captions with Whisper
- ☐ Posts to YouTube Shorts automatically
- ☐ TikTok: Uploads as draft (user taps post)

**Tier 2: Growth Engine ($149/mo)**
- ☐ Everything in Tier 1
- ☐ Weekly analytics: "Your Rust streams +47%, post more Rust"
- ☐ Best time to stream recommendations
- ☐ Collab matching with similar streamers
- ☐ Discord auto-updates

**Tier 3: Professional ($299/mo)**
- ☐ Everything + Priority support
- ☐ Custom caption templates
- ☐ Brand overlay customization
- ☐ Sponsor deck creation
- ☐ Direct TikTok posting (when approved)

## Technical Reality

**What Works:**
- ✅ Twitch EventSub (webhooks) — official, reliable
- ✅ YouTube Data API — quota increase routine
- ✅ Whisper API ($0.006/min) — captions
- ✅ Chat spike detection (algorithm, not AI guess)

**What's Hard:**
- ⚠️ TikTok — requires approval, 24h token refresh
- ⚠️ Token management at scale — needs job queue
- ⚠️ Clip API (beta) — occasional failures, need retry

**Architecture:**
```
Twitch EventSub → Webhook handler
                    ↓
              Chat log analysis
              (spike detection alg)
                    ↓
              Clip API → Download
                    ↓
              Whisper captions
                    ↓
              FFmpeg format
                    ↓
              YouTube/TikTok
```

## Why $199 vs $15 Competitors

**$15 Tools (Eklipse, etc.):**
- Give you raw clips
- You review which to use (1 hour)
- You write captions (30 min)
- You post manually (1.5 hrs)
- You analyze what worked (30 min)
- **Total: 5 hrs/week of YOUR time**

**Stream Team ($199):**
- Everything automated
- You do: **Nothing**
- Weekly email tells you what works
- **Time saved: 5 hrs/week = $400/mo value**

**ROI:**
- Cost: $199
- Time saved value: $400
- Growth acceleration: $500-1000
- **4-8x return**

## Target Customer

**Indie streamers who:**
- Stream 3+ times/week
- Want to grow but have no time
- Understand content repurposing
- Currently doing 0 clips/week or inconsistently
- Willing to pay for results, not tools

**Sweet spot:** 1k-50k followers, grinding for partner/affiliate

## Validation Strategy

**Phase 1: Pre-sell (Week 1-2)**
- Cold DM 20 streamers on Twitter
- Show mock dashboard
- Goal: 5 commitments at $49/mo beta

**Phase 2: Beta (Month 1)**
- 5 customers at $49/mo
- Weekly check-ins
- Measure: clips posted, time saved, follower growth

**Phase 3: Scale (Month 2+)**
- Raise to $149-199
- Build waitlist
- Target: 10 paying → validate

## Status

- Phase: Documentation complete
- Next: MVP build (Month 1)
- Blockers: None technical

## Links

- Project: `/projects/stream-team/`
- Execution Plan: `EXECUTION-PLAN.md`
- Architecture: `docs/architecture.md`
- Pricing: `docs/pricing.md`

---

**Built with:** Twitch API, YouTube API, Whisper, FFmpeg, Next.js, Temporal.io

**Differentiator:** Zero friction execution, not just automation