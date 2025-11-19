# Technical Architecture Document

**Project**: Pachinko Champions
**Version**: 1.0
**Date**: November 19, 2025
**Platform**: Android (Unity)

---

## Table of Contents

1. [System Overview](#system-overview)
2. [Technology Stack](#technology-stack)
3. [Architecture Patterns](#architecture-patterns)
4. [Core Systems](#core-systems)
5. [Data Management](#data-management)
6. [Performance Optimization](#performance-optimization)
7. [Third-Party Integration](#third-party-integration)
8. [Build & Deployment](#build--deployment)

---

## System Overview

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Unity Game Layer                     │
├─────────────────────────────────────────────────────────┤
│  UI Layer  │  Gameplay  │  VFX/Audio  │  Physics       │
├─────────────────────────────────────────────────────────┤
│              Core Systems & Managers                    │
│  GameManager │ LevelManager │ SaveManager │ EventBus  │
├─────────────────────────────────────────────────────────┤
│                  Data Layer                             │
│  ScriptableObjects │ JSON │ PlayerPrefs │ Cloud        │
├─────────────────────────────────────────────────────────┤
│               Services Layer                            │
│  Analytics │ Ads │ IAP │ Leaderboards │ Auth          │
├─────────────────────────────────────────────────────────┤
│              External Services                          │
│  Google Play │ Firebase │ Unity Services               │
└─────────────────────────────────────────────────────────┘
```

### Design Principles

1. **Modularity**: Systems are independent and loosely coupled
2. **Scalability**: Easy to add new features without refactoring
3. **Testability**: Components can be tested in isolation
4. **Performance**: Mobile-first optimization from the start
5. **Maintainability**: Clear code structure and documentation

---

## Technology Stack

### Core Technologies

**Game Engine**:
- Unity 2022.3.x LTS
- .NET Standard 2.1
- C# 9.0

**Rendering**:
- Universal Render Pipeline (URP) 14.x
- 2D Renderer
- Shader Graph

**Physics**:
- Unity Physics2D
- Box2D (underlying engine)

**Build System**:
- Unity Build Profiles
- Android Gradle 7.x
- Android SDK API 24+ (Target API 33+)

### Development Tools

**IDE**:
- Visual Studio 2022 / JetBrains Rider 2023.x
- Unity Editor 2022.3 LTS

**Version Control**:
- Git
- GitHub
- Git LFS for binary assets

**Profiling**:
- Unity Profiler
- Unity Memory Profiler
- Android Studio Profiler
- Snapdragon Profiler (for supported devices)

### Third-Party SDKs

**Analytics**:
- Unity Analytics
- Firebase Analytics

**Monetization**:
- Unity Ads 4.x
- Unity IAP 4.x

**Social**:
- Google Play Games Services v2
- Firebase Auth

**Cloud**:
- Google Play Games Services (Cloud Save)
- Firebase Realtime Database (optional)

**Notifications**:
- Firebase Cloud Messaging (FCM)

---

## Architecture Patterns

### 1. Manager Pattern

**GameManager** (Singleton)
```csharp
public class GameManager : MonoBehaviour
{
    public static GameManager Instance { get; private set; }

    public GameState CurrentState { get; private set; }

    void Awake()
    {
        if (Instance == null)
        {
            Instance = this;
            DontDestroyOnLoad(gameObject);
        }
        else
        {
            Destroy(gameObject);
        }
    }

    public void ChangeState(GameState newState) { }
}

public enum GameState
{
    MainMenu,
    Loading,
    Playing,
    Paused,
    LevelComplete,
    LevelFailed
}
```

**Other Managers**:
- LevelManager
- UIManager
- AudioManager
- SaveManager
- EventManager
- PoolManager

### 2. Event System (Observer Pattern)

**Central EventBus**:
```csharp
public static class EventBus
{
    public static event Action<int> OnScoreChanged;
    public static event Action<PegType> OnPegHit;
    public static event Action OnLevelComplete;
    public static event Action<PowerUpType> OnPowerUpActivated;

    public static void Publish<T>(T eventData) where T : IGameEvent { }
    public static void Subscribe<T>(Action<T> callback) where T : IGameEvent { }
}
```

**Benefits**:
- Decoupled communication
- Easy to add/remove listeners
- Central event logging for debugging

### 3. Object Pooling

**PoolManager**:
```csharp
public class PoolManager : MonoBehaviour
{
    private Dictionary<string, Queue<GameObject>> poolDictionary;

    public GameObject GetFromPool(string tag, Vector3 position, Quaternion rotation) { }
    public void ReturnToPool(string tag, GameObject obj) { }
    public void PreWarm(string tag, int count) { }
}
```

**Pooled Objects**:
- Balls
- Particle effects
- Hit effects
- Score popups
- UI elements

### 4. ScriptableObject Architecture

**Data-Driven Design**:
```csharp
[CreateAssetMenu(fileName = "LevelData", menuName = "Game/Level")]
public class LevelData : ScriptableObject
{
    public int levelNumber;
    public string levelName;
    public int targetOrangePegs;
    public int startingBalls;
    public PegLayout pegLayout;
    public Sprite backgroundSprite;
    public AudioClip backgroundMusic;
}
```

**SO Types**:
- LevelData
- PowerUpData
- CharacterData
- AudioConfig
- BalanceConfig

### 5. State Machine Pattern

**Ball State Machine**:
```csharp
public class BallController : MonoBehaviour
{
    private IBallState currentState;

    // States
    private IdleState idleState;
    private LaunchingState launchingState;
    private FlyingState flyingState;
    private LandedState landedState;

    public void ChangeState(IBallState newState) { }
}

public interface IBallState
{
    void Enter();
    void Update();
    void Exit();
}
```

---

## Core Systems

### 1. Physics System

**Components**:
- **BallController**: Main ball logic
- **PegController**: Peg collision handling
- **PhysicsConfig**: Tunable physics parameters

**Implementation**:
```csharp
public class BallController : MonoBehaviour
{
    private Rigidbody2D rb;
    private CircleCollider2D col;

    [SerializeField] private float launchForce = 20f;
    [SerializeField] private float gravity = 9.8f;

    void Start()
    {
        rb = GetComponent<Rigidbody2D>();
        rb.gravityScale = gravity;
    }

    public void Launch(Vector2 direction, float power)
    {
        rb.AddForce(direction * power * launchForce, ForceMode2D.Impulse);
    }

    void OnCollisionEnter2D(Collision2D collision)
    {
        if (collision.gameObject.TryGetComponent<PegController>(out var peg))
        {
            peg.OnHit(this);
            EventBus.OnPegHit?.Invoke(peg.PegType);
        }
    }
}
```

**Physics Materials**:
```csharp
// Ball Material
Bounciness: 0.7
Friction: 0.1

// Peg Material
Bounciness: 0.6
Friction: 0.0
```

**Collision Matrix**:
- Ball → Peg: Yes
- Ball → Wall: Yes
- Ball → Ball: No (ghost through each other)
- Peg → Peg: No

### 2. Scoring System

**ScoreManager**:
```csharp
public class ScoreManager : MonoBehaviour
{
    private int currentScore;
    private int comboMultiplier;
    private int pegsHitThisShot;

    public void AddScore(int basePoints, PegType pegType)
    {
        int points = basePoints * comboMultiplier;
        currentScore += points;

        EventBus.OnScoreChanged?.Invoke(currentScore);
        CheckFreeBallThreshold();
    }

    public void UpdateCombo(int pegsHit)
    {
        comboMultiplier = pegsHit switch
        {
            >= 20 => 10,
            >= 15 => 5,
            >= 10 => 3,
            >= 5 => 2,
            _ => 1
        };
    }

    private void CheckFreeBallThreshold()
    {
        // Grant free ball at 25k, 75k, 150k, etc.
    }
}
```

### 3. Level Management

**LevelManager**:
```csharp
public class LevelManager : MonoBehaviour
{
    [SerializeField] private LevelData[] allLevels;
    private LevelData currentLevel;
    private int ballsRemaining;
    private int orangePegsRemaining;

    public void LoadLevel(int levelIndex)
    {
        currentLevel = allLevels[levelIndex];
        ballsRemaining = currentLevel.startingBalls;
        SpawnPegs(currentLevel.pegLayout);
    }

    private void SpawnPegs(PegLayout layout)
    {
        foreach (var pegData in layout.pegs)
        {
            var peg = PoolManager.Instance.GetFromPool("Peg", pegData.position, Quaternion.identity);
            peg.GetComponent<PegController>().Initialize(pegData.type);
        }
    }

    public void OnBallFinished()
    {
        ballsRemaining--;

        if (orangePegsRemaining == 0)
        {
            TriggerFeverMode();
            CompleteLevel();
        }
        else if (ballsRemaining == 0)
        {
            FailLevel();
        }
    }
}
```

### 4. Trajectory Prediction

**TrajectoryPredictor**:
```csharp
public class TrajectoryPredictor : MonoBehaviour
{
    [SerializeField] private int maxPredictionSteps = 100;
    [SerializeField] private float predictionTimeStep = 0.05f;
    [SerializeField] private LineRenderer lineRenderer;

    public void PredictTrajectory(Vector2 startPos, Vector2 velocity)
    {
        Vector2[] points = new Vector2[maxPredictionSteps];
        Vector2 currentPos = startPos;
        Vector2 currentVel = velocity;

        for (int i = 0; i < maxPredictionSteps; i++)
        {
            // Simple physics prediction (not accounting for collisions)
            currentVel += Physics2D.gravity * predictionTimeStep;
            currentPos += currentVel * predictionTimeStep;

            points[i] = currentPos;

            // Stop at screen bottom
            if (currentPos.y < -10f) break;
        }

        DrawTrajectory(points);
    }

    private void DrawTrajectory(Vector2[] points)
    {
        lineRenderer.positionCount = points.Length;
        for (int i = 0; i < points.Length; i++)
        {
            lineRenderer.SetPosition(i, points[i]);
        }
    }
}
```

**Advanced Prediction** (With Bounce Simulation):
- Use raycasting to detect peg collisions
- Calculate bounce vectors
- Limit to 3-5 bounces for performance
- Upgradeable through progression

### 5. Power-Up System

**PowerUpManager**:
```csharp
public class PowerUpManager : MonoBehaviour
{
    [SerializeField] private PowerUpData[] allPowerUps;
    private PowerUpData activePowerUp;
    private bool isPowerUpReady;

    public void SelectPowerUp(PowerUpType type)
    {
        activePowerUp = GetPowerUpData(type);
    }

    public void ActivatePowerUp(BallController ball)
    {
        if (!isPowerUpReady) return;

        switch (activePowerUp.type)
        {
            case PowerUpType.MultiBall:
                ApplyMultiBall(ball);
                break;
            case PowerUpType.Fireball:
                ApplyFireball(ball);
                break;
            // ... other power-ups
        }

        isPowerUpReady = false;
        StartCooldown();
    }

    private void ApplyMultiBall(BallController originalBall)
    {
        // Clone ball 2 additional times
        for (int i = 0; i < 2; i++)
        {
            var clone = PoolManager.Instance.GetFromPool("Ball", originalBall.transform.position, Quaternion.identity);
            clone.GetComponent<BallController>().Launch(
                Random.insideUnitCircle,
                originalBall.CurrentVelocity.magnitude
            );
        }
    }
}
```

### 6. Save System

**SaveManager**:
```csharp
public class SaveManager : MonoBehaviour
{
    private const string SAVE_KEY = "PlayerSave";
    private PlayerData playerData;

    [Serializable]
    public class PlayerData
    {
        public int playerLevel;
        public int softCurrency;
        public int premiumCurrency;
        public int[] levelStars; // 3 stars per level
        public int[] levelHighScores;
        public bool[] unlockedPowerUps;
        public bool[] unlockedCharacters;
        public string selectedCharacter;
        // ... more data
    }

    public void SaveLocal()
    {
        string json = JsonUtility.ToJson(playerData, true);
        PlayerPrefs.SetString(SAVE_KEY, json);
        PlayerPrefs.Save();
    }

    public void LoadLocal()
    {
        if (PlayerPrefs.HasKey(SAVE_KEY))
        {
            string json = PlayerPrefs.GetString(SAVE_KEY);
            playerData = JsonUtility.FromJson<PlayerData>(json);
        }
        else
        {
            CreateNewSave();
        }
    }

    public async void SaveToCloud()
    {
        // Use Google Play Games Services
        var success = await PlayGamesPlatform.Instance.SavedGame.OpenWithAutomaticConflictResolution(
            "PlayerSave",
            DataSource.ReadCacheOrNetwork,
            ConflictResolutionStrategy.UseLongestPlaytime,
            OnSavedGameOpened
        );
    }
}
```

### 7. Audio System

**AudioManager**:
```csharp
public class AudioManager : MonoBehaviour
{
    [SerializeField] private AudioSource musicSource;
    [SerializeField] private AudioSource sfxSource;
    [SerializeField] private AudioSource ambienceSource;

    private Dictionary<string, AudioClip> audioClips;
    private float masterVolume = 1f;
    private float musicVolume = 0.7f;
    private float sfxVolume = 1f;

    public void PlaySFX(string clipName, float pitch = 1f)
    {
        if (audioClips.TryGetValue(clipName, out AudioClip clip))
        {
            sfxSource.pitch = pitch;
            sfxSource.PlayOneShot(clip, sfxVolume * masterVolume);
        }
    }

    public void PlayMusic(string clipName, bool loop = true)
    {
        if (audioClips.TryGetValue(clipName, out AudioClip clip))
        {
            musicSource.clip = clip;
            musicSource.loop = loop;
            musicSource.volume = musicVolume * masterVolume;
            musicSource.Play();
        }
    }

    public void SetDynamicMusicIntensity(float intensity)
    {
        // Adjust music layers based on intensity (0-1)
        // Use multiple audio sources for layered music
    }
}
```

### 8. VFX System

**VFXManager**:
```csharp
public class VFXManager : MonoBehaviour
{
    [SerializeField] private ParticleSystem hitEffect;
    [SerializeField] private ParticleSystem comboEffect;
    [SerializeField] private ParticleSystem feverEffect;

    public void PlayHitEffect(Vector3 position, Color color)
    {
        var effect = PoolManager.Instance.GetFromPool("HitEffect", position, Quaternion.identity);
        var ps = effect.GetComponent<ParticleSystem>();
        var main = ps.main;
        main.startColor = color;
        ps.Play();

        // Return to pool after duration
        StartCoroutine(ReturnEffectAfterDuration(effect, ps.main.duration));
    }

    public void TriggerScreenShake(float intensity, float duration)
    {
        Camera.main.GetComponent<CameraShake>().Shake(intensity, duration);
    }
}
```

---

## Data Management

### 1. Data Layer Architecture

**Three-Tier Storage**:

1. **ScriptableObjects** (Design-time data)
   - Level definitions
   - Power-up configurations
   - Balance parameters
   - Asset references

2. **PlayerPrefs** (Local persistent data)
   - Player progression
   - Settings
   - Achievements
   - Quick access data

3. **Cloud Storage** (Synced data)
   - Full player save
   - Cross-device sync
   - Backup and recovery

### 2. ScriptableObject Structure

**Directory Organization**:
```
Assets/
└── Data/
    ├── Levels/
    │   ├── World1/
    │   │   ├── Level_1_1.asset
    │   │   └── ...
    │   └── World2/
    ├── PowerUps/
    │   ├── MultiBall.asset
    │   └── ...
    ├── Characters/
    │   ├── Bjorn.asset
    │   └── ...
    └── Config/
        ├── PhysicsConfig.asset
        ├── BalanceConfig.asset
        └── AudioConfig.asset
```

### 3. Save Data Versioning

```csharp
[Serializable]
public class PlayerData
{
    public int saveVersion = 1; // For migration

    // Version 1 fields
    public int playerLevel;
    public int softCurrency;

    // Future: Version 2 fields with migration logic
}

public void MigrateSaveData(PlayerData data)
{
    if (data.saveVersion < 2)
    {
        // Migrate v1 to v2
        data.saveVersion = 2;
    }
}
```

### 4. Cloud Save Strategy

**Sync Triggers**:
- Level complete
- Currency change
- Every 5 minutes of play
- App backgrounded
- Manual "Sync" button

**Conflict Resolution**:
- Use longest playtime strategy
- Compare timestamps
- Allow manual selection if automatic fails

---

## Performance Optimization

### 1. Object Pooling

**Pooled Object Types**:
```csharp
public class PoolConfiguration : ScriptableObject
{
    public PoolEntry[] pools;
}

[Serializable]
public class PoolEntry
{
    public string tag;
    public GameObject prefab;
    public int prewarmCount;
    public int maxCount;
}
```

**Pool Prewarming**:
```csharp
void Start()
{
    // Prewarm pools during loading screen
    PoolManager.Instance.PreWarm("Ball", 5);
    PoolManager.Instance.PreWarm("HitEffect", 20);
    PoolManager.Instance.PreWarm("PegEffect", 50);
    PoolManager.Instance.PreWarm("ScorePopup", 10);
}
```

### 2. Sprite Atlasing

**Atlas Groups**:
- UI Atlas (all UI sprites)
- Gameplay Atlas (pegs, balls, effects)
- Character Atlas (per-world characters)
- Background Atlas (per-world backgrounds)

**Settings**:
- Max Size: 2048x2048
- Format: ASTC 6x6 (Android)
- Mip Maps: Disabled for 2D
- Compression: High quality

### 3. Draw Call Batching

**Static Batching**:
- Background elements
- Peg layouts (mark static)
- UI backgrounds

**Dynamic Batching**:
- Balls (same material)
- Particles (share materials)
- UI elements

**SRP Batcher**:
- Enabled in URP asset
- All shaders compatible with SRP batcher
- Material property blocks avoided

### 4. Physics Optimization

```csharp
// Physics Settings
Fixed Timestep: 0.02 (50 Hz)
Maximum Allowed Timestep: 0.1
Default Solver Iterations: 6
Default Solver Velocity Iterations: 1
Reuse Collision Callbacks: true
Auto Sync Transforms: false (manual control)

// Collision Matrix
// Only enable necessary layer collisions
```

### 5. Memory Management

**Texture Settings**:
- Use ASTC compression on Android
- Max size based on usage (UI: 1024, Gameplay: 2048)
- Mipmap only for 3D or scaled sprites

**Audio Settings**:
- Music: Streaming, Compressed Vorbis
- Long SFX: Compressed in Memory
- Short SFX: Decompress on Load
- Sample Rate: 22050 Hz (mobile-optimized)

**Garbage Collection**:
```csharp
// Avoid allocations in hot paths
// Cache references
private Transform _transform;
void Awake() => _transform = transform;

// Use object pools instead of Instantiate/Destroy
// Use StringBuilder for string operations
// Avoid LINQ in Update/FixedUpdate
```

### 6. Level Loading Optimization

**Async Loading**:
```csharp
public async Task LoadLevelAsync(int levelIndex)
{
    // Show loading screen
    UIManager.Instance.ShowLoadingScreen();

    // Load level data
    var levelData = await Resources.LoadAsync<LevelData>($"Levels/Level_{levelIndex}");

    // Yield frame to prevent hitching
    await Task.Yield();

    // Spawn pegs in chunks
    await SpawnPegsAsync(levelData.pegLayout);

    // Hide loading screen
    UIManager.Instance.HideLoadingScreen();
}

private async Task SpawnPegsAsync(PegLayout layout)
{
    const int pegsPerFrame = 10;
    for (int i = 0; i < layout.pegs.Length; i += pegsPerFrame)
    {
        int end = Mathf.Min(i + pegsPerFrame, layout.pegs.Length);
        for (int j = i; j < end; j++)
        {
            SpawnPeg(layout.pegs[j]);
        }
        await Task.Yield();
    }
}
```

### 7. Mobile-Specific Optimizations

**Unity Adaptive Performance**:
```csharp
public class AdaptivePerformanceManager : MonoBehaviour
{
    void Start()
    {
        if (Holder.Instance != null)
        {
            var ap = Holder.Instance;
            ap.Active = true;

            // Configure scalers
            var scalers = ap.Scalers;
            scalers.Add(new AdaptiveFramerate());
            scalers.Add(new AdaptiveResolution());
            scalers.Add(new AdaptiveViewDistance());
        }
    }
}
```

**Battery Optimization**:
- Target 30 FPS for main game (configurable)
- Reduce to 15 FPS in menus
- Pause physics when backgrounded
- Reduce particle effects on low battery

**Thermal Management**:
- Monitor temperature via Adaptive Performance
- Reduce quality settings when hot
- Decrease frame rate before throttling occurs

---

## Third-Party Integration

### 1. Google Play Games Services

**Initialization**:
```csharp
public class GPGSManager : MonoBehaviour
{
    void Start()
    {
        PlayGamesPlatform.Activate();
        SignIn();
    }

    void SignIn()
    {
        PlayGamesPlatform.Instance.Authenticate(ProcessAuthentication);
    }

    internal void ProcessAuthentication(SignInStatus status)
    {
        if (status == SignInStatus.Success)
        {
            Debug.Log("Signed in to GPGS");
            LoadCloudSave();
        }
    }
}
```

**Leaderboards**:
```csharp
public void SubmitScore(int score)
{
    if (PlayGamesPlatform.Instance.localUser.authenticated)
    {
        PlayGamesPlatform.Instance.ReportScore(
            score,
            GPGSIds.leaderboard_global_high_score,
            (bool success) => {
                Debug.Log($"Score submission: {success}");
            }
        );
    }
}

public void ShowLeaderboard()
{
    PlayGamesPlatform.Instance.ShowLeaderboardUI(GPGSIds.leaderboard_global_high_score);
}
```

**Achievements**:
```csharp
public void UnlockAchievement(string achievementId)
{
    PlayGamesPlatform.Instance.ReportProgress(
        achievementId,
        100.0,
        (bool success) => {
            Debug.Log($"Achievement unlock: {success}");
        }
    );
}
```

### 2. Unity Ads

**Initialization**:
```csharp
public class AdsManager : MonoBehaviour, IUnityAdsInitializationListener
{
    [SerializeField] string androidGameId = "YOUR_GAME_ID";
    [SerializeField] bool testMode = true;

    void Awake()
    {
        Advertisement.Initialize(androidGameId, testMode, this);
    }

    public void OnInitializationComplete()
    {
        Debug.Log("Unity Ads initialized");
    }

    public void OnInitializationFailed(UnityAdsInitializationError error, string message)
    {
        Debug.LogError($"Unity Ads init failed: {error} - {message}");
    }
}
```

**Rewarded Video**:
```csharp
public class RewardedAdsButton : MonoBehaviour, IUnityAdsLoadListener, IUnityAdsShowListener
{
    [SerializeField] string adUnitId = "Rewarded_Android";

    public void LoadAd()
    {
        Advertisement.Load(adUnitId, this);
    }

    public void ShowAd()
    {
        Advertisement.Show(adUnitId, this);
    }

    public void OnUnityAdsShowComplete(string adUnitId, UnityAdsShowCompletionState showCompletionState)
    {
        if (showCompletionState == UnityAdsShowCompletionState.COMPLETED)
        {
            // Grant reward
            RewardPlayer();
        }
    }

    void RewardPlayer()
    {
        // Grant +5 balls, 2x rewards, etc.
    }
}
```

### 3. Unity IAP

**Setup**:
```csharp
public class IAPManager : MonoBehaviour, IStoreListener
{
    private IStoreController storeController;
    private IExtensionProvider extensionProvider;

    void Start()
    {
        InitializePurchasing();
    }

    void InitializePurchasing()
    {
        var builder = ConfigurationBuilder.Instance(StandardPurchasingModule.Instance());

        // Add products
        builder.AddProduct("starter_pack", ProductType.Consumable);
        builder.AddProduct("gem_pack_small", ProductType.Consumable);
        builder.AddProduct("remove_ads", ProductType.NonConsumable);
        builder.AddProduct("battle_pass", ProductType.Subscription);

        UnityPurchasing.Initialize(this, builder);
    }

    public void BuyProduct(string productId)
    {
        if (storeController != null)
        {
            Product product = storeController.products.WithID(productId);
            if (product != null && product.availableToPurchase)
            {
                storeController.InitiatePurchase(product);
            }
        }
    }

    public PurchaseProcessingResult ProcessPurchase(PurchaseEventArgs args)
    {
        // Handle purchase
        if (args.purchasedProduct.definition.id == "gem_pack_small")
        {
            SaveManager.Instance.AddGems(500);
        }

        return PurchaseProcessingResult.Complete;
    }
}
```

### 4. Firebase Analytics

**Initialization**:
```csharp
public class AnalyticsManager : MonoBehaviour
{
    void Start()
    {
        Firebase.FirebaseApp.CheckAndFixDependenciesAsync().ContinueWith(task =>
        {
            Firebase.Analytics.FirebaseAnalytics.SetAnalyticsCollectionEnabled(true);
        });
    }

    public void LogLevelStart(int levelNumber)
    {
        Firebase.Analytics.FirebaseAnalytics.LogEvent("level_start", "level_number", levelNumber);
    }

    public void LogLevelComplete(int levelNumber, int stars, int score)
    {
        Parameter[] parameters = {
            new Parameter("level_number", levelNumber),
            new Parameter("stars", stars),
            new Parameter("score", score)
        };
        Firebase.Analytics.FirebaseAnalytics.LogEvent("level_complete", parameters);
    }

    public void LogPurchase(string itemId, double price, string currency)
    {
        Firebase.Analytics.FirebaseAnalytics.LogEvent(
            Firebase.Analytics.FirebaseAnalytics.EventPurchase,
            new Parameter[] {
                new Parameter(Firebase.Analytics.FirebaseAnalytics.ParameterItemId, itemId),
                new Parameter(Firebase.Analytics.FirebaseAnalytics.ParameterValue, price),
                new Parameter(Firebase.Analytics.FirebaseAnalytics.ParameterCurrency, currency)
            }
        );
    }
}
```

### 5. Firebase Cloud Messaging (Push Notifications)

**Setup**:
```csharp
public class NotificationManager : MonoBehaviour
{
    void Start()
    {
        Firebase.Messaging.FirebaseMessaging.TokenReceived += OnTokenReceived;
        Firebase.Messaging.FirebaseMessaging.MessageReceived += OnMessageReceived;
    }

    void OnTokenReceived(object sender, Firebase.Messaging.TokenReceivedEventArgs token)
    {
        Debug.Log("FCM Token: " + token.Token);
        // Send token to your server
    }

    void OnMessageReceived(object sender, Firebase.Messaging.MessageReceivedEventArgs e)
    {
        Debug.Log("Message received from: " + e.Message.From);
        // Handle notification
    }

    public void ScheduleLocalNotification(string title, string body, int delayHours)
    {
        // Use Unity Mobile Notifications package
        var notification = new AndroidNotification();
        notification.Title = title;
        notification.Text = body;
        notification.FireTime = System.DateTime.Now.AddHours(delayHours);

        AndroidNotificationCenter.SendNotification(notification, "default_channel");
    }
}
```

---

## Build & Deployment

### 1. Build Configuration

**Build Settings**:
```
Platform: Android
Texture Compression: ASTC
Build App Bundle (Google Play): Enabled
Export Project: Disabled

Development Build: Disabled (Release)
Script Debugging: Disabled
Scripts Only Build: Disabled
Compression Method: LZ4
```

**Player Settings**:
```
Company Name: [Your Studio]
Product Name: Pachinko Champions
Package Name: com.yourstudio.pachinko
Version: 1.0.0
Bundle Version Code: 1

Minimum API Level: 24 (Android 7.0)
Target API Level: 33 (Android 13)

Scripting Backend: IL2CPP
API Compatibility Level: .NET Standard 2.1
Target Architectures: ARMv7 ✓  ARM64 ✓
```

**Graphics Settings**:
```
Graphics API: OpenGLES3, Vulkan
Multithreaded Rendering: Enabled
Static Batching: Enabled
Dynamic Batching: Enabled
GPU Skinning: Disabled (2D game)
```

### 2. Build Pipeline

**Automated Build Script**:
```csharp
public class BuildScript
{
    [MenuItem("Build/Android Release")]
    public static void BuildAndroid()
    {
        // Set version from git tag
        PlayerSettings.bundleVersion = GetVersionFromGit();
        PlayerSettings.Android.bundleVersionCode = GetBuildNumberFromGit();

        // Build player
        BuildPlayerOptions buildPlayerOptions = new BuildPlayerOptions();
        buildPlayerOptions.scenes = GetScenePaths();
        buildPlayerOptions.locationPathName = "Builds/Android/PachinkoChampions.aab";
        buildPlayerOptions.target = BuildTarget.Android;
        buildPlayerOptions.options = BuildOptions.None;

        BuildPipeline.BuildPlayer(buildPlayerOptions);
    }
}
```

### 3. Continuous Integration

**GitHub Actions Workflow** (`.github/workflows/build.yml`):
```yaml
name: Build Android

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v2

    - uses: game-ci/unity-builder@v2
      with:
        targetPlatform: Android
        unityVersion: 2022.3.x
        buildMethod: BuildScript.BuildAndroid

    - uses: actions/upload-artifact@v2
      with:
        name: Build
        path: Builds/Android
```

### 4. Release Process

**Pre-Release Checklist**:
- [ ] All tests passing
- [ ] Performance targets met (60 FPS)
- [ ] No memory leaks
- [ ] Analytics integrated
- [ ] Ads tested
- [ ] IAP tested
- [ ] Cloud save tested
- [ ] ASO assets ready (screenshots, description)
- [ ] Privacy policy updated
- [ ] Terms of service updated

**Staged Rollout**:
1. Internal testing (1 week)
2. Closed beta (50 testers, 1 week)
3. Open beta (500 testers, 2 weeks)
4. Soft launch (select countries, 1 month)
5. Full release (gradual rollout 10% → 50% → 100%)

### 5. Post-Release Monitoring

**Key Metrics**:
- Crash-free rate (target: >99%)
- ANR rate (target: <0.5%)
- Average FPS (target: >55)
- Session length (target: >5 min)
- D1/D7/D30 retention
- ARPDAU

**Tools**:
- Google Play Console (vitals, reviews)
- Firebase Crashlytics (crash reports)
- Firebase Analytics (user behavior)
- Unity Analytics (game-specific metrics)

---

## Appendices

### A. Folder Structure

```
Assets/
├── _Project/
│   ├── Scenes/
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
│   ├── Data/
│   ├── Art/
│   │   ├── Sprites/
│   │   ├── UI/
│   │   ├── VFX/
│   │   └── Animations/
│   ├── Audio/
│   │   ├── Music/
│   │   ├── SFX/
│   │   └── Ambience/
│   └── Resources/
├── Plugins/
├── Settings/
└── StreamingAssets/
```

### B. Naming Conventions

**Scripts**:
- PascalCase for classes: `BallController`
- camelCase for private fields: `currentScore`
- PascalCase for public properties: `CurrentScore`
- UPPER_CASE for constants: `MAX_COMBO_MULTIPLIER`

**Assets**:
- snake_case for files: `peg_blue.png`
- Prefixes for types: `pfb_ball`, `spr_peg_orange`
- Suffixes for variants: `button_play_normal`, `button_play_pressed`

### C. Code Standards

**Best Practices**:
- Single Responsibility Principle
- Dependency Injection where appropriate
- Avoid MonoBehaviour for pure logic classes
- Use async/await for async operations
- Comprehensive XML documentation
- Unit tests for critical systems

**Performance**:
- Cache component references in Awake()
- Avoid GetComponent() in Update()
- Use object pooling for frequent instantiation
- Minimize allocations in hot paths
- Profile regularly

---

**Document Version**: 1.0
**Last Updated**: November 19, 2025
**Status**: Complete - Ready for Implementation

**Next Steps**:
1. Set up Unity project with this architecture
2. Implement core managers
3. Create base classes and interfaces
4. Begin physics prototype
