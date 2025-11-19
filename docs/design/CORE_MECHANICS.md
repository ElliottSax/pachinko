# Core Mechanics Specification

**Project**: Pachinko Champions
**Version**: 1.0
**Last Updated**: November 19, 2025

---

## Table of Contents

1. [Ball Physics System](#ball-physics-system)
2. [Peg System](#peg-system)
3. [Trajectory Prediction](#trajectory-prediction)
4. [Scoring & Combo System](#scoring--combo-system)
5. [Power-Up System](#power-up-system)
6. [Level System](#level-system)
7. [Input System](#input-system)
8. [Camera & Screen Effects](#camera--screen-effects)

---

## Ball Physics System

### Overview
The ball is the primary interactive object. It must feel satisfying to launch and watch as it bounces through the level.

### Component Structure

```csharp
using UnityEngine;

[RequireComponent(typeof(Rigidbody2D))]
[RequireComponent(typeof(CircleCollider2D))]
public class BallController : MonoBehaviour
{
    [Header("Physics Settings")]
    [SerializeField] private float launchForceMultiplier = 20f;
    [SerializeField] private float maxVelocity = 50f;
    [SerializeField] private float rotationSpeed = 360f;

    [Header("References")]
    private Rigidbody2D rb;
    private CircleCollider2D col;
    private TrailRenderer trail;

    [Header("State")]
    private BallState currentState;
    private int pegsHitThisShot;
    private Vector2 currentVelocity;

    public enum BallState
    {
        Idle,       // Not launched yet
        Aiming,     // Player is aiming
        Flying,     // Ball is in motion
        Landed      // Ball has finished
    }

    private void Awake()
    {
        rb = GetComponent<Rigidbody2D>();
        col = GetComponent<CircleCollider2D>();
        trail = GetComponent<TrailRenderer>();

        // Configure rigidbody
        rb.gravityScale = 1f;
        rb.collisionDetectionMode = CollisionDetectionMode2D.Continuous;
        rb.interpolation = RigidbodyInterpolation2D.Interpolate;

        currentState = BallState.Idle;
    }

    public void Launch(Vector2 direction, float power)
    {
        if (currentState != BallState.Idle) return;

        // Apply launch force
        Vector2 force = direction.normalized * power * launchForceMultiplier;
        rb.AddForce(force, ForceMode2D.Impulse);

        // Change state
        currentState = BallState.Flying;
        pegsHitThisShot = 0;

        // Enable trail
        if (trail != null)
            trail.emitting = true;

        // Notify game manager
        EventBus.OnBallLaunched?.Invoke(this);

        AudioManager.Instance.PlaySFX("BallLaunch");
    }

    private void FixedUpdate()
    {
        if (currentState != BallState.Flying) return;

        // Clamp velocity
        if (rb.velocity.magnitude > maxVelocity)
        {
            rb.velocity = rb.velocity.normalized * maxVelocity;
        }

        // Rotate based on velocity
        float rotationAmount = rb.velocity.x * rotationSpeed * Time.fixedDeltaTime;
        transform.Rotate(0, 0, -rotationAmount);

        // Store current velocity for access
        currentVelocity = rb.velocity;

        // Check if ball has fallen below screen
        if (transform.position.y < -10f)
        {
            OnBallFinished();
        }
    }

    private void OnCollisionEnter2D(Collision2D collision)
    {
        if (currentState != BallState.Flying) return;

        // Handle peg collision
        if (collision.gameObject.TryGetComponent<PegController>(out var peg))
        {
            HandlePegHit(peg, collision);
        }

        // Play collision sound (pitched based on velocity)
        float pitch = Mathf.Lerp(0.8f, 1.2f, rb.velocity.magnitude / maxVelocity);
        AudioManager.Instance.PlaySFX("BallBounce", pitch);

        // Small screen shake on hard impacts
        if (rb.velocity.magnitude > 20f)
        {
            CameraEffects.Instance.Shake(0.1f, 0.1f);
        }
    }

    private void HandlePegHit(PegController peg, Collision2D collision)
    {
        // Notify peg it was hit
        peg.OnHit(this);

        // Track pegs hit this shot
        pegsHitThisShot++;

        // Notify scoring system
        EventBus.OnPegHit?.Invoke(peg.PegType, pegsHitThisShot);

        // Visual feedback
        VFXManager.Instance.PlayHitEffect(
            collision.contacts[0].point,
            peg.GetColor()
        );
    }

    private void OnBallFinished()
    {
        currentState = BallState.Landed;

        // Disable trail
        if (trail != null)
            trail.emitting = false;

        // Notify game manager
        EventBus.OnBallFinished?.Invoke(this);

        // Return to pool or destroy
        Destroy(gameObject, 0.5f);
    }

    public Vector2 GetVelocity() => currentVelocity;
    public BallState GetState() => currentState;
    public int GetPegsHit() => pegsHitThisShot;
}
```

### Physics Materials

**Ball Physics Material**:
```
Name: BallMaterial
Friction: 0.1
Bounciness: 0.7
```

**Peg Physics Material**:
```
Name: PegMaterial
Friction: 0
Bounciness: 0.6
```

### Configuration (ScriptableObject)

```csharp
using UnityEngine;

[CreateAssetMenu(fileName = "BallConfig", menuName = "Pachinko/Ball Configuration")]
public class BallConfig : ScriptableObject
{
    [Header("Physics")]
    public float launchForceMultiplier = 20f;
    public float maxVelocity = 50f;
    public float gravityScale = 1f;
    public float rotationSpeed = 360f;

    [Header("Visual")]
    public Sprite ballSprite;
    public Color ballColor = Color.white;
    public Gradient trailGradient;
    public float trailTime = 0.5f;

    [Header("Audio")]
    public AudioClip launchSound;
    public AudioClip bounceSound;
    public float bouncePitchMin = 0.8f;
    public float bouncePitchMax = 1.2f;
}
```

---

## Peg System

### Peg Types

```csharp
public enum PegType
{
    Blue,       // Standard peg (100 points)
    Orange,     // Objective peg (500 points) - must clear all
    Green,      // Power-up activator (300 points)
    Purple,     // Bonus peg (1000 points)
    Steel,      // Obstacle peg (cannot be destroyed)
    Explosive   // Chain reaction trigger
}
```

### Peg Controller

```csharp
using UnityEngine;

[RequireComponent(typeof(CircleCollider2D))]
public class PegController : MonoBehaviour
{
    [Header("Configuration")]
    [SerializeField] private PegType pegType;
    [SerializeField] private int basePoints = 100;
    [SerializeField] private bool canBeDestroyed = true;

    [Header("Visual")]
    [SerializeField] private SpriteRenderer spriteRenderer;
    [SerializeField] private ParticleSystem hitEffect;

    [Header("Runtime")]
    private bool isHit = false;
    private Animator animator;

    private static readonly Color[] PegColors = new Color[]
    {
        new Color(0.2f, 0.6f, 1f),    // Blue
        new Color(1f, 0.5f, 0.1f),    // Orange
        new Color(0.2f, 0.9f, 0.4f),  // Green
        new Color(0.6f, 0.2f, 0.9f),  // Purple
        new Color(0.6f, 0.6f, 0.6f),  // Steel
        new Color(1f, 0.2f, 0.2f)     // Explosive
    };

    private void Awake()
    {
        animator = GetComponent<Animator>();

        if (spriteRenderer == null)
            spriteRenderer = GetComponent<SpriteRenderer>();

        // Set color based on type
        spriteRenderer.color = GetColorForType(pegType);
    }

    public void Initialize(PegType type, Vector2 position)
    {
        pegType = type;
        transform.position = position;

        // Set points based on type
        basePoints = type switch
        {
            PegType.Blue => 100,
            PegType.Orange => 500,
            PegType.Green => 300,
            PegType.Purple => 1000,
            PegType.Steel => 0,
            PegType.Explosive => 200,
            _ => 100
        };

        canBeDestroyed = type != PegType.Steel;
        isHit = false;

        gameObject.SetActive(true);
    }

    public void OnHit(BallController ball)
    {
        if (isHit && canBeDestroyed) return;

        isHit = true;

        // Play hit animation
        if (animator != null)
            animator.SetTrigger("Hit");

        // Play hit effect
        if (hitEffect != null)
            hitEffect.Play();

        // Sound effect
        AudioManager.Instance.PlaySFX($"PegHit{pegType}");

        // Handle specific peg type behavior
        HandlePegTypeEffect(ball);

        // Destroy if can be destroyed
        if (canBeDestroyed)
        {
            StartCoroutine(DestroyPegAfterDelay(0.2f));
        }
    }

    private void HandlePegTypeEffect(BallController ball)
    {
        switch (pegType)
        {
            case PegType.Green:
                // Activate power-up
                PowerUpManager.Instance.ActivatePowerUp(ball);
                break;

            case PegType.Orange:
                // Track orange peg cleared
                LevelManager.Instance.OnOrangePegCleared();
                break;

            case PegType.Explosive:
                // Trigger explosion
                ExplodeNearbyPegs(3f);
                break;
        }
    }

    private void ExplodeNearbyPegs(float radius)
    {
        Collider2D[] nearbyColliders = Physics2D.OverlapCircleAll(
            transform.position,
            radius,
            LayerMask.GetMask("Peg")
        );

        foreach (var col in nearbyColliders)
        {
            if (col.TryGetComponent<PegController>(out var peg) && peg != this)
            {
                peg.OnHit(null);
            }
        }

        // Visual explosion effect
        VFXManager.Instance.PlayExplosion(transform.position, radius);
    }

    private System.Collections.IEnumerator DestroyPegAfterDelay(float delay)
    {
        yield return new WaitForSeconds(delay);

        // Fancy dissolve effect
        StartCoroutine(DissolveEffect());

        yield return new WaitForSeconds(0.3f);

        // Return to pool or destroy
        PoolManager.Instance.ReturnToPool("Peg", gameObject);
    }

    private System.Collections.IEnumerator DissolveEffect()
    {
        float elapsed = 0f;
        float duration = 0.3f;
        Color startColor = spriteRenderer.color;

        while (elapsed < duration)
        {
            elapsed += Time.deltaTime;
            float alpha = Mathf.Lerp(1f, 0f, elapsed / duration);
            spriteRenderer.color = new Color(startColor.r, startColor.g, startColor.b, alpha);

            float scale = Mathf.Lerp(1f, 1.2f, elapsed / duration);
            transform.localScale = Vector3.one * scale;

            yield return null;
        }
    }

    public PegType PegType => pegType;
    public int BasePoints => basePoints;
    public Color GetColor() => GetColorForType(pegType);

    private Color GetColorForType(PegType type) => PegColors[(int)type];
}
```

---

## Trajectory Prediction

### Trajectory Predictor

```csharp
using UnityEngine;
using System.Collections.Generic;

public class TrajectoryPredictor : MonoBehaviour
{
    [Header("Prediction Settings")]
    [SerializeField] private int maxSteps = 100;
    [SerializeField] private float timeStep = 0.05f;
    [SerializeField] private int maxBounces = 3;
    [SerializeField] private LayerMask collisionMask;

    [Header("Visualization")]
    [SerializeField] private LineRenderer lineRenderer;
    [SerializeField] private Color trajectoryColor = Color.white;
    [SerializeField] private float lineWidth = 0.1f;

    private Vector2[] predictionPoints;

    private void Awake()
    {
        predictionPoints = new Vector2[maxSteps];

        if (lineRenderer == null)
            lineRenderer = GetComponent<LineRenderer>();

        ConfigureLineRenderer();
    }

    private void ConfigureLineRenderer()
    {
        lineRenderer.startWidth = lineWidth;
        lineRenderer.endWidth = lineWidth;
        lineRenderer.startColor = trajectoryColor;
        lineRenderer.endColor = new Color(trajectoryColor.r, trajectoryColor.g, trajectoryColor.b, 0.3f);
        lineRenderer.material = new Material(Shader.Find("Sprites/Default"));
        lineRenderer.sortingOrder = 10;
    }

    public void PredictTrajectory(Vector2 startPos, Vector2 velocity, float ballRadius)
    {
        List<Vector2> points = new List<Vector2>();
        Vector2 currentPos = startPos;
        Vector2 currentVel = velocity;
        int bounceCount = 0;

        for (int i = 0; i < maxSteps && bounceCount < maxBounces; i++)
        {
            // Apply gravity
            currentVel += Physics2D.gravity * timeStep;

            // Calculate next position
            Vector2 nextPos = currentPos + currentVel * timeStep;

            // Check for collision
            RaycastHit2D hit = Physics2D.CircleCast(
                currentPos,
                ballRadius,
                currentVel.normalized,
                currentVel.magnitude * timeStep,
                collisionMask
            );

            if (hit.collider != null)
            {
                // Add point at collision
                points.Add(hit.point);

                // Calculate bounce
                Vector2 reflectVel = Vector2.Reflect(currentVel, hit.normal);
                reflectVel *= 0.7f; // Bounce dampening (bounciness)

                currentPos = hit.point + hit.normal * (ballRadius + 0.01f);
                currentVel = reflectVel;
                bounceCount++;
            }
            else
            {
                points.Add(nextPos);
                currentPos = nextPos;
            }

            // Stop if ball goes off screen
            if (currentPos.y < -10f)
                break;
        }

        // Draw trajectory
        DrawTrajectory(points);
    }

    private void DrawTrajectory(List<Vector2> points)
    {
        lineRenderer.positionCount = points.Count;

        for (int i = 0; i < points.Count; i++)
        {
            lineRenderer.SetPosition(i, points[i]);
        }
    }

    public void HideTraj ectory()
    {
        lineRenderer.positionCount = 0;
    }

    public void SetMaxBounces(int bounces)
    {
        maxBounces = Mathf.Clamp(bounces, 1, 10);
    }
}
```

### Advanced Prediction (With Dotted Line)

```csharp
// Add to TrajectoryPredictor for dotted line effect
private void DrawDottedTrajectory(List<Vector2> points)
{
    List<Vector3> dottedPoints = new List<Vector3>();
    float dotSpacing = 0.2f;
    float dotLength = 0.1f;

    for (int i = 0; i < points.Count - 1; i++)
    {
        Vector2 start = points[i];
        Vector2 end = points[i + 1];
        float segmentLength = Vector2.Distance(start, end);
        Vector2 direction = (end - start).normalized;

        float traveled = 0f;
        bool drawDot = true;

        while (traveled < segmentLength)
        {
            if (drawDot)
            {
                dottedPoints.Add(start + direction * traveled);
                traveled += dotLength;
            }
            else
            {
                traveled += dotSpacing;
            }
            drawDot = !drawDot;
        }
    }

    lineRenderer.positionCount = dottedPoints.Count;
    lineRenderer.SetPositions(dottedPoints.ToArray());
}
```

---

## Scoring & Combo System

### Score Manager

```csharp
using UnityEngine;
using System;

public class ScoreManager : MonoBehaviour
{
    [Header("Scoring")]
    private int currentScore = 0;
    private int currentCombo = 0;
    private int pegsHitThisShot = 0;
    private int highScore = 0;

    [Header("Free Ball Thresholds")]
    private readonly int[] freeBallThresholds = { 25000, 75000, 150000 };
    private int nextFreeBallIndex = 0;

    [Header("Combo Multipliers")]
    private readonly int[] comboThresholds = { 5, 10, 15, 20 };
    private readonly int[] comboMultipliers = { 2, 3, 5, 10 };

    public static event Action<int> OnScoreChanged;
    public static event Action<int> OnComboChanged;
    public static event Action OnFreeBallEarned;

    private void OnEnable()
    {
        EventBus.OnPegHit += HandlePegHit;
        EventBus.OnBallFinished += OnShotFinished;
    }

    private void OnDisable()
    {
        EventBus.OnPegHit -= HandlePegHit;
        EventBus.OnBallFinished -= OnShotFinished;
    }

    private void HandlePegHit(PegType pegType, int pegsHitCount)
    {
        pegsHitThisShot = pegsHitCount;

        // Calculate base points
        int basePoints = GetBasePoints(pegType);

        // Calculate multiplier
        int multiplier = CalculateMultiplier(pegsHitCount);

        // Apply score
        int pointsEarned = basePoints * multiplier;
        AddScore(pointsEarned);

        // Update combo
        UpdateCombo(pegsHitCount);

        // Visual feedback
        ShowScorePopup(pointsEarned, multiplier);
    }

    private int GetBasePoints(PegType pegType)
    {
        return pegType switch
        {
            PegType.Blue => 100,
            PegType.Orange => 500,
            PegType.Green => 300,
            PegType.Purple => 1000,
            PegType.Explosive => 200,
            _ => 0
        };
    }

    private int CalculateMultiplier(int pegsHit)
    {
        for (int i = comboThresholds.Length - 1; i >= 0; i--)
        {
            if (pegsHit >= comboThresholds[i])
                return comboMultipliers[i];
        }
        return 1;
    }

    private void UpdateCombo(int pegsHit)
    {
        currentCombo = pegsHit;
        OnComboChanged?.Invoke(currentCombo);

        // Visual/audio feedback for combo
        if (currentCombo >= 20)
        {
            VFXManager.Instance.PlayComboEffect(ComboLevel.Massive);
            AudioManager.Instance.PlaySFX("ComboMassive");
        }
        else if (currentCombo >= 15)
        {
            VFXManager.Instance.PlayComboEffect(ComboLevel.Huge);
            AudioManager.Instance.PlaySFX("ComboHuge");
        }
        else if (currentCombo >= 10)
        {
            VFXManager.Instance.PlayComboEffect(ComboLevel.Great);
            AudioManager.Instance.PlaySFX("ComboGreat");
        }
        else if (currentCombo >= 5)
        {
            VFXManager.Instance.PlayComboEffect(ComboLevel.Good);
            AudioManager.Instance.PlaySFX("ComboGood");
        }
    }

    private void AddScore(int points)
    {
        currentScore += points;
        OnScoreChanged?.Invoke(currentScore);

        // Check for free ball
        CheckFreeBallThreshold();

        // Update high score
        if (currentScore > highScore)
        {
            highScore = currentScore;
            SaveManager.Instance.SaveHighScore(highScore);
        }
    }

    private void CheckFreeBallThreshold()
    {
        if (nextFreeBallIndex >= freeBallThresholds.Length)
            return;

        if (currentScore >= freeBallThresholds[nextFreeBallIndex])
        {
            // Grant free ball
            LevelManager.Instance.AddBall();
            OnFreeBallEarned?.Invoke();

            // Visual/audio celebration
            UIManager.Instance.ShowFreeBallNotification();
            AudioManager.Instance.PlaySFX("FreeBall");

            nextFreeBallIndex++;
        }
    }

    private void OnShotFinished(BallController ball)
    {
        // Reset per-shot tracking
        pegsHitThisShot = 0;
        currentCombo = 0;
        OnComboChanged?.Invoke(0);
    }

    private void ShowScorePopup(int points, int multiplier)
    {
        string text = multiplier > 1 ? $"+{points}\nx{multiplier}" : $"+{points}";
        UIManager.Instance.ShowScorePopup(text, Camera.main.ScreenToWorldPoint(Input.mousePosition));
    }

    public int GetCurrentScore() => currentScore;
    public int GetHighScore() => highScore;
    public int GetCurrentCombo() => currentCombo;

    public void ResetScore()
    {
        currentScore = 0;
        currentCombo = 0;
        pegsHitThisShot = 0;
        nextFreeBallIndex = 0;
        OnScoreChanged?.Invoke(0);
        OnComboChanged?.Invoke(0);
    }
}

public enum ComboLevel
{
    Good,   // 5-9 pegs
    Great,  // 10-14 pegs
    Huge,   // 15-19 pegs
    Massive // 20+ pegs
}
```

---

## Power-Up System

### Power-Up Data Structure

```csharp
using UnityEngine;

[CreateAssetMenu(fileName = "PowerUp", menuName = "Pachinko/Power-Up")]
public class PowerUpData : ScriptableObject
{
    public string powerUpName;
    public PowerUpType type;
    public Sprite icon;
    public string description;

    [Header("Gameplay")]
    public float duration = 5f;
    public int cooldownShots = 1;
    public bool canUseMultipleTimes = true;

    [Header("VFX")]
    public ParticleSystem activationEffect;
    public Color powerUpColor = Color.white;

    [Header("Audio")]
    public AudioClip activationSound;
}

public enum PowerUpType
{
    MultiBall,
    Fireball,
    ZenBall,
    SpaceBlast,
    SpookyBall,
    FlowerPower,
    PyramidPower,
    Flippers,
    MagicHat,
    ChainLightning
}
```

### Power-Up Manager

```csharp
using UnityEngine;
using System.Collections;

public class PowerUpManager : MonoBehaviour
{
    public static PowerUpManager Instance { get; private set; }

    [Header("Configuration")]
    [SerializeField] private PowerUpData[] allPowerUps;

    [Header("Runtime")]
    private PowerUpData selectedPowerUp;
    private bool isPowerUpReady = true;
    private int cooldownRemaining = 0;

    private void Awake()
    {
        if (Instance == null)
        {
            Instance = this;
        }
        else
        {
            Destroy(gameObject);
        }
    }

    public void SelectPowerUp(PowerUpType type)
    {
        selectedPowerUp = GetPowerUpData(type);
        UIManager.Instance.UpdateSelectedPowerUp(selectedPowerUp);
    }

    public void ActivatePowerUp(BallController ball)
    {
        if (!isPowerUpReady || selectedPowerUp == null)
        {
            Debug.Log("Power-up not ready or not selected");
            return;
        }

        Debug.Log($"Activating power-up: {selectedPowerUp.powerUpName}");

        // Visual/audio feedback
        VFXManager.Instance.PlayPowerUpEffect(selectedPowerUp.activationEffect, ball.transform.position);
        AudioManager.Instance.PlaySFX(selectedPowerUp.activationSound);

        // Apply power-up effect
        switch (selectedPowerUp.type)
        {
            case PowerUpType.MultiBall:
                ApplyMultiBall(ball);
                break;
            case PowerUpType.Fireball:
                ApplyFireball(ball);
                break;
            case PowerUpType.ZenBall:
                ApplyZenBall(ball);
                break;
            case PowerUpType.SpaceBlast:
                ApplySpaceBlast(ball);
                break;
            case PowerUpType.SpookyBall:
                ApplySpookyBall(ball);
                break;
            // Add other power-ups...
        }

        // Start cooldown
        isPowerUpReady = false;
        cooldownRemaining = selectedPowerUp.cooldownShots;
        UIManager.Instance.UpdatePowerUpCooldown(cooldownRemaining);
    }

    private void ApplyMultiBall(BallController originalBall)
    {
        Vector2 originalVelocity = originalBall.GetVelocity();

        // Create 2 additional balls
        for (int i = 0; i < 2; i++)
        {
            GameObject ballObj = PoolManager.Instance.GetFromPool("Ball", originalBall.transform.position, Quaternion.identity);
            BallController newBall = ballObj.GetComponent<BallController>();

            // Apply velocity with slight variation
            Vector2 variation = Random.insideUnitCircle * 2f;
            Vector2 newVelocity = originalVelocity + variation;

            ballObj.GetComponent<Rigidbody2D>().velocity = newVelocity;
        }
    }

    private void ApplyFireball(BallController ball)
    {
        // Add Fireball component that destroys pegs without bouncing
        ball.gameObject.AddComponent<FireballEffect>().Initialize(selectedPowerUp.duration);
    }

    private void ApplyZenBall(BallController ball)
    {
        // Slow motion effect
        StartCoroutine(SlowMotionEffect(selectedPowerUp.duration));

        // Enhance trajectory prediction
        TrajectoryPredictor predictor = FindObjectOfType<TrajectoryPredictor>();
        if (predictor != null)
            predictor.SetMaxBounces(10);
    }

    private void ApplySpaceBlast(BallController ball)
    {
        // Explode 5 random pegs when ball lands
        ball.gameObject.AddComponent<SpaceBlastEffect>().Initialize(5);
    }

    private void ApplySpookyBall(BallController ball)
    {
        // Add respawn component
        ball.gameObject.AddComponent<SpookyBallEffect>().Initialize(3); // 3 respawns
    }

    private IEnumerator SlowMotionEffect(float duration)
    {
        Time.timeScale = 0.5f;
        yield return new WaitForSecondsRealtime(duration);
        Time.timeScale = 1f;
    }

    public void OnBallFinished()
    {
        // Decrement cooldown
        if (cooldownRemaining > 0)
        {
            cooldownRemaining--;

            if (cooldownRemaining == 0)
            {
                isPowerUpReady = true;
                UIManager.Instance.UpdatePowerUpReady();
            }
            else
            {
                UIManager.Instance.UpdatePowerUpCooldown(cooldownRemaining);
            }
        }
    }

    private PowerUpData GetPowerUpData(PowerUpType type)
    {
        foreach (var powerUp in allPowerUps)
        {
            if (powerUp.type == type)
                return powerUp;
        }
        return null;
    }
}
```

### Power-Up Effect Components

```csharp
// Fireball Effect
public class FireballEffect : MonoBehaviour
{
    private float duration;
    private float elapsed = 0f;
    private TrailRenderer trail;

    public void Initialize(float dur)
    {
        duration = dur;
        trail = gameObject.AddComponent<TrailRenderer>();
        trail.startColor = Color.red;
        trail.endColor = new Color(1f, 0.5f, 0f, 0f);
        trail.time = 0.5f;
        trail.startWidth = 0.5f;
        trail.endWidth = 0.1f;
    }

    private void Update()
    {
        elapsed += Time.deltaTime;
        if (elapsed >= duration)
        {
            Destroy(this);
            if (trail != null) Destroy(trail);
        }
    }

    private void OnCollisionEnter2D(Collision2D collision)
    {
        if (collision.gameObject.TryGetComponent<PegController>(out var peg))
        {
            // Destroy peg without bouncing ball
            peg.OnHit(null);
            // Don't apply collision physics
            Physics2D.IgnoreCollision(GetComponent<Collider2D>(), collision.collider);
        }
    }
}

// Spooky Ball Effect
public class SpookyBallEffect : MonoBehaviour
{
    private int respawnsRemaining;
    private Vector2 spawnPosition;

    public void Initialize(int respawns)
    {
        respawnsRemaining = respawns;
        spawnPosition = transform.position;
    }

    private void Update()
    {
        // Check if ball fell off screen
        if (transform.position.y < -10f && respawnsRemaining > 0)
        {
            Respawn();
        }
    }

    private void Respawn()
    {
        respawnsRemaining--;
        transform.position = spawnPosition;

        // Visual/audio effect
        VFXManager.Instance.PlayGhostEffect(transform.position);
        AudioManager.Instance.PlaySFX("GhostRespawn");

        if (respawnsRemaining == 0)
        {
            Destroy(this);
        }
    }
}
```

---

## Input System

### Input Controller

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class InputController : MonoBehaviour
{
    [Header("Settings")]
    [SerializeField] private float maxDragDistance = 5f;
    [SerializeField] private float launchPowerMultiplier = 1f;

    [Header("References")]
    [SerializeField] private TrajectoryPredictor trajectoryPredictor;
    [SerializeField] private Transform ballSpawnPoint;

    [Header("State")]
    private bool isDragging = false;
    private Vector2 dragStartPos;
    private Vector2 dragCurrentPos;
    private BallController currentBall;

    private void Update()
    {
        HandleInput();
    }

    private void HandleInput()
    {
        // Mouse/Touch input
        bool isPressed = Mouse.current?.leftButton.isPressed ?? false;
        bool wasPressed = Mouse.current?.leftButton.wasPressedThisFrame ?? false;
        bool wasReleased = Mouse.current?.leftButton.wasReleasedThisFrame ?? false;

        // Touch support
        if (Touchscreen.current != null)
        {
            isPressed = Touchscreen.current.primaryTouch.press.isPressed;
            wasPressed = Touchscreen.current.primaryTouch.press.wasPressedThisFrame;
            wasReleased = Touchscreen.current.primaryTouch.press.wasReleasedThisFrame;
        }

        if (wasPressed)
        {
            StartDrag();
        }
        else if (isPressed && isDragging)
        {
            UpdateDrag();
        }
        else if (wasReleased && isDragging)
        {
            EndDrag();
        }
    }

    private void StartDrag()
    {
        if (!CanLaunchBall()) return;

        dragStartPos = GetInputPosition();
        isDragging = true;

        // Spawn ball at launch position
        SpawnBall();
    }

    private void UpdateDrag()
    {
        dragCurrentPos = GetInputPosition();

        // Calculate drag vector
        Vector2 dragVector = dragStartPos - dragCurrentPos;
        dragVector = Vector2.ClampMagnitude(dragVector, maxDragDistance);

        // Calculate launch direction and power
        Vector2 launchDirection = dragVector.normalized;
        float launchPower = dragVector.magnitude / maxDragDistance;

        // Show trajectory
        Vector2 launchVelocity = launchDirection * launchPower * launchPowerMultiplier * 20f;
        trajectoryPredictor.PredictTrajectory(ballSpawnPoint.position, launchVelocity, 0.25f);

        // Visual feedback for power
        UIManager.Instance.UpdateLaunchPower(launchPower);
    }

    private void EndDrag()
    {
        if (currentBall == null) return;

        // Calculate final launch parameters
        Vector2 dragVector = dragStartPos - dragCurrentPos;
        dragVector = Vector2.ClampMagnitude(dragVector, maxDragDistance);
        Vector2 launchDirection = dragVector.normalized;
        float launchPower = dragVector.magnitude / maxDragDistance;

        // Launch ball
        currentBall.Launch(launchDirection, launchPower);

        // Hide trajectory
        trajectoryPredictor.HideTrajectory();

        // Reset state
        isDragging = false;
        currentBall = null;

        // Notify game manager
        LevelManager.Instance.OnBallLaunched();
    }

    private void SpawnBall()
    {
        GameObject ballObj = PoolManager.Instance.GetFromPool("Ball", ballSpawnPoint.position, Quaternion.identity);
        currentBall = ballObj.GetComponent<BallController>();
    }

    private Vector2 GetInputPosition()
    {
        Vector2 screenPos = Mouse.current?.position.ReadValue() ?? Vector2.zero;

        if (Touchscreen.current != null)
        {
            screenPos = Touchscreen.current.primaryTouch.position.ReadValue();
        }

        return Camera.main.ScreenToWorldPoint(screenPos);
    }

    private bool CanLaunchBall()
    {
        return LevelManager.Instance.CanLaunchBall() && !isDragging;
    }
}
```

---

## Camera & Screen Effects

### Camera Shake

```csharp
using UnityEngine;
using System.Collections;

public class CameraShake : MonoBehaviour
{
    public static CameraShake Instance { get; private set; }

    private Vector3 originalPosition;
    private bool isShaking = false;

    private void Awake()
    {
        if (Instance == null)
        {
            Instance = this;
            originalPosition = transform.localPosition;
        }
        else
        {
            Destroy(gameObject);
        }
    }

    public void Shake(float intensity, float duration)
    {
        if (!isShaking)
        {
            StartCoroutine(ShakeCoroutine(intensity, duration));
        }
    }

    private IEnumerator ShakeCoroutine(float intensity, float duration)
    {
        isShaking = true;
        float elapsed = 0f;

        while (elapsed < duration)
        {
            float x = Random.Range(-1f, 1f) * intensity;
            float y = Random.Range(-1f, 1f) * intensity;

            transform.localPosition = originalPosition + new Vector3(x, y, 0f);

            elapsed += Time.deltaTime;
            yield return null;
        }

        transform.localPosition = originalPosition;
        isShaking = false;
    }
}
```

---

## Next Steps

1. **Implement these systems incrementally** following Phase 1 of the Implementation Plan
2. **Test each system individually** before integrating
3. **Tune parameters** using ScriptableObjects for easy iteration
4. **Add juice** (particles, sounds, screen shake) early for better feel
5. **Profile performance** regularly to maintain 60 FPS

---

**Document Version**: 1.0
**Last Updated**: November 19, 2025
**Status**: Ready for Implementation

These code examples provide a solid foundation for the core mechanics. Adjust and expand as needed based on playtesting feedback!
