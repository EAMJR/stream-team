# EXECUTION-PLAN.md — Stream Team

## Project Overview
**Goal:** Build automated content repurposing service for Twitch streamers
**Timeline:** 90 days to first paying customers
**Target:** 10 paying customers by Month 3

---

## Phase 0: Foundation (Week 1-2)
**Goal:** Validate demand before building

### Week 1: Pre-sell
- [ ] Create landing page (simple, Next.js, Vercel)
- [ ] Mock dashboard screenshots
- [ ] Cold DM 20 streamers on Twitter/X
- [ ] Ask: "Would you pay $49 for auto-clips?"
- [ ] Goal: 3-5 pre-commitments

### Week 2: Validation
- [ ] Analyze feedback
- [ ] Adjust pricing/tiers if needed
- [ ] Create GitHub repo
- [ ] Set up project structure
- [ ] **Decision Gate:** Proceed if 3+ commitments

### Deliverables
- [ ] Landing page live
- [ ] 5+ streamer conversations
- [ ] 3+ pre-commitments
- [ ] GitHub repo initialized

---

## Phase 1: MVP Core (Week 3-6)
**Goal:** Working product for 5 beta customers

### Week 3: Twitch Integration
- [ ] Set up Twitch Developer app
- [ ] Implement OAuth flow
- [ ] EventSub webhook handler
- [ ] Test stream.offline event
- [ ] Database schema (PostgreSQL)

### Week 4: Clip Detection
- [ ] Chat log analysis algorithm
- [ ] Spike detection (messages/min)
- [ ] Timestamp extraction
- [ ] Clip API integration
- [ ] Download clips

### Week 5: YouTube Shorts
- [ ] YouTube Data API setup
- [ ] OAuth flow
- [ ] Video upload endpoint
- [ ] FFmpeg formatting (9:16)
- [ ] Basic caption burning

### Week 6: Dashboard & Onboarding
- [ ] Customer dashboard (Next.js)
- [ ] Connect accounts UI
- [ ] View clips UI
- [ ] Basic analytics (views, engagement)
- [ ] Onboard 5 beta customers

### Deliverables
- [ ] 5 beta customers onboarded
- [ ] Auto-clips posting to YouTube
- [ ] Dashboard functional
- [ ] Basic analytics working

---

## Phase 2: Automation & Scale (Week 7-10)
**Goal:** Handle 20 customers, reduce manual work

### Week 7: Job Queue
- [ ] Set up Temporal.io or BullMQ
- [ ] Token refresh automation
- [ ] Retry logic for failed clips
- [ ] Webhook fallbacks (if Twitch misses)

### Week 8: TikTok Integration
- [ ] TikTok Developer app
- [ ] OAuth flow
- [ ] Upload as draft (user taps post)
- [ ] Apply for direct post approval

### Week 9: Whisper Captions
- [ ] Whisper API integration
- [ ] SRT generation
- [ ] Caption overlay (FFmpeg)
- [ ] Multiple caption styles

### Week 10: Analytics Layer
- [ ] Weekly email reports
- [ ] Engagement tracking
- [ ] Best game/content analysis
- [ ] Growth metrics

### Deliverables
- [ ] 20 customers supported
- [ ] TikTok draft uploads
- [ ] Auto-captions
- [ ] Weekly analytics emails
- [ ] Job queue handling load

---

## Phase 3: Revenue & Refinement (Week 11-13)
**Goal:** 10 paying customers, raise prices

### Week 11: Pricing Tiers
- [ ] Implement Tier 2: Growth ($149)
- [ ] Implement Tier 3: Professional ($299)
- [ ] Add collab matching feature
- [ ] Add best time recommendations

### Week 12: Reliability
- [ ] Error monitoring (Sentry)
- [ ] Alert system (failures)
- [ ] Auto-recovery flows
- [ ] Token expiry handling

### Week 13: Launch
- [ ] Raise prices to final tiers
- [ ] Public launch announcement
- [ ] Case studies from beta
- [ ] Referral program

### Deliverables
- [ ] 10 paying customers
- [ ] $1499-2990/mo revenue
- [ ] 90% uptime achieved
- [ ] Public case studies

---

## Technical Milestones

### Month 1
- [x] Twitch EventSub working
- [x] Clip API integration
- [x] YouTube uploads
- [x] 5 beta customers

### Month 2
- [x] Job queue (Temporal/BullMQ)
- [x] TikTok draft uploads
- [x] Whisper captions
- [x] 20 customers supported

### Month 3
- [x] All tiers implemented
- [x] Direct TikTok posting (if approved)
- [x] 10 paying customers
- [x] $2k+/mo revenue

---

## Daily Operations (Once Live)

### Morning (15 min)
- [ ] Check dashboard: any failures
- [ ] Review overnight webhook deliveries
- [ ] Check token refresh success

### Afternoon (30 min)
- [ ] Review clip quality (spot check)
- [ ] Respond to customer messages
- [ ] Fix any broken flows

### Weekly (2 hours)
- [ ] Send analytics reports (automated)
- [ ] Review metrics, adjust algorithms
- [ ] Customer check-ins (beta)

---

## Success Metrics

### Month 1
- 5 beta customers
- 50+ clips created
- 0 critical failures

### Month 2
- 20 total customers
- 200+ clips/week
- 95% automated (no manual intervention)

### Month 3
- 10 paying customers
- $2k+/mo revenue
- 40% MoM growth
- <5% churn

---

## Risk Mitigation

| Risk | Mitigation |
|------|------------|
| Twitch Clip API fails | Retry logic + manual fallback queue |
| YouTube quota denied | Apply early, multiple projects |
| TikTok rejection | Fallback to draft upload |
| Token expiry | Auto-refresh job queue |
| 100 streams end at once | Sequential processing |
| Customer churn | Case studies + results proof |

---

## Costs Estimate (Month 1-3)

| Expense | Monthly |
|---------|---------|
| Vercel hosting | $20 |
| PostgreSQL (Supabase) | $25 |
| Redis (Upstash) | $20 |
| Whisper API | ~$30 |
| YouTube quota | $0 (free) |
| GitHub Actions | $5 |
| **Total** | **~$100/mo** |

---

## Next Actions

**TODAY:**
1. Create landing page (simple)
2. Twitter DM 5 streamers
3. Set up project repo

**THIS WEEK:**
1. Get 3 pre-commitments
2. Set up Twitch Dev app
3. Create database schema

---

*Last updated: 2026-02-08*  
*Status: Documentation complete, ready to build*