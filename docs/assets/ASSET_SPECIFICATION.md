# Asset Specification Document

**Project**: Pachinko Champions
**Version**: 1.0
**Last Updated**: November 19, 2025

---

## Table of Contents

1. [Art Assets](#art-assets)
2. [Audio Assets](#audio-assets)
3. [UI Assets](#ui-assets)
4. [VFX Assets](#vfx-assets)
5. [Asset Sources & Budget](#asset-sources--budget)
6. [Production Schedule](#production-schedule)

---

## Art Assets

### Sprites

#### Ball Sprites

| Asset Name | Size | Format | Quantity | Notes |
|------------|------|--------|----------|-------|
| Ball_Default | 128x128 | PNG | 1 | White ball, will be tinted |
| Ball_Fireball | 128x128 | PNG | 1 | Flaming effect variant |
| Ball_Ghost | 128x128 | PNG | 1 | Translucent for Spooky Ball |
| Ball_Electric | 128x128 | PNG | 1 | For Chain Lightning power-up |

**Style**: Simple circle with subtle shading, clean cartoon style
**Export Settings**: PNG, transparent background, 128x128px

#### Peg Sprites

| Asset Name | Size | Format | Quantity | Color | Notes |
|------------|------|--------|----------|-------|-------|
| Peg_Blue | 64x64 | PNG | 1 | #3498DB | Standard peg |
| Peg_Orange | 64x64 | PNG | 1 | #E67E22 | Objective peg |
| Peg_Green | 64x64 | PNG | 1 | #2ECC71 | Power-up activator |
| Peg_Purple | 64x64 | PNG | 1 | #9B59B6 | Bonus peg |
| Peg_Steel | 64x64 | PNG | 1 | #95A5A6 | Obstacle, metallic look |
| Peg_Explosive | 64x64 | PNG | 1 | #E74C3C | With warning icon |

**Style**: Circular, flat design with subtle gradient
**Animation Frames** (for hit animation):
- Peg_Hit_Frame1 through Peg_Hit_Frame4 (scale and fade)

#### Background Sprites

**World 1: Forest Grove**
| Asset Name | Size | Format | Notes |
|------------|------|--------|-------|
| BG_Forest_Sky | 1080x1920 | PNG | Gradient sky with trees |
| BG_Forest_Midground | 1080x1920 | PNG | Tree silhouettes |
| BG_Forest_Foreground | 1080x1920 | PNG | Leaves, branches (parallax) |

**World 2: Crystal Caverns**
| Asset Name | Size | Format | Notes |
|------------|------|--------|-------|
| BG_Crystal_Sky | 1080x1920 | PNG | Dark cave background |
| BG_Crystal_Formations | 1080x1920 | PNG | Glowing crystals |
| BG_Crystal_Particles | 64x64 | PNG | Floating crystal dust |

**World 3: Sky Temple**
| Asset Name | Size | Format | Notes |
|------------|------|--------|-------|
| BG_Sky_Clouds | 1080x1920 | PNG | Blue sky with clouds |
| BG_Sky_Temple | 1080x1920 | PNG | Ancient ruins |
| BG_Sky_Sunrays | 1080x1920 | PNG | Volumetric light rays |

**World 4: Volcano Depths** (Post-MVP)
**World 5: Cosmic Nexus** (Post-MVP)

#### Character Sprites (Peg Masters)

| Character | Portrait Size | Full Body Size | Quantity | Notes |
|-----------|---------------|----------------|----------|-------|
| Bjorn the Unicorn | 512x512 | 1024x1024 | 1 | Starter character |
| Luna the Owl | 512x512 | 1024x1024 | 1 | Unlock at Level 10 |
| Additional Characters | 512x512 | 1024x1024 | 8 | Post-MVP |

**Style**: Cute, friendly, cartoony
**Variants**: Normal, Happy, Surprised expressions

#### UI Elements

| Asset Name | Size | Format | Notes |
|------------|------|--------|-------|
| Button_Normal | 256x96 | PNG | 9-slice capable |
| Button_Pressed | 256x96 | PNG | Slightly darker |
| Button_Disabled | 256x96 | PNG | Greyed out |
| Panel_Background | 512x512 | PNG | 9-slice, semi-transparent |
| Star_Empty | 128x128 | PNG | Level rating |
| Star_Filled | 128x128 | PNG | Glowing star |
| Icon_Play | 128x128 | PNG | |
| Icon_Pause | 128x128 | PNG | |
| Icon_Settings | 128x128 | PNG | |
| Icon_Shop | 128x128 | PNG | |
| Icon_Leaderboard | 128x128 | PNG | |

### Animations

#### Sprite Animations

| Animation Name | Frames | FPS | Notes |
|----------------|--------|-----|-------|
| Peg_Hit | 4 | 15 | Scale up + fade out |
| Ball_Launch | 3 | 30 | Squash and stretch |
| Star_Appear | 6 | 30 | Pop in with sparkle |
| Victory_Celebration | 12 | 30 | Character jumping |

### Textures

| Asset Name | Size | Format | Usage |
|------------|------|--------|-------|
| Particle_Circle | 256x256 | PNG | General particle |
| Particle_Star | 256x256 | PNG | Sparkle effects |
| Particle_Smoke | 256x256 | PNG | Dust/smoke |
| Gradient_Radial | 512x512 | PNG | Glow effects |
| Noise_Texture | 512x512 | PNG | Dissolve shader |

### Total Art Asset Count (MVP)

- **Sprites**: ~40 individual sprites
- **Backgrounds**: 9 layers across 3 worlds
- **UI Elements**: 15+ pieces
- **Characters**: 2 characters × 3 expressions = 6
- **Textures**: 5

---

## Audio Assets

### Music Tracks

| Track Name | Length | BPM | Format | Loop | Usage |
|------------|--------|-----|--------|------|-------|
| Menu_Theme | 2:00 | 120 | OGG | Yes | Main menu |
| Forest_Theme | 2:30 | 110 | OGG | Yes | World 1 gameplay |
| Crystal_Theme | 2:30 | 115 | OGG | Yes | World 2 gameplay |
| Sky_Theme | 2:30 | 125 | OGG | Yes | World 3 gameplay |
| Fever_Mode | 1:00 | 140 | OGG | No | Victory celebration |
| Boss_Theme | 2:30 | 130 | OGG | Yes | Boss levels (optional) |

**Style**: Upbeat, electronic with orchestral elements
**Layers**: Main melody + 3 intensity layers for dynamic music
**Format**: OGG Vorbis, 22050 Hz, Stereo, Quality 5

### Sound Effects

#### Ball SFX

| SFX Name | Variations | Length | Format | Usage |
|----------|------------|--------|--------|-------|
| Ball_Launch | 2 | 0.5s | OGG | Ball launch |
| Ball_Bounce | 5 | 0.2s | OGG | Peg collision (pitched) |
| Ball_Land | 1 | 0.3s | OGG | Ball lands in bucket |

#### Peg SFX

| SFX Name | Variations | Length | Format | Usage |
|----------|------------|--------|--------|-------|
| Peg_Hit_Blue | 3 | 0.2s | OGG | Blue peg hit (C note) |
| Peg_Hit_Orange | 3 | 0.2s | OGG | Orange peg (E note) |
| Peg_Hit_Green | 2 | 0.3s | OGG | Green peg (G note) |
| Peg_Hit_Purple | 2 | 0.3s | OGG | Purple peg (A note) |
| Peg_Hit_Steel | 2 | 0.3s | OGG | Steel peg (F note, metallic) |
| Peg_Hit_Explosive | 1 | 0.5s | OGG | Explosion sound |
| Peg_Destroy | 3 | 0.4s | OGG | Peg destruction |

#### Power-Up SFX

| SFX Name | Length | Format | Usage |
|----------|--------|--------|-------|
| PowerUp_Activate | 0.5s | OGG | Generic activation |
| PowerUp_MultiBall | 0.5s | OGG | Ball split sound |
| PowerUp_Fireball | 0.7s | OGG | Fire whoosh |
| PowerUp_ZenBall | 1.0s | OGG | Calming chime |
| PowerUp_SpaceBlast | 0.6s | OGG | Sci-fi explosion |
| PowerUp_Ghost | 0.5s | OGG | Ethereal whisper |

#### Combo SFX

| SFX Name | Length | Format | Usage |
|----------|--------|--------|-------|
| Combo_Good | 0.3s | OGG | 5-9 pegs |
| Combo_Great | 0.4s | OGG | 10-14 pegs |
| Combo_Huge | 0.5s | OGG | 15-19 pegs |
| Combo_Massive | 0.7s | OGG | 20+ pegs |

#### UI SFX

| SFX Name | Length | Format | Usage |
|----------|--------|--------|-------|
| UI_Click | 0.1s | OGG | Button press |
| UI_Confirm | 0.2s | OGG | Confirm action |
| UI_Cancel | 0.2s | OGG | Cancel/back |
| UI_PageSwipe | 0.3s | OGG | Screen transition |
| UI_Achievement | 1.0s | OGG | Achievement unlock |
| UI_FreeBall | 0.8s | OGG | Free ball earned |
| UI_Victory | 2.0s | OGG | Level complete jingle |
| UI_Defeat | 1.5s | OGG | Level failed |
| UI_StarEarn | 0.4s | OGG | Star appears (3 variations) |

### Total Audio Asset Count (MVP)

- **Music Tracks**: 6
- **Sound Effects**: ~45 individual sounds

---

## UI Assets

### Fonts

| Font Name | Style | Sizes | Usage |
|-----------|-------|-------|-------|
| Primary_Font | Bold, Sans-Serif | 24, 36, 48, 72 | Scores, titles |
| Secondary_Font | Regular, Rounded | 18, 24, 32 | Body text, buttons |
| Score_Font | Outline, Bold | 48, 64, 96 | Large score display |

**Recommended Fonts**:
- Primary: "Fredoka One" or "Baloo 2"
- Secondary: "Quicksand" or "Nunito"
- Score: "Passion One" or custom outlined font

### UI Screens (Mockups Needed)

| Screen Name | Elements | Priority |
|-------------|----------|----------|
| Main Menu | Logo, Play, Events, Shop, Settings | High |
| Level Select | World map, level grid, stars | High |
| Gameplay HUD | Score, balls, power-up, pause | High |
| Pause Menu | Resume, restart, settings, quit | High |
| Victory Screen | Stars, score, rewards, next/retry | High |
| Defeat Screen | Score, retry, quit | High |
| Settings | Volume sliders, quality, about | Medium |
| Shop | Currency, items, purchase buttons | Medium |
| Tutorial | Step-by-step instructions, arrows | High |

### Icons & Symbols

| Icon Name | Size | Usage |
|-----------|------|-------|
| Icon_Orbs | 64x64 | Soft currency |
| Icon_Gems | 64x64 | Premium currency |
| Icon_Ball | 64x64 | Lives/balls indicator |
| Icon_Star | 64x64 | Rating system |
| Icon_Lock | 64x64 | Locked content |
| Icon_Check | 64x64 | Completed/enabled |
| Icon_X | 64x64 | Disabled/cancel |
| Icon_Info | 64x64 | Information |
| Icon_Volume | 64x64 | Audio settings |

---

## VFX Assets

### Particle Effects

| Effect Name | Particle Count | Lifetime | Usage |
|-------------|----------------|----------|-------|
| Hit_Particles | 10-15 | 0.5s | Peg collision |
| Combo_Burst | 20-30 | 1.0s | Combo milestones |
| Fever_Confetti | 100+ | 2.0s | Fever mode |
| Victory_Fireworks | 50 | 1.5s | Level complete |
| Trail_Standard | 15 | 0.3s | Ball trail |
| Trail_Fire | 20 | 0.4s | Fireball power-up |
| Trail_Ghost | 10 | 0.8s | Spooky ball |
| Explosion_Small | 20 | 0.5s | Explosive peg |
| Explosion_Large | 40 | 0.8s | Space blast |
| Sparkle_Small | 5 | 0.3s | Misc sparkles |
| Glow_Pulse | 1 | 1.0s | Power-up ready |

**Particle Textures**:
- Circle (main particle shape)
- Star (sparkles)
- Smoke (wispy effects)
- Line (trails)

### Shader Effects

| Shader Name | Type | Usage |
|-------------|------|-------|
| Glow_Outline | Sprite | Active power-ups, special pegs |
| Dissolve | Sprite | Peg destruction |
| Pulse | Sprite | Breathing animation |
| Color_Flash | Sprite | Hit feedback |

### Screen Effects

| Effect Name | Type | Usage |
|-------------|------|-------|
| Screen_Shake | Camera | Big hits, explosions |
| Bloom | Post-Process | Glow effects |
| Color_Grading | Post-Process | Fever mode intensity |
| Vignette | Post-Process | Tense moments |

---

## Asset Sources & Budget

### Option 1: DIY (Minimal Budget <$500)

**Art**:
- Create simple vector graphics in Inkscape (free)
- Or use Affinity Designer ($55 one-time)
- Export to PNG sprites

**Audio**:
- **Music**: Use royalty-free sites
  - Incompetech.com (free with attribution)
  - Purple Planet Music (free)
  - Or FL Studio ($200) to create custom
- **SFX**:
  - Freesound.org (free with attribution)
  - Zapsplat.com (free tier)
  - Or Bfxr.net (free, generate 8-bit sounds)

**Total DIY Cost**: $0-255

### Option 2: Asset Store (Low Budget $500-1,000)

**Unity Asset Store Packs**:
- **2D Casual Game Art**: $30-100 per pack
  - "Cartoon 2D Mobile Game UI Pack" (~$40)
  - "2D Mega Pack" with sprites (~$60)
  - "Casual Game SFX" (~$30)

**Envato Elements** (subscription ~$33/month):
- Unlimited downloads of graphics, music, SFX
- Cancel after 1-2 months of heavy downloading

**Total Asset Store Cost**: $500-1,000

### Option 3: Contractor (Medium Budget $2,000-5,000)

**Contract Artist**:
- Fiverr, Upwork, ArtStation
- $500-2,000 for full sprite set
- $500-1,000 for backgrounds
- $300-500 for UI design

**Contract Audio Designer**:
- Fiverr, Upwork
- $500-1,500 for music tracks
- $300-800 for SFX package

**Total Contractor Cost**: $2,000-5,000

### Recommended Approach

**MVP Phase (Weeks 1-9)**:
- Use placeholder art (colored circles, simple shapes)
- Free audio from Freesound/Incompetech
- **Cost**: $0

**Polish Phase (Weeks 10-15)**:
- Purchase Unity Asset Store packs
- OR hire contractor for final art/audio
- **Cost**: $500-2,000

**Post-Launch**:
- Commission custom art for differentiation
- Professional audio polish
- **Cost**: $1,000-3,000

---

## Production Schedule

### Phase 1 (Weeks 1-3): Prototyp

e
- **Art**: Placeholder sprites (colored circles)
- **Audio**: No audio (focus on feel)
- **Time**: 0 hours art production

### Phase 2 (Weeks 4-9): Core Gameplay
- **Art**: Basic sprites from asset store or simple creation
- **Audio**: Free SFX from Freesound
- **Time**: 20-40 hours art production (if DIY)

### Phase 3 (Weeks 10-15): Polish
- **Art**: All final sprites, backgrounds, UI
  - Week 10-11: VFX sprites and textures
  - Week 12-13: Character and world art
  - Week 14-15: UI polish
- **Audio**: All music and SFX
  - Week 12: Source/create music tracks
  - Week 13: Create/source SFX library
- **Time**: 60-100 hours art/audio production

### Post-MVP (Weeks 16+): Expansion
- **Art**: Additional worlds, characters, cosmetics
- **Audio**: Event themes, additional SFX

---

## Asset Quality Standards

### Art Assets

**Resolution**:
- UI elements: 2x device resolution (for retina displays)
- Sprites: Power-of-2 dimensions when possible (64, 128, 256, 512)
- Backgrounds: 1080x1920 minimum (cover most phones)

**Format**:
- PNG with transparency
- 32-bit color depth
- No artifacts or jagged edges

**Compression**:
- ASTC 6x6 for Android (set in Unity import settings)
- Aim for <150 MB total app size

### Audio Assets

**Quality**:
- Sample Rate: 22050 Hz (mobile-optimized)
- Music: Stereo, OGG Vorbis Quality 5
- SFX: Mono (unless spatial needed), OGG Vorbis Quality 6
- Normalize audio to -3dB to prevent clipping

**Format**:
- OGG Vorbis (compressed, good quality)
- No WAV or uncompressed (too large)

**Length**:
- Music: 2-3 minutes (loopable)
- SFX: <1 second (most), exceptions for ambience
- Total audio size: <30 MB

---

## Asset Naming Conventions

**Sprites**:
```
{Category}_{Name}_{Variant}_{Size}.png

Examples:
Ball_Default_128.png
Peg_Blue_64.png
BG_Forest_Sky_1080x1920.png
UI_Button_Normal_256x96.png
```

**Audio**:
```
{Type}_{Name}_{Variation}.ogg

Examples:
Music_Forest_Theme.ogg
SFX_Ball_Bounce_01.ogg
SFX_Peg_Hit_Blue_02.ogg
```

**Consistency**: All lowercase with underscores, descriptive names

---

## Deliverables Checklist

### MVP Deliverables (End of Week 15)

**Art Assets**:
- [ ] Ball sprites (4 variants)
- [ ] Peg sprites (6 types)
- [ ] World 1-3 backgrounds (9 layers)
- [ ] UI elements (15+ pieces)
- [ ] 2 Character portraits
- [ ] Particle textures (5)

**Audio Assets**:
- [ ] 6 Music tracks
- [ ] 45+ Sound effects
- [ ] UI sounds

**VFX Assets**:
- [ ] 10+ Particle systems configured
- [ ] 4+ Screen effects

**Total MVP Assets**: ~70 art pieces, ~50 audio clips

---

## Asset Integration Workflow

1. **Asset Creation/Purchase**
2. **Import to Unity**
   - Place in appropriate folder
   - Configure import settings (compression, filter mode)
3. **Create Prefabs**
   - Assign sprites to game objects
   - Set up components (colliders, animators)
4. **Test in Scene**
   - Verify visual quality
   - Check performance impact
5. **Optimize**
   - Compress textures
   - Atlas sprites where possible
   - Profile performance

---

**Document Version**: 1.0
**Last Updated**: November 19, 2025
**Status**: Ready for Asset Production

This specification provides a complete asset list for the MVP. Prioritize placeholders during prototyping, then upgrade to polished assets during the polish phase!
