# Minimum Viable Product (MVP) Specification

**Project**: Pachinko Champions
**Version**: 1.0
**Target Completion**: End of Phase 3 (Week 15)

---

## MVP Definition

**The MVP is the smallest version of the game that:**
1. Demonstrates the core value proposition
2. Is enjoyable to play for 30+ minutes
3. Can be used to validate market fit
4. Provides foundation for future features

**What the MVP IS**:
- A complete, polished experience
- Fun and engaging core loop
- Professional presentation
- Ready for soft launch testing

**What the MVP is NOT**:
- Feature-complete final product
- Monetization-optimized
- Socially-connected
- LiveOps-enabled

---

## MVP Feature Set

### ✅ MUST HAVE (Critical)

#### Core Gameplay
- [ ] Ball launching with drag controls
- [ ] Trajectory prediction (3 bounces)
- [ ] Physics simulation (gravity, bounce, collision)
- [ ] Peg types: Blue, Orange, Green, Purple, Steel
- [ ] Peg collision and destruction
- [ ] Scoring system with multipliers
- [ ] Combo system
- [ ] Free ball rewards (at score thresholds)
- [ ] Fever mode (all orange pegs cleared)
- [ ] Win/lose conditions
- [ ] Ball bucket catch bonus

#### Progression
- [ ] 50 levels across 3 worlds
  - World 1: Forest Grove (20 levels)
  - World 2: Crystal Caverns (20 levels)
  - World 3: Sky Temple (10 levels)
- [ ] Star rating (1-3 stars per level)
- [ ] Level unlocking (linear progression)
- [ ] High score tracking
- [ ] Player level system (XP from gameplay)
- [ ] Power-up unlocking via progression

#### Power-Ups
- [ ] 5 power-ups:
  1. Multi-Ball
  2. Fireball
  3. Zen Ball
  4. Space Blast
  5. Spooky Ball
- [ ] Green peg activation system
- [ ] Power-up selection UI

#### Visual & Audio
- [ ] Polished 2D sprites (pegs, balls, backgrounds)
- [ ] Particle effects (hit, combo, fever, victory)
- [ ] Screen shake on impacts
- [ ] Post-processing (bloom for glows)
- [ ] Background music (3 tracks minimum)
- [ ] Sound effects (launch, hit, power-up, UI)
- [ ] Dynamic audio (combo pitch scaling)

#### UI/UX
- [ ] Main menu
- [ ] Level select (world map style)
- [ ] In-game HUD (score, balls, power-up)
- [ ] Pause menu
- [ ] Victory screen (with star animation)
- [ ] Defeat screen
- [ ] Settings (volume, graphics quality)
- [ ] Interactive tutorial (levels 1-3)

#### Technical
- [ ] 60 FPS on mid-range Android devices
- [ ] Local save/load (PlayerPrefs)
- [ ] Object pooling (balls, particles)
- [ ] Performance optimization
- [ ] No game-breaking bugs
- [ ] Crash-free rate >98%

---

### 🤔 SHOULD HAVE (Important but not critical)

These features add value but MVP can launch without them:

- [ ] 2 additional power-ups (Flower Power, Pyramid Power)
- [ ] 2 characters (Bjorn + 1 more)
- [ ] Character passive bonuses
- [ ] Cosmetic customization (3 ball skins, 3 board themes)
- [ ] Additional visual effects (trails, dissolve shaders)
- [ ] Dynamic music system (layering with intensity)
- [ ] Accessibility options (colorblind mode, one-handed mode)
- [ ] In-game hints/tips
- [ ] Replay last shot button

---

### 🎨 COULD HAVE (Nice to have)

These features are deferred to post-launch:

- [ ] IAP and ads integration
- [ ] Virtual economy (soft/premium currency)
- [ ] Leaderboards
- [ ] Achievements
- [ ] Cloud save
- [ ] Daily quests
- [ ] Events system
- [ ] Push notifications
- [ ] Social features (score sharing)
- [ ] Additional worlds (World 4-5)
- [ ] More characters (8 remaining)
- [ ] Advanced power-ups (Flippers, Magic Hat, Chain Lightning)

---

### ❌ WON'T HAVE (Explicitly out of scope for MVP)

- Real-time multiplayer
- Level editor
- User-generated content
- Story mode / narrative
- Clan system
- PvP modes
- Cross-platform play
- VR/AR features

---

## MVP Success Criteria

### Playtest Metrics (Week 15)

**Engagement**:
- [ ] Average session: >5 minutes
- [ ] Levels played per session: >3
- [ ] Tutorial completion: >90%
- [ ] Level 10 reach: >60% of players
- [ ] Level 20 completion: >40% of players

**Satisfaction**:
- [ ] "Would recommend": >70% yes
- [ ] "Enjoyed experience": >80% yes
- [ ] "Would play again": >70% yes
- [ ] NPS score: >30

**Technical**:
- [ ] Crash-free rate: >98%
- [ ] Frame rate: 60 FPS on mid-range devices
- [ ] Load time: <3 seconds per level
- [ ] No game-breaking bugs

**Qualitative**:
- [ ] "Physics feel good": >80% agreement
- [ ] "Controls are intuitive": >85% agreement
- [ ] "Game is polished": >75% agreement
- [ ] "Want more content": >70% agreement

### Go/No-Go Decision (End of Week 15)

**GO** if:
- All MUST HAVE features complete
- Playtest metrics meet targets
- No critical bugs
- Performance targets met
- Team confident in product

**NO-GO** if:
- Core gameplay not fun
- Major technical issues
- Metrics significantly below target
- Content incomplete

**If NO-GO**: Allocate 2-4 additional weeks for iteration before proceeding to Phase 4.

---

## MVP Content Breakdown

### Levels (50 Total)

**World 1: Forest Grove** (20 levels)
| Level Range | Difficulty | Features Introduced |
|-------------|------------|---------------------|
| 1-1 to 1-3 | Tutorial | Basic mechanics, orange pegs |
| 1-4 to 1-8 | Easy | Multi-Ball power-up |
| 1-9 to 1-13 | Easy-Medium | Purple bonus pegs |
| 1-14 to 1-19 | Medium | Steel obstacles, Fireball |
| 1-20 | Boss | All mechanics, challenging layout |

**World 2: Crystal Caverns** (20 levels)
| Level Range | Difficulty | Features Introduced |
|-------------|------------|---------------------|
| 2-1 to 2-5 | Medium | Crystal theme, Zen Ball |
| 2-6 to 2-10 | Medium | Moving pegs (optional) |
| 2-11 to 2-15 | Medium-Hard | Space Blast power-up |
| 2-16 to 2-19 | Hard | Complex layouts |
| 2-20 | Boss | Crystal maze |

**World 3: Sky Temple** (10 levels)
| Level Range | Difficulty | Features Introduced |
|-------------|------------|---------------------|
| 3-1 to 3-5 | Hard | Sky theme, Spooky Ball |
| 3-6 to 3-10 | Expert | Advanced mechanics |

### Power-Ups (5 in MVP)

1. **Multi-Ball** (Unlock: Level 1-4)
   - Split into 3 balls
   - Beginner-friendly
   - Teaches coverage strategy

2. **Fireball** (Unlock: Level 1-14)
   - Destroys pegs in line
   - Teaches precision aiming
   - Good for clearing obstacles

3. **Zen Ball** (Unlock: Level 2-1)
   - Slow motion + enhanced prediction
   - Teaches advanced techniques
   - Accessibility aid

4. **Space Blast** (Unlock: Level 2-11)
   - Random peg explosions
   - Teaches positioning
   - High excitement factor

5. **Spooky Ball** (Unlock: Level 3-1)
   - Ball respawns 3 times
   - Advanced power-up
   - Combo enabler

### Characters (Minimal for MVP)

1. **Bjorn the Unicorn** (Starter)
   - Passive: Enhanced trajectory (show 5 bounces instead of 3)
   - Tutorial character
   - Approachable design

2. **Luna the Owl** (Unlock: Player Level 10)
   - Passive: +10% score multiplier
   - Reward for progression
   - Shows character variety

---

## MVP Development Phases

### Phase 1: Prototype (Weeks 1-3) ✅
**Deliverable**: 5 test levels, core physics validated
**Completion**: Can play and complete levels

### Phase 2: Core Gameplay (Weeks 4-9) ✅
**Deliverable**: 20 levels, 3 power-ups, progression
**Completion**: Game loop complete, progression rewarding

### Phase 3: Polish & Content (Weeks 10-15) ✅
**Deliverable**: 50 levels, VFX, audio, UI polish
**Completion**: **MVP COMPLETE**

---

## Post-MVP Path

### Phase 4: Monetization (Weeks 16-18)
**Transform MVP into soft launch candidate**:
- Add IAP and ads
- Implement virtual economy
- Analytics integration
- Balance for retention + monetization

### Phase 5: Social & LiveOps (Weeks 19-24)
**Make game "live service ready"**:
- Leaderboards and achievements
- Cloud save
- Daily quests
- Events framework
- Push notifications

### Phase 6: Launch (Weeks 25-27)
**Go to market**:
- Performance optimization
- ASO and marketing assets
- Soft launch → full release

---

## MVP Testing Plan

### Internal Testing (Weeks 1-15)

**Weekly Playtests**:
- Team members (if applicable)
- Friends and family
- Focus on: feel, bugs, fun factor

**Bi-Weekly Metrics Review**:
- Progression through levels
- Time spent per level
- Power-up usage
- Difficulty spikes

### External Beta (End of Week 15)

**Recruit 50-100 testers**:
- GameDev communities (Reddit, Discord)
- Social media followers
- Friends of friends
- Diverse devices and demographics

**Testing Duration**: 1 week

**Feedback Collection**:
- Survey (Google Forms)
- Analytics (basic event tracking)
- Direct feedback (Discord channel)
- Bug reports (GitHub issues or Trello)

**Questions to Answer**:
1. Is the core gameplay fun?
2. Is the tutorial clear?
3. Is the difficulty curve good?
4. Do players want more content?
5. Are there any game-breaking bugs?
6. Does it run well on your device?
7. Would you recommend this game?
8. What would make you play daily?

---

## MVP Scope Management

### How to Prevent Scope Creep

1. **Refer to this document**: Is the feature in MVP spec?
2. **MoSCoW Prioritization**: Must/Should/Could/Won't
3. **Timeboxing**: If it takes >2 days, defer it
4. **Defer to post-launch**: Most "Could Have" features
5. **MVP Mantra**: "Is this required for a complete experience?"

### When to Add Features

**Add if**:
- Critical for core experience
- Playtesters request unanimously
- Technical dependency (needed for later phase)

**Defer if**:
- Nice to have but not essential
- Only some playtesters request
- Can be added post-launch easily

**Example**:
- "Add daily quests" → DEFER (Phase 5)
- "Fix level 15 difficulty spike" → ADD (critical for player flow)

---

## MVP Budget

### Time Budget: 15 Weeks

| Phase | Weeks | Percentage |
|-------|-------|-----------|
| Phase 1 | 3 | 20% |
| Phase 2 | 6 | 40% |
| Phase 3 | 6 | 40% |

### Effort Budget (Person-Weeks)

**Solo Developer**: 15 person-weeks
**Small Team (2)**: 30 person-weeks
**Team (3)**: 45 person-weeks

**Breakdown by Discipline** (3-person team):
- Programming: 18 person-weeks (40%)
- Design: 13.5 person-weeks (30%)
- Art: 9 person-weeks (20%)
- Audio: 2.25 person-weeks (5%)
- QA: 2.25 person-weeks (5%)

### Financial Budget (Minimal)

**Essential**:
- Google Play registration: $25
- Assets (if needed): $200-500
- **Total**: $225-525

**Recommended**:
- Unity Pro: $200/month (if needed for profiling)
- Contract artists: $500-1000
- Contract audio: $300-500
- **Total**: $1,000-2,000

---

## Launch Readiness Checklist (End of Week 15)

### Features
- [ ] All MUST HAVE features implemented
- [ ] All SHOULD HAVE features attempted (defer if needed)
- [ ] 50 levels complete and tested
- [ ] 5 power-ups working
- [ ] Tutorial teaches all mechanics

### Quality
- [ ] 60 FPS on mid-range devices
- [ ] <3 second load times
- [ ] No game-breaking bugs
- [ ] No progression blockers
- [ ] Visual polish complete
- [ ] Audio polish complete

### Testing
- [ ] Internal playtest complete
- [ ] External beta complete
- [ ] Feedback incorporated
- [ ] Metrics meet targets

### Documentation
- [ ] Known issues list
- [ ] Future features list
- [ ] Test plan for Phase 4

### Team Readiness
- [ ] Team confident in product
- [ ] No major concerns
- [ ] Excited to proceed

---

## MVP Success = Foundation for Growth

The MVP is not the end—it's the beginning. A successful MVP should:

✅ **Validate core fun**: Players enjoy the experience
✅ **Demonstrate quality**: Professional execution
✅ **Provide foundation**: Solid codebase for future features
✅ **Generate excitement**: Players want more
✅ **Inform direction**: Data shows what resonates

**After MVP, we can**:
- Add monetization with confidence
- Build social features on proven gameplay
- Expand content knowing players want it
- Market a polished, tested product

---

**Last Updated**: November 19, 2025
**Status**: MVP Scope Defined - Ready to Build
**Target Completion**: February 29, 2026 (Week 15)

**Let's build an amazing MVP!** 🎯🚀
