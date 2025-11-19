# Game Design Document: Pachinko Champions

**Version**: 1.0
**Date**: November 19, 2025
**Platform**: Android
**Genre**: Casual, Physics-Based, Puzzle
**Target Audience**: Ages 13+, Casual to Mid-Core Players

---

## Table of Contents

1. [Game Overview](#game-overview)
2. [Core Gameplay](#core-gameplay)
3. [Game Mechanics](#game-mechanics)
4. [Progression System](#progression-system)
5. [Power-Ups & Abilities](#power-ups--abilities)
6. [Levels & World Design](#levels--world-design)
7. [Visual Design](#visual-design)
8. [Audio Design](#audio-design)
9. [User Interface](#user-interface)
10. [Monetization](#monetization)
11. [Social Features](#social-features)
12. [LiveOps & Events](#liveops--events)

---

## Game Overview

### High Concept
"Peggle meets Slay the Spire" - A physics-based pachinko game with roguelike progression, strategic power-ups, and competitive social features.

### Unique Selling Points
1. **Strategic Physics**: Not just luck - aiming and power-up usage matter
2. **Roguelike Elements**: Procedural power-up unlocks and meta-progression
3. **Satisfying Juice**: Screen shake, particles, and audio feedback on every action
4. **Social Competition**: Leaderboards, tournaments, and ghost replays
5. **Regular Content**: Weekly events and seasonal updates

### Core Experience
Players launch balls into a vertically-oriented playfield filled with pegs, obstacles, and targets. The goal is to clear all orange pegs while maximizing score through combos and strategic power-up usage. Each level presents unique layouts requiring different strategies.

### Inspiration
- **Peglin**: Roguelike progression and strategic depth
- **Peggle**: Satisfying physics and visual feedback
- **Pachinko**: Core ball physics and aesthetic
- **Angry Birds**: Level-based structure and star rating system

---

## Core Gameplay

### Game Loop

```
Launch Ball → Ball Falls Through Pegs → Collect Score/Rewards →
    Level Complete? → Yes: Next Level
                  → No: Launch Next Ball
```

### Core Mechanics Summary

1. **Ball Launching**: Drag to aim, release to launch with power control
2. **Physics Simulation**: Realistic gravity, bounce, and collision
3. **Peg Clearing**: Hit pegs to score points and clear objectives
4. **Power-Ups**: Activate special abilities for strategic advantage
5. **Combo System**: Chain hits for multiplier bonuses
6. **Fever Mode**: Clear all orange pegs for bonus celebration

### Win/Lose Conditions

**Win**: Clear all orange pegs before running out of balls
**Lose**: Run out of balls with orange pegs remaining

**Star Rating**:
- 1 Star: Level complete
- 2 Stars: Complete with 40%+ balls remaining
- 3 Stars: Complete with 60%+ balls remaining OR score 1.5x par

---

## Game Mechanics

### 1. Ball Launching System

**Input Method**:
- Touch and drag anywhere on screen to aim
- Pull back distance controls power (visual rubber band)
- Release to launch
- Trajectory prediction line shows path (upgradeable)

**Launch Arc**:
- Ball launches from fixed top position
- Trajectory arc visible (first 3 bounces by default)
- Can be upgraded to show more bounces
- Prediction accuracy improves with upgrades

**Ball Properties**:
- Standard ball: Normal bounce, standard damage
- Variant balls (unlockable): Different physics/effects

### 2. Physics System

**Ball Behavior**:
- Gravity: 9.8 m/s² downward
- Bounciness: 0.7 coefficient (prevents excessive velocity)
- Rotation: Balls rotate based on velocity
- Mass: Affects bounce power

**Collision Detection**:
- Circle colliders for all pegs and balls
- Physics2DMaterial for bounce characteristics
- Continuous collision detection for fast-moving balls

**Peg Types**:
- **Blue Pegs**: Standard pegs, removed when hit
- **Orange Pegs**: Objectives, must clear all (25 per level)
- **Green Pegs**: Power-up activators (2 per level)
- **Purple Pegs**: Bonus points (5 per level)
- **Steel Pegs**: Immovable obstacles
- **Explosive Pegs**: Chain reaction triggers

### 3. Scoring System

**Base Points**:
- Blue Peg: 100 points
- Orange Peg: 500 points
- Purple Peg: 1,000 points
- Green Peg: 300 points

**Multipliers**:
- Combo x2: Hit 5+ pegs in one shot
- Combo x3: Hit 10+ pegs in one shot
- Combo x5: Hit 15+ pegs in one shot
- Combo x10: Hit 20+ pegs in one shot (rare)

**Bonus Points**:
- Bucket Catch: +10,000 points (ball lands in moving bucket at bottom)
- Style Shot: +5,000 points (special trick shots)
- Perfect Clear: +50,000 points (clear level with 1 ball)
- No Waste: +25,000 points (use exactly enough balls)

**Free Ball Thresholds**:
- 25,000 points: +1 ball
- 75,000 points: +1 ball
- 150,000 points: +1 ball
- Every 100,000 thereafter: +1 ball

### 4. Combo System

**Combo Tracking**:
- Pegs hit in single shot count toward combo
- Combo meter fills on right side of screen
- Visual effects intensify with higher combos
- Audio pitch increases with combo level

**Combo Benefits**:
- Score multiplier (see above)
- Fever meter fills faster
- Power-up charge increases
- Visual screen effects (bloom, particles)

### 5. Fever Mode

**Activation**:
- Triggers when last orange peg is cleared
- "EXTREME FEVER!" text + celebration
- Remaining balls shoot automatically
- All pegs become blue (max points)

**Effects**:
- Score multiplier x10
- Dramatic music change
- Confetti particles
- Screen shake and bloom
- Automatic ball launching
- Beethoven's "Ode to Joy" plays (Peggle homage)

---

## Progression System

### Player Progression

**Experience & Levels**:
- Earn XP from completing levels and daily quests
- Player level increases XP cap
- Each level grants: Soft currency + Cosmetic unlock
- Max level: 100 (expandable)

**Meta Progression Tracks**:

1. **Level Completion** (Main Campaign)
   - 100 levels across 5 worlds (20 levels each)
   - 3-star rating system per level
   - Unlock next world at 75% completion

2. **Power-Up Mastery**
   - Use power-ups to gain XP toward mastery
   - Mastery unlocks enhanced versions
   - 5 mastery levels per power-up

3. **Character Collection**
   - 10 "Peg Masters" (characters) to unlock
   - Each has unique passive bonus
   - Unlock via progression milestones

4. **Board Themes**
   - Cosmetic board variations
   - Unlock via achievements and events
   - 20+ themes planned

### Unlockables

**Power-Ups** (Unlock Order):
1. Multi-Ball (Level 5)
2. Fireball (Level 10)
3. Zen Ball (Level 15)
4. Space Blast (Level 20)
5. Spooky Ball (Level 30)
6. Flower Power (Level 40)
7. Pyramid Power (Level 50)
8. Flippers (Level 60)
9. Magic Hat (Level 75)
10. Chain Lightning (Level 100)

**Characters** (Peg Masters):
1. **Bjorn the Unicorn** - Shows enhanced trajectory (Starter)
2. **Luna the Owl** - +10% score multiplier
3. **Renfield the Pumpkin** - Spooky Ball charges faster
4. **Tula the Flower** - Extra green peg per level
5. **Warren the Rabbit** - +1 starting ball per level
6. **Claude the Lobster** - Fireball deals extra damage
7. **Splork the Alien** - Space Blast radius +50%
8. **Hu the Tiger** - Zen Ball duration increased
9. **Marina the Squid** - Multi-Ball creates extra balls
10. **Celestia the Dragon** - All power-ups enhanced

---

## Power-Ups & Abilities

### Core Power-Ups

**1. Multi-Ball** (Common)
- **Effect**: Splits ball into 3 copies
- **Duration**: Until all balls finish
- **Strategy**: Maximize peg coverage
- **Visual**: Ball splits with particle burst
- **Sound**: Split/scatter sound
- **Cooldown**: Can use once per shot

**2. Fireball** (Common)
- **Effect**: Ball destroys all pegs in path without bouncing
- **Duration**: 3 seconds
- **Strategy**: Clear straight lines of pegs
- **Visual**: Flaming trail effect
- **Sound**: Whoosh + crackling fire
- **Cooldown**: Once per shot

**3. Zen Ball** (Uncommon)
- **Effect**: Slow motion, enhanced trajectory prediction
- **Duration**: 5 seconds
- **Strategy**: Precision aiming for difficult shots
- **Visual**: Purple aura, motion blur
- **Sound**: Calming chime, slowed ambient
- **Cooldown**: Once per shot

**4. Space Blast** (Uncommon)
- **Effect**: Random 5 pegs explode when ball lands
- **Duration**: Instant on landing
- **Strategy**: Clear clustered areas
- **Visual**: Cosmic explosion particles
- **Sound**: Sci-fi explosion
- **Cooldown**: Once per shot

**5. Spooky Ball** (Rare)
- **Effect**: Ball respawns at top when it exits bottom
- **Duration**: 3 respawns
- **Strategy**: Rack up massive combos
- **Visual**: Ghost trail, ethereal glow
- **Sound**: Eerie whisper
- **Cooldown**: Once per 3 shots

**6. Flower Power** (Rare)
- **Effect**: Creates explosion of petals that clear nearby pegs
- **Duration**: Instant when hitting orange peg
- **Strategy**: Chain reactions
- **Visual**: Colorful petal burst
- **Sound**: Magical sparkle
- **Cooldown**: Once per shot

**7. Pyramid Power** (Epic)
- **Effect**: Lights up pyramid formation, all lit pegs clear
- **Duration**: Instant
- **Strategy**: Massive point gains
- **Visual**: Golden light rays
- **Sound**: Ancient power rumble
- **Cooldown**: Once per 5 shots

**8. Flippers** (Epic)
- **Effect**: Pinball-style flippers appear at bottom
- **Duration**: 10 seconds
- **Strategy**: Control ball trajectory
- **Visual**: Physical flippers + bounce effects
- **Sound**: Pinball machine sounds
- **Cooldown**: Once per 3 shots

**9. Magic Hat** (Legendary)
- **Effect**: Ball teleports to optimal position
- **Duration**: Instant
- **Strategy**: Perfect setup for combos
- **Visual**: Magic sparkles, disappear/reappear
- **Sound**: Magical *poof*
- **Cooldown**: Once per level

**10. Chain Lightning** (Legendary)
- **Effect**: Lightning chains between pegs from ball
- **Duration**: Continuous while ball moves
- **Strategy**: Clear entire sections
- **Visual**: Electric arcs between pegs
- **Sound**: Thunder and crackling
- **Cooldown**: Once per 10 shots

### Power-Up Activation

**Green Pegs**:
- 2 randomly placed per level
- Hitting activates selected power-up
- Must pre-select power-up before launch
- Visual glow indicates active power-up

**Charging System** (Alternative):
- Power-ups charge over multiple shots
- Hitting pegs adds charge
- Combos charge faster
- Full charge = ready to activate

---

## Levels & World Design

### World Structure

**5 Worlds, 20 Levels Each = 100 Total Levels**

**World 1: Forest Grove** (Levels 1-20)
- **Theme**: Natural, wooden pegs, leaves
- **Difficulty**: Tutorial → Easy
- **Mechanics Introduced**: Basic physics, blue/orange pegs
- **Boss Level**: Giant tree with many branches

**World 2: Crystal Caverns** (Levels 21-40)
- **Theme**: Crystals, gems, underground
- **Difficulty**: Easy → Medium
- **Mechanics Introduced**: Purple bonus pegs, steel obstacles
- **Boss Level**: Crystal formation maze

**World 3: Sky Temple** (Levels 41-60)
- **Theme**: Clouds, ancient ruins, celestial
- **Difficulty**: Medium
- **Mechanics Introduced**: Moving pegs, wind zones
- **Boss Level**: Floating temple platforms

**World 4: Volcano Depths** (Levels 61-80)
- **Theme**: Lava, fire, molten rock
- **Difficulty**: Medium → Hard
- **Mechanics Introduced**: Explosive pegs, fire hazards
- **Boss Level**: Lava flow obstacles

**World 5: Cosmic Nexus** (Levels 81-100)
- **Theme**: Space, stars, galaxies
- **Difficulty**: Hard → Expert
- **Mechanics Introduced**: Gravity wells, portals, black holes
- **Boss Level**: Black hole with extreme gravity

### Level Design Principles

**Difficulty Curve**:
- Gradual increase in complexity
- New mechanic every 5 levels
- Boss level every 20 levels (extra challenge)
- Difficulty spike, then plateau for mastery

**Layout Patterns**:
- **Pyramid**: Clustered center with expanding sides
- **Corridor**: Narrow paths requiring precision
- **Scatter**: Random peg placement (luck-based)
- **Maze**: Winding paths with dead ends
- **Symmetry**: Mirror layouts for aesthetic appeal
- **Hybrid**: Combination of above

**Peg Density**:
- Early levels: 40-60 total pegs
- Mid levels: 60-80 total pegs
- Late levels: 80-100 total pegs
- Boss levels: 100-120 total pegs

**Ball Allocation**:
- Tutorial: 15 balls
- Early: 10-12 balls
- Mid: 8-10 balls
- Late: 6-8 balls
- Expert: 5-6 balls
- Par is designed for skilled play with some margin

---

## Visual Design

### Art Style

**Overall Aesthetic**: Colorful cartoon with modern polish
- Flat design with subtle gradients
- Bold outlines for clarity
- Vibrant color palette
- Smooth animations
- Generous particle effects

**Inspiration**: Peggle, Peglin, Monument Valley

### Color Palette

**Primary Colors**:
- Background: Soft gradients (sky blue → purple)
- Pegs: Bright, saturated colors
- UI: White/light with colored accents

**Peg Colors**:
- Blue: #3498DB (Standard)
- Orange: #E67E22 (Objective)
- Green: #2ECC71 (Power-up)
- Purple: #9B59B6 (Bonus)
- Steel: #95A5A6 (Obstacle)
- Red: #E74C3C (Explosive)

**World Themes**:
- Forest: Greens, browns, earth tones
- Crystal: Blues, purples, teals
- Sky: Whites, golds, light blues
- Volcano: Reds, oranges, blacks
- Cosmic: Deep purples, blues, starry

### Visual Effects

**Particle Systems**:
1. **Ball Trail**: Subtle motion blur or glow trail
2. **Peg Hit**: Small burst of matching color particles
3. **Combo Burst**: Escalating particle density with combo level
4. **Fever Mode**: Screen-wide confetti and sparkles
5. **Power-Up Activation**: Unique effect per power-up
6. **Level Complete**: Victory celebration fireworks

**Screen Effects**:
1. **Screen Shake**: On big hits and combos
2. **Bloom**: Glow effect on special pegs and fever mode
3. **Color Grading**: Intensifies during fever
4. **Vignette**: Darkens edges during tense moments
5. **Slow Motion**: Brief slowdown on satisfying hits

**Shader Effects**:
1. **Glow/Outline**: Active power-ups and special pegs
2. **Pulse Animation**: Selected power-up breathing effect
3. **Dissolve**: Peg destruction animation
4. **Ripple**: Water-like distortion on impact

---

## Audio Design

### Music

**Main Menu**: Upbeat, whimsical orchestral
**Gameplay**: Layered electronic music with dynamic intensity
**Fever Mode**: Triumphant orchestral (Ode to Joy homage)
**Boss Levels**: Epic, intense variations
**Victory**: Short celebratory jingle

**Dynamic Music System**:
- Layers add with combo level
- Intensity increases near completion
- Tempo slightly increases with tension
- Smooth transitions between states

### Sound Effects

**Ball Physics**:
- Launch: Rubber band snap
- Peg Hit: Metallic ping (pitch varies by peg type)
- Bounce: Soft bounce sound
- Landing: Thud in bucket

**Pegs**:
- Blue: Standard "ding" (C note)
- Orange: Higher "ding" (E note)
- Green: Power-up "chime" (G note)
- Purple: Bonus "sparkle" (A note)
- Steel: Deep "clang" (F note)
- Explosive: "Boom" with bass

**UI**:
- Button Press: Soft click
- Confirm: Pleasant chime
- Cancel: Soft beep
- Page Swipe: Whoosh
- Achievement: Fanfare

**Power-Ups**: Unique sound per ability (described in power-up section)

**Combo System**:
- Combo 2x: Ding + echo
- Combo 3x: Ding + echo + harmony
- Combo 5x: Musical chord progression
- Combo 10x: Full orchestra hit

---

## User Interface

### Main Menu

**Layout**:
```
[Logo: Pachinko Champions]
[Continue] (if save exists)
[Play]
[Events]
[Collection]
[Shop]
[Settings]
[Social/Leaderboards]
```

**Background**: Animated, subtle ball physics demo

### Level Select

**World Map View**:
- Horizontal scrolling through worlds
- Visual theme per world
- Lock icons on unavailable worlds
- Progress bar showing completion

**Level Grid**:
- 4x5 grid per world (20 levels)
- Shows star rating (0-3 stars)
- High score display
- Lock/unlock status
- Tap to play or view details

### In-Game HUD

**Top Bar**:
- [Level #] [Star Progress] [Score]
- [Balls Remaining] (visual icons)

**Left Side**:
- Current combo meter (vertical bar)
- Fever meter (fills as orange pegs cleared)

**Right Side**:
- Selected power-up (large icon)
- Power-up charge/cooldown

**Bottom**:
- Pause button (hamburger icon)
- Power-up selection (swipeable carousel)

**Center**:
- Clean playfield
- Minimal UI overlap

### Pause Menu

```
[Resume]
[Restart Level]
[Power-Up Selection]
[Settings]
[Quit to Map]
```

### Results Screen

**Victory**:
```
★ ★ ★ (Stars earned)
Score: 125,000
Best: 98,500 (NEW RECORD!)
Balls Remaining: 3
Rewards:
  + 100 Soft Currency
  + 50 XP
[Next Level] [Replay] [Return to Map]
```

**Defeat**:
```
Level Failed
Score: 45,000
Pegs Remaining: 5
[Watch Ad for +5 Balls] [Retry] [Return to Map]
```

---

## Monetization

### Economy Design

**Dual Currency System**:

**Soft Currency: "Orbs"**
- Earned through gameplay
- Used for: Power-up upgrades, continues, cosmetics (basic)
- Sources: Level completion, daily quests, ads, events
- Generous distribution (player-friendly)

**Premium Currency: "Gems"**
- Purchased with real money (IAP)
- Used for: Premium cosmetics, time skips, exclusive power-ups, battle pass
- Sources: IAP, rare quest rewards, events, referrals
- Limited free distribution

### In-App Purchases

**Starter Pack** - $0.99
- 100 Gems + 1,000 Orbs + Multi-Ball unlock
- First-time purchase only
- High value proposition

**Gem Packs**:
- Handful: 100 Gems - $1.99
- Pouch: 500 Gems - $4.99 (5% bonus)
- Sack: 1,200 Gems - $9.99 (20% bonus)
- Chest: 2,500 Gems - $19.99 (25% bonus)
- Vault: 6,500 Gems - $49.99 (30% bonus)

**Battle Pass** - $4.99/month
- Free track: Basic rewards
- Premium track: Exclusive cosmetics, gems, power-ups
- 50 tiers, time-limited (monthly)

**Remove Ads** - $2.99
- Permanent ad removal
- Retain rewarded video ads (optional)

**Power-Up Packs**:
- Starter Pack: 10x each common power-up - $1.99
- Pro Pack: 5x each rare power-up - $4.99
- Legend Pack: 3x each legendary power-up - $9.99

### Rewarded Video Ads

**Placements**:
1. **Continue After Fail**: Watch ad for +5 balls
2. **Double Rewards**: 2x level completion rewards
3. **Free Power-Up**: Random power-up charge
4. **Daily Bonus**: Extra daily reward chest
5. **Tournament Entry**: Free entry to paid tournament

**Frequency Cap**: Max 5 ads per day (player-friendly)

### Monetization Strategy

**Goals**:
- ARPDAU: $0.10-0.15
- Payer Conversion: 5-10%
- Ad Revenue: 40% of total
- IAP Revenue: 60% of total

**Philosophy**:
- Never pay-to-win (skill matters)
- Generous free experience
- Premium = convenience + cosmetics
- No aggressive pop-ups

---

## Social Features

### Leaderboards

**Types**:
1. **Global**: Top 100 worldwide
2. **Friends**: Compare with connected friends
3. **Country**: Top players in your region
4. **Weekly**: Resets every Monday
5. **All-Time**: Permanent hall of fame

**Metrics**:
- High Score (per level)
- Total Score (cumulative)
- Stars Collected
- Tournament Rankings

### Ghost Replay

**Feature**: Watch friends' winning shots
- Select friend from leaderboard
- See their exact ball trajectory
- Learn strategies
- Challenge to beat their score

### Score Sharing

**Auto-Generated Cards**:
- Screenshot of victory screen
- Score, stars, level info
- "Beat my score!" CTA
- Deep link to game

**Share Destinations**:
- Social media (Twitter, Facebook, Instagram)
- Messaging apps (WhatsApp, Telegram)
- Clipboard copy

### Tournaments

**Weekly Tournaments**:
- Special curated levels
- Limited attempts (5 tries)
- Leaderboard rankings
- Top 10% get rewards

**Entry**:
- Free: 1 entry per tournament
- Soft Currency: Additional entries
- Ad: Free extra entry
- Premium: Unlimited entries

**Rewards**:
- 1st Place: 1,000 Gems + Exclusive Cosmetic
- Top 10: 500 Gems + Rare Cosmetic
- Top 100: 100 Gems + Orbs
- Top 10%: 50 Gems + Orbs
- Participation: 10 Gems + Orbs

### Clan System (Future)

**Planned Features**:
- Create/join clans (50 members max)
- Clan chat
- Cooperative events
- Clan leaderboards
- Shared rewards

---

## LiveOps & Events

### Daily Quests

**3 Daily Quests** (Resets at midnight local time):
1. Play 5 levels - Reward: 50 Orbs
2. Clear 50 orange pegs - Reward: 75 Orbs
3. Activate 10 power-ups - Reward: 100 Orbs

**Weekly Quest** (Resets Monday):
- Earn 20 stars - Reward: 100 Gems + 500 Orbs

### Daily Login Rewards

**7-Day Cycle**:
- Day 1: 100 Orbs
- Day 2: 150 Orbs
- Day 3: 10 Gems
- Day 4: 200 Orbs + Rare Power-Up
- Day 5: 300 Orbs
- Day 6: 25 Gems
- Day 7: 50 Gems + Epic Power-Up + Exclusive Cosmetic

**Streak Bonus**: Login 30 days straight for special reward

### Seasonal Events

**Major Holidays** (2-week events):
- Christmas, Halloween, Easter, Summer, New Year

**Event Features**:
- Themed board reskin
- Limited-time levels (10-15 special levels)
- Exclusive cosmetic rewards
- Event currency and shop
- Special power-up variants

**Example: Halloween Event "Spooky Pegs"**
- Pumpkin-themed boards
- Ghost ball featured
- Exclusive Halloween cosmetics
- Limited-time "Trick or Treat" tournament

### Limited-Time Modes

**Weekly Rotating Modes**:
1. **Endless Mode**: See how far you can go
2. **Time Attack**: Clear pegs against the clock
3. **One-Shot Challenge**: Beat level with 1 ball
4. **Accuracy Mode**: Minimum balls for max stars
5. **Chaos Mode**: Random power-ups every shot

**Rewards**: Leaderboard rankings, unique cosmetics

### Battle Pass

**Monthly Battle Pass** (50 tiers):

**Free Track Rewards**:
- Orbs, power-ups, cosmetics (basic)
- Every 10 tiers: Guaranteed reward

**Premium Track Rewards** ($4.99):
- Gems at every tier
- Exclusive cosmetics
- Rare/Epic power-ups
- XP boosters
- Tier 50: Legendary cosmetic + 500 Gems

**Progression**:
- Earn XP from playing and quests
- ~2-3 hours of play per week to complete
- Casual-friendly pacing

---

## Technical Requirements

### Performance Targets

- **Frame Rate**: 60 FPS on mid-range devices (2021+)
- **Loading Time**: <3 seconds per level
- **App Size**: <150 MB initial download
- **Battery**: <15% drain per hour of play
- **Memory**: <512 MB RAM usage

### Supported Devices

- **Minimum**: Android API Level 24 (Android 7.0)
- **Recommended**: Android API Level 29+ (Android 10+)
- **Screen Sizes**: 4.5" to 7" (phones and small tablets)
- **Aspect Ratios**: 16:9, 18:9, 19.5:9, 20:9

### Connectivity

- **Offline Play**: Core gameplay fully functional offline
- **Online Features**: Leaderboards, events, cloud save require connection
- **Data Usage**: <5 MB per hour of play
- **Sync**: Automatic cloud save every 5 minutes

---

## Future Expansion Ideas

### Post-Launch Content

**Year 1 Roadmap**:
- Month 1-3: Bug fixes, balance updates, first events
- Month 4-6: World 6 (20 new levels), new power-ups
- Month 7-9: Clan system, cooperative events
- Month 10-12: World 7, year-end celebration event

**Potential Features**:
- Level editor (user-generated content)
- PvP real-time mode
- Story mode with narrative
- Additional characters with unique abilities
- Cross-platform play (iOS release)
- Nintendo Switch port

---

## Appendices

### Glossary

- **Peg**: Static object that ball collides with
- **Master**: Character with unique passive ability
- **Fever**: Bonus mode when level objectives complete
- **Combo**: Multiple pegs hit in single shot
- **Par**: Expected number of balls to complete level

### References

- Peggle (PopCap Games)
- Peglin (Red Nexus Games)
- Pachinko (Traditional Japanese game)
- Monument Valley (Visual style reference)

---

**Document Version**: 1.0
**Last Updated**: November 19, 2025
**Status**: Complete - Ready for Development

**Next Steps**:
1. Review and approve GDD
2. Create technical architecture document
3. Begin prototype development
4. Create art style guide
5. Develop audio direction document
