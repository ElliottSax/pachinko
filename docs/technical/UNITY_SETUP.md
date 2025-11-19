# Unity Project Setup Guide

**Project**: Pachinko Champions
**Unity Version**: 2022.3 LTS
**Platform**: Android
**Last Updated**: November 19, 2025

---

## Prerequisites

### Software Requirements

**Required**:
- [ ] Unity Hub (latest version)
- [ ] Unity 2022.3 LTS
- [ ] Android SDK (API Level 24+, Target 33+)
- [ ] JDK 11 or newer
- [ ] Git 2.30+
- [ ] Visual Studio 2022 / JetBrains Rider 2023+

**Optional but Recommended**:
- [ ] Android Studio (for device testing and profiling)
- [ ] Git LFS (for large assets)
- [ ] Sourcetree / GitKraken (Git GUI)

### Hardware Requirements

**Minimum**:
- CPU: 4-core Intel/AMD
- RAM: 8 GB
- Storage: 20 GB free
- GPU: DirectX 11 compatible

**Recommended**:
- CPU: 6-core Intel/AMD (for fast builds)
- RAM: 16 GB (for smooth editor performance)
- Storage: SSD with 50 GB free
- GPU: DirectX 11 compatible with 2GB+ VRAM

### Android Device

- Android 7.0 (API 24) or higher
- USB debugging enabled
- USB cable for development

---

## Step 1: Install Unity Hub & Editor

### 1.1 Download Unity Hub

1. Go to [https://unity.com/download](https://unity.com/download)
2. Download Unity Hub
3. Install Unity Hub

### 1.2 Install Unity Editor

1. Open Unity Hub
2. Go to **Installs** tab
3. Click **Install Editor**
4. Select **Unity 2022.3 LTS** (latest patch version)
5. Click **Next**

### 1.3 Add Modules

Select these modules:

**Platforms**:
- ✅ Android Build Support
  - ✅ Android SDK & NDK Tools
  - ✅ OpenJDK

**Documentation**:
- ✅ Documentation (optional but recommended)

**Development Tools**:
- ✅ Visual Studio (if not already installed)
  - OR JetBrains Rider (install separately)

Click **Install** and wait for completion (may take 30-60 minutes).

---

## Step 2: Create New Project

### 2.1 Create Project in Unity Hub

1. Open Unity Hub
2. Click **New Project**
3. Select Unity version: **2022.3.x**
4. Select template: **2D (URP)** (Universal Render Pipeline)
5. Project name: `Pachinko Champions`
6. Location: Choose appropriate directory
7. Click **Create Project**

Unity will create and open the project (may take a few minutes).

### 2.2 Verify URP Setup

1. In Unity Editor, go to **Edit > Project Settings**
2. Navigate to **Graphics**
3. Verify **Scriptable Render Pipeline Settings** is set to `UniversalRP-HighQuality`
4. Navigate to **Quality**
5. Verify quality levels reference URP assets

---

## Step 3: Configure Project Settings

### 3.1 Player Settings

Go to **Edit > Project Settings > Player**

**Company & Product**:
```
Company Name: [Your Studio Name]
Product Name: Pachinko Champions
```

**Icon**:
- Default Icon: Use placeholder (will update later)

**Android Settings**:
```
Package Name: com.[yourstudio].pachinko
  (Must be lowercase, no spaces, unique)

Version: 1.0.0
Bundle Version Code: 1

Minimum API Level: Android 7.0 'Nougat' (API Level 24)
Target API Level: Android 13.0 'Tiramisu' (API Level 33) or higher
```

**Identification**:
- Override Default Package Name: ✅

**Configuration**:
```
Scripting Backend: IL2CPP
API Compatibility Level: .NET Standard 2.1
Active Input Handling: Input System Package (New)
```

**Architecture**:
- ✅ ARMv7 (32-bit support)
- ✅ ARM64 (64-bit, required by Google Play)

**Graphics**:
```
Graphics APIs:
  1. OpenGLES3
  2. Vulkan
Auto Graphics API: ✅
Multithreaded Rendering: ✅
```

**Optimization**:
```
Prebake Collision Meshes: ✅
Preloaded Assets: Keep empty for now
Vertex Compression: Mixed (configure per-mesh)
Optimize Mesh Data: ✅
```

### 3.2 Quality Settings

Go to **Edit > Project Settings > Quality**

**Configure 3 Quality Levels**:

1. **Low** (for old/budget devices):
   - Texture Quality: Half Res
   - Anti Aliasing: Disabled
   - Shadows: Disabled
   - VSync: Don't Sync
   - Particle Raycast Budget: 256

2. **Medium** (default):
   - Texture Quality: Full Res
   - Anti Aliasing: 2x Multi Sampling
   - Shadows: Disabled (2D game)
   - VSync: Don't Sync (target frame rate instead)
   - Particle Raycast Budget: 512

3. **High** (for modern devices):
   - Texture Quality: Full Res
   - Anti Aliasing: 4x Multi Sampling
   - Shadows: Disabled
   - VSync: Don't Sync
   - Particle Raycast Budget: 1024

Set **Default** quality level to **Medium**.

### 3.3 Physics2D Settings

Go to **Edit > Project Settings > Physics 2D**

```
Gravity: (0, -9.81)
Default Material: None (we'll create custom)

Velocity Iterations: 8
Position Iterations: 3
Velocity Threshold: 1
Max Linear Correction: 0.2
Max Angular Correction: 8
Max Translation Speed: 100
Max Rotation Speed: 360

Baumgarte Scale: 0.2
Baumgarte Time of Impact Scale: 0.75
Time to Sleep: 0.5
Linear Sleep Tolerance: 0.01
Angular Sleep Tolerance: 2

Queries Hit Triggers: ✓
Queries Start In Colliders: ✗
Callbacks On Disable: ✗

Reuse Collision Callbacks: ✓ (performance optimization)
Auto Sync Transforms: ✗ (manual control for performance)
```

**Collision Matrix**:
- Set up layers later (Ball, Peg, Wall, etc.)

### 3.4 Audio Settings

Go to **Edit > Project Settings > Audio**

```
Global Volume: 1
DSP Buffer Size: Best Performance
Sample Rate: 48000 Hz (high quality)
Virtualization Mode: Pool Size (adjust later if needed)
```

### 3.5 Time Settings

Go to **Edit > Project Settings > Time**

```
Fixed Timestep: 0.02 (50 Hz physics)
Maximum Allowed Timestep: 0.1
Time Scale: 1
Maximum Particle Timestep: 0.03
```

### 3.6 Tags and Layers

Go to **Edit > Project Settings > Tags and Layers**

**Add Layers**:
```
Layer 6: Ball
Layer 7: Peg
Layer 8: Wall
Layer 9: Trigger
Layer 10: UI
```

**Add Tags**:
```
Ball
PegBlue
PegOrange
PegGreen
PegPurple
PegSteel
PowerUp
Bucket
```

---

## Step 4: Install Essential Packages

Go to **Window > Package Manager**

### 4.1 Verify Pre-Installed Packages

**Already included with URP template**:
- ✅ Universal RP
- ✅ Shader Graph
- ✅ 2D Sprite
- ✅ 2D Animation (may need to install)
- ✅ TextMeshPro

### 4.2 Install Input System

1. In Package Manager, go to **Unity Registry**
2. Search for **Input System**
3. Click **Install**
4. When prompted to restart, click **Yes**

### 4.3 Install 2D Tools

**2D Sprite**:
- Should be pre-installed; verify it's there

**2D Tilemap Editor** (optional for backgrounds):
- Search and install if needed

### 4.4 Install Cinemachine (Optional)

For camera effects like screen shake:
1. Search for **Cinemachine**
2. Click **Install**

### 4.5 Install Mobile Notifications (for later)

1. Search for **Mobile Notifications**
2. Click **Install**
3. Configure later in Phase 5

---

## Step 5: Set Up Version Control (Git)

### 5.1 Initialize Git Repository

**Option A: Command Line**
```bash
cd /path/to/Pachinko Champions
git init
```

**Option B: GitHub Desktop**
1. File > New Repository
2. Select project folder
3. Initialize

### 5.2 Create .gitignore

Unity Hub creates a basic `.gitignore`, but ensure it includes:

```gitignore
# Unity generated
[Ll]ibrary/
[Tt]emp/
[Oo]bj/
[Bb]uild/
[Bb]uilds/
[Ll]ogs/
[Uu]ser[Ss]ettings/

# Visual Studio cache
.vs/

# Rider cache
.idea/

# OS generated
.DS_Store
Thumbs.db

# Unity specific
*.pidb.meta
*.pdb.meta
*.mdb.meta
sysinfo.txt
*.apk
*.aab
*.unitypackage

# Crashlytics
crashlytics-build.properties

# Autogenerated VS/MD/Consulo solution and project files
ExportedObj/
.consulo/
*.csproj
*.unityproj
*.sln
*.suo
*.tmp
*.user
*.userprefs
*.pidb
*.booproj
*.svd
*.pdb
*.mdb
*.opendb
*.VC.db
```

### 5.3 Make Initial Commit

```bash
git add .
git commit -m "Initial Unity project setup"
```

### 5.4 Connect to GitHub (if using)

```bash
git remote add origin https://github.com/yourusername/pachinko-champions.git
git branch -M main
git push -u origin main
```

---

## Step 6: Set Up Project Structure

### 6.1 Create Folder Structure

In the **Project** window, create this structure under **Assets**:

```
Assets/
├── _Project/
│   ├── Scenes/
│   │   ├── MainMenu.unity
│   │   ├── Gameplay.unity
│   │   └── Loading.unity
│   ├── Scripts/
│   │   ├── Core/
│   │   │   ├── Managers/
│   │   │   ├── Events/
│   │   │   └── Utilities/
│   │   ├── Gameplay/
│   │   │   ├── Ball/
│   │   │   ├── Peg/
│   │   │   ├── PowerUps/
│   │   │   └── Physics/
│   │   ├── UI/
│   │   ├── Audio/
│   │   ├── VFX/
│   │   ├── Save/
│   │   └── Services/
│   ├── Prefabs/
│   │   ├── Ball/
│   │   ├── Pegs/
│   │   ├── VFX/
│   │   └── UI/
│   ├── Data/
│   │   ├── Levels/
│   │   ├── PowerUps/
│   │   ├── Characters/
│   │   └── Config/
│   ├── Art/
│   │   ├── Sprites/
│   │   │   ├── Pegs/
│   │   │   ├── Balls/
│   │   │   ├── Backgrounds/
│   │   │   └── UI/
│   │   ├── VFX/
│   │   └── Animations/
│   ├── Audio/
│   │   ├── Music/
│   │   ├── SFX/
│   │   └── Ambience/
│   ├── Materials/
│   │   └── Physics2D/
│   ├── Shaders/
│   └── Resources/
├── Plugins/
└── Settings/
```

**Tips**:
- Prefix custom folders with `_` to keep them at top
- Use consistent naming (PascalCase for folders)
- Organize by feature, not type (where appropriate)

### 6.2 Create Initial Scenes

1. **MainMenu.unity**:
   - Right-click **Scenes** folder
   - Create > Scene
   - Name it **MainMenu**
   - Double-click to open
   - Save

2. **Gameplay.unity**:
   - Same process
   - This will be the main game scene

3. Set **Gameplay** as active scene for development

---

## Step 7: Configure URP for 2D

### 7.1 Adjust URP Asset

1. In Project window, navigate to **Settings**
2. Find `UniversalRP-HighQuality` (Renderer Data)
3. Select it and configure:

```
Renderer List:
  - UniversalRenderer (default)

General:
  Depth Texture: No
  Opaque Texture: No

Quality:
  HDR: Yes (for bloom effects)
  MSAA: 4x (Medium quality), 2x (Low), 8x (High)
  Render Scale: 1.0
  Upscaling Filter: Automatic

Lighting:
  Main Light: Disabled (2D game, no 3D lighting)
  Additional Lights: Disabled

Shadows:
  All shadow settings: Disabled (2D game)

Post-processing:
  Enabled: Yes ✓ (for bloom, color grading)

Adaptive Performance:
  Use Adaptive Performance: Yes ✓ (for mobile optimization)
```

### 7.2 Create 2D Renderer (Optional Advanced)

For 2D-specific optimizations:

1. Right-click in **Settings** folder
2. Create > Rendering > URP Renderer (2D)
3. Name it `2D_Renderer`
4. In `UniversalRP-HighQuality`, set this as default renderer
5. Configure 2D lights if needed (we won't use initially)

---

## Step 8: Test Android Build

### 8.1 Set Platform to Android

1. Go to **File > Build Settings**
2. Select **Android**
3. Click **Switch Platform** (may take a few minutes)

### 8.2 Configure Build Settings

```
Build System: Gradle
Build App Bundle (Google Play): ✓ (for release)
  OR
Build App Bundle: ✗ (for quick testing, creates APK)

Compression Method: LZ4 (faster)
  OR
Compression Method: LZ4HC (smaller, slower builds)

Development Build: ✓ (for testing)
  - Script Debugging: ✓
  - Autoconnect Profiler: ✓ (if profiling)
```

### 8.3 Test Build

1. Click **Build** (not Build and Run for first test)
2. Choose output location (e.g., `Builds/Android/`)
3. Name it `PachinkoTest.apk`
4. Wait for build to complete
5. Transfer APK to Android device and install
   - OR use **Build and Run** if device connected via USB

### 8.4 Verify Build

- App should launch
- Show empty scene (expected)
- No crashes
- Runs smoothly

**If build fails**:
- Check Android SDK path: Edit > Preferences > External Tools
- Ensure JDK is installed
- Check console for errors

---

## Step 9: Set Up Development Tools

### 9.1 Configure Visual Studio / Rider

**Visual Studio**:
1. Open in Unity: **Assets > Open C# Project**
2. Install Unity extensions if prompted
3. Set font size, theme, preferences

**Rider** (Recommended):
1. Install Rider
2. In Unity: **Edit > Preferences > External Tools**
3. Set External Script Editor to **Rider**
4. Open project in Rider
5. Install Unity support plugin

### 9.2 Install Unity Packages for Productivity

**ProBuilder** (for level editing - optional):
- Install via Package Manager
- Useful for blocking out levels

**Polybrush** (for texture painting - optional):
- Install via Package Manager

### 9.3 Editor Layout

Set up efficient editor layout:
1. Window > Layouts > Default (start here)
2. Customize:
   - Large Scene view (center)
   - Hierarchy (left)
   - Inspector (right)
   - Project (bottom left)
   - Console (bottom right)
3. Save layout: Window > Layouts > Save Layout As... > "Pachinko Dev"

---

## Step 10: Initial Test Scripts

### 10.1 Create GameManager

1. In **Scripts/Core/Managers/**, create `GameManager.cs`
2. Write basic singleton:

```csharp
using UnityEngine;

namespace PachinkoChampions.Core
{
    public class GameManager : MonoBehaviour
    {
        public static GameManager Instance { get; private set; }

        private void Awake()
        {
            if (Instance == null)
            {
                Instance = this;
                DontDestroyOnLoad(gameObject);
                Initialize();
            }
            else
            {
                Destroy(gameObject);
            }
        }

        private void Initialize()
        {
            Debug.Log("GameManager initialized!");

            // Set target frame rate for mobile
            Application.targetFrameRate = 60;
        }
    }
}
```

3. Create empty GameObject in scene
4. Attach GameManager script
5. Press Play - should see "GameManager initialized!" in Console

### 10.2 Verify Input System

1. Create test script `InputTest.cs`:

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class InputTest : MonoBehaviour
{
    private void Update()
    {
        if (Mouse.current.leftButton.wasPressedThisFrame)
        {
            Vector2 mousePos = Mouse.current.position.ReadValue();
            Debug.Log($"Clicked at: {mousePos}");
        }

        if (Touchscreen.current != null && Touchscreen.current.primaryTouch.press.isPressed)
        {
            Vector2 touchPos = Touchscreen.current.primaryTouch.position.ReadValue();
            Debug.Log($"Touched at: {touchPos}");
        }
    }
}
```

2. Attach to GameObject
3. Press Play and click - should see mouse/touch positions

---

## Project Setup Complete! ✅

### Verification Checklist

- [ ] Unity 2022.3 LTS installed with Android module
- [ ] Project created with URP 2D template
- [ ] Player settings configured for Android
- [ ] Quality settings configured (Low/Medium/High)
- [ ] Physics2D settings configured
- [ ] Essential packages installed (Input System, etc.)
- [ ] Git repository initialized and .gitignore configured
- [ ] Project folder structure created
- [ ] URP configured for 2D rendering
- [ ] Test Android build successful
- [ ] IDE configured (VS/Rider)
- [ ] Basic scripts tested (GameManager, Input)

---

## Next Steps

1. **Read**: [Technical Architecture Document](ARCHITECTURE.md)
2. **Start**: Phase 1 Week 1 - Implement Ball Physics
3. **Reference**: [Implementation Plan](../planning/IMPLEMENTATION_PLAN.md)
4. **Join Community**: Share progress, ask questions!

---

## Troubleshooting

### Common Issues

**Issue**: Build fails with SDK error
- **Fix**: Edit > Preferences > External Tools > Android SDK path
- Verify path points to Android SDK (usually in `%LOCALAPPDATA%\Android\Sdk`)

**Issue**: URP shaders appear pink
- **Fix**: Edit > Rendering > Materials > Convert All Built-in Materials to URP

**Issue**: Input System conflicts with old Input Manager
- **Fix**: Project Settings > Player > Active Input Handling > Input System Package (New)

**Issue**: Low frame rate in editor
- **Fix**: Edit > Project Settings > Quality > V Sync Count > Don't Sync

---

**Setup Version**: 1.0
**Last Updated**: November 19, 2025
**Ready to Code!** Let's build this game! 🚀
