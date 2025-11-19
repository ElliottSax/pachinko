# Week 1 Quick Start Guide

**Phase**: Prototype - Week 1
**Goal**: Project Setup & Basic Ball Physics
**Timeline**: 5-7 days
**Status**: Ready to Begin

---

## Week 1 Overview

By the end of Week 1, you will have:
- ✅ Unity project set up and configured
- ✅ Ball that falls with gravity
- ✅ Ball that bounces realistically
- ✅ Drag-to-launch mechanism
- ✅ Basic trajectory visualization
- ✅ Foundation for all future work

**Daily Schedule** (Recommended):
- **Day 1**: Unity setup, project configuration
- **Day 2**: Ball physics, gravity, bouncing
- **Day 3**: Launch mechanism, input handling
- **Day 4**: Trajectory prediction (basic)
- **Day 5**: Testing, tuning, polish
- **Weekend**: Buffer/extra polish

---

## Day 1: Unity Setup & Configuration

### Morning (2-3 hours)

**Task 1.1**: Install Unity & Create Project
- [ ] Follow [UNITY_SETUP.md](../technical/UNITY_SETUP.md) Steps 1-2
- [ ] Install Unity 2022.3 LTS with Android module
- [ ] Create new project with URP 2D template
- [ ] Name: "Pachinko Champions"

**Task 1.2**: Configure Project Settings
- [ ] Follow [UNITY_SETUP.md](../technical/UNITY_SETUP.md) Step 3
- [ ] Set Package Name: `com.[yourstudio].pachinko`
- [ ] Configure for Android (API 24+, Target 33+)
- [ ] Set Scripting Backend to IL2CPP
- [ ] Enable ARMv7 and ARM64

**Task 1.3**: Set Up Git
- [ ] Follow [UNITY_SETUP.md](../technical/UNITY_SETUP.md) Step 5
- [ ] Initialize Git repository
- [ ] Create .gitignore for Unity
- [ ] Make initial commit
- [ ] (Optional) Connect to GitHub

### Afternoon (2-3 hours)

**Task 1.4**: Create Folder Structure
- [ ] Follow [UNITY_SETUP.md](../technical/UNITY_SETUP.md) Step 6
- [ ] Create organized folder hierarchy under Assets/_Project/

**Task 1.5**: Configure Physics2D Settings
```
Edit > Project Settings > Physics 2D

Gravity: (0, -9.81)
Velocity Iterations: 8
Position Iterations: 3
Reuse Collision Callbacks: ✓
Auto Sync Transforms: ✗
```

**Task 1.6**: Create Layers and Tags
```
Layers:
- Layer 6: Ball
- Layer 7: Peg
- Layer 8: Wall

Tags:
- Ball
- Peg
```

**Task 1.7**: Test Android Build (Optional but Recommended)
- [ ] File > Build Settings > Android > Switch Platform
- [ ] Build > Test > Build APK
- [ ] Verify build completes without errors
- [ ] (Optional) Test on device

### End of Day 1 Checklist
- [ ] Unity project created and configured
- [ ] Git repository initialized
- [ ] Folder structure in place
- [ ] Physics2D configured
- [ ] Test build successful

**Commit**: `git commit -m "Initial Unity project setup for Pachinko Champions"`

---

## Day 2: Ball Physics Implementation

### Morning (2-3 hours)

**Task 2.1**: Create Ball GameObject
1. In Scene view, create new 2D Sprite
   - GameObject > 2D Object > Sprites > Circle
   - Name it "Ball"
   - Scale: (0.5, 0.5, 1)
   - Color: White

2. Add Components:
   - Add Component > Physics 2D > Rigidbody 2D
   - Add Component > Physics 2D > Circle Collider 2D

3. Configure Rigidbody2D:
   ```
   Body Type: Dynamic
   Mass: 1
   Linear Drag: 0
   Angular Drag: 0.05
   Gravity Scale: 1
   Collision Detection: Continuous
   Interpolate: Interpolate
   ```

4. Configure CircleCollider2D:
   ```
   Radius: 0.5
   ```

**Task 2.2**: Create Physics Material
1. Assets > Create > Physics Material 2D
2. Name: "BallMaterial"
3. Settings:
   ```
   Friction: 0.1
   Bounciness: 0.7
   ```
4. Assign to Ball's CircleCollider2D

**Task 2.3**: Test Gravity
- [ ] Press Play
- [ ] Ball should fall downward
- [ ] If not, check Rigidbody2D gravity scale

### Afternoon (2-3 hours)

**Task 2.4**: Create Ground/Wall
1. GameObject > 2D Object > Sprites > Square
2. Name: "Ground"
3. Scale: (10, 0.5, 1)
4. Position: (0, -4, 0)
5. Add Component > Box Collider 2D
6. Set Layer to "Wall"

**Task 2.5**: Create Peg Material
1. Create > Physics Material 2D
2. Name: "PegMaterial"
3. Settings:
   ```
   Friction: 0
   Bounciness: 0.6
   ```

**Task 2.6**: Create Test Pegs
1. GameObject > 2D Object > Sprites > Circle
2. Name: "Peg"
3. Scale: (0.3, 0.3, 1)
4. Color: Blue
5. Add Component > Circle Collider 2D
6. Assign PegMaterial
7. Set Layer to "Peg"
8. Duplicate (Ctrl+D) to create 5-10 pegs in a pattern

**Task 2.7**: Test Bouncing
- [ ] Press Play
- [ ] Ball should fall and bounce off ground
- [ ] Ball should bounce off pegs
- [ ] Bounce should feel realistic (not too bouncy, not dead)
- [ ] Tune bounciness values if needed

### End of Day 2 Checklist
- [ ] Ball falls with gravity
- [ ] Ball bounces realistically
- [ ] Collision with pegs works
- [ ] Physics feel "good enough" for now

**Commit**: `git commit -m "Implement basic ball physics with gravity and bouncing"`

---

## Day 3: Launch Mechanism & Input

### Morning (2-3 hours)

**Task 3.1**: Create BallController Script
1. In Scripts/Gameplay/Ball/, create "BallController.cs"
2. Start with basic structure:

```csharp
using UnityEngine;

[RequireComponent(typeof(Rigidbody2D))]
public class BallController : MonoBehaviour
{
    [Header("Physics")]
    [SerializeField] private float launchForce = 20f;

    private Rigidbody2D rb;

    private void Awake()
    {
        rb = GetComponent<Rigidbody2D>();
    }

    public void Launch(Vector2 direction, float power)
    {
        rb.AddForce(direction * power * launchForce, ForceMode2D.Impulse);
    }
}
```

3. Attach to Ball GameObject
4. Test in Inspector: Set launch force to 20

**Task 3.2**: Create InputController Script
1. In Scripts/Core/, create "InputController.cs"
2. Basic drag-to-launch implementation:

```csharp
using UnityEngine;

public class InputController : MonoBehaviour
{
    [Header("Settings")]
    [SerializeField] private float maxDragDistance = 3f;
    [SerializeField] private Transform ballSpawnPoint;
    [SerializeField] private GameObject ballPrefab;

    private Vector2 dragStartPos;
    private Vector2 dragCurrentPos;
    private bool isDragging = false;
    private GameObject currentBall;

    private void Update()
    {
        // Mouse input (editor testing)
        if (Input.GetMouseButtonDown(0))
        {
            StartDrag();
        }
        else if (Input.GetMouseButton(0) && isDragging)
        {
            UpdateDrag();
        }
        else if (Input.GetMouseButtonUp(0) && isDragging)
        {
            EndDrag();
        }
    }

    private void StartDrag()
    {
        dragStartPos = Camera.main.ScreenToWorldPoint(Input.mousePosition);
        isDragging = true;

        // Spawn ball
        currentBall = Instantiate(ballPrefab, ballSpawnPoint.position, Quaternion.identity);
        // Disable physics while aiming
        currentBall.GetComponent<Rigidbody2D>().bodyType = RigidbodyType2D.Kinematic;
    }

    private void UpdateDrag()
    {
        dragCurrentPos = Camera.main.ScreenToWorldPoint(Input.mousePosition);
        // We'll add visual feedback here later
    }

    private void EndDrag()
    {
        Vector2 dragVector = dragStartPos - dragCurrentPos;
        dragVector = Vector2.ClampMagnitude(dragVector, maxDragDistance);

        Vector2 launchDir = dragVector.normalized;
        float launchPower = dragVector.magnitude / maxDragDistance;

        // Enable physics
        Rigidbody2D rb = currentBall.GetComponent<Rigidbody2D>();
        rb.bodyType = RigidbodyType2D.Dynamic;

        // Launch
        currentBall.GetComponent<BallController>().Launch(launchDir, launchPower);

        isDragging = false;
        currentBall = null;
    }
}
```

3. Create empty GameObject in scene, name "GameController"
4. Attach InputController script
5. Create ball spawn point (empty GameObject at top of screen)

**Task 3.3**: Create Ball Prefab
1. Drag Ball from Hierarchy to Prefabs/Ball folder
2. Delete Ball from scene (we'll spawn it)
3. Assign ball prefab to InputController in Inspector

### Afternoon (2-3 hours)

**Task 3.4**: Test Launch Mechanism
- [ ] Press Play
- [ ] Click and drag down
- [ ] Release to launch ball
- [ ] Ball should fly in direction of drag
- [ ] Longer drag = more power

**Task 3.5**: Tune Launch Feel
- Adjust `launchForce` in BallController (try 15-25)
- Adjust `maxDragDistance` in InputController (try 2-4)
- Goal: Satisfying, controllable launch

**Task 3.6**: Add Visual Feedback (Simple Line)
Add to InputController's UpdateDrag():

```csharp
private LineRenderer lineRenderer;

private void Awake()
{
    lineRenderer = gameObject.AddComponent<LineRenderer>();
    lineRenderer.startWidth = 0.1f;
    lineRenderer.endWidth = 0.1f;
    lineRenderer.positionCount = 2;
}

private void UpdateDrag()
{
    dragCurrentPos = Camera.main.ScreenToWorldPoint(Input.mousePosition);

    Vector2 dragVector = dragStartPos - dragCurrentPos;
    dragVector = Vector2.ClampMagnitude(dragVector, maxDragDistance);

    // Draw line showing launch direction
    lineRenderer.SetPosition(0, ballSpawnPoint.position);
    lineRenderer.SetPosition(1, (Vector2)ballSpawnPoint.position + dragVector);
}

private void EndDrag()
{
    // ... existing code ...

    // Hide line
    lineRenderer.positionCount = 0;
}
```

### End of Day 3 Checklist
- [ ] Can drag to aim
- [ ] Can release to launch
- [ ] Launch direction matches drag
- [ ] Launch power scales with drag distance
- [ ] Simple visual feedback (line)

**Commit**: `git commit -m "Add drag-to-launch input system with visual feedback"`

---

## Day 4: Trajectory Prediction

### Morning (2-3 hours)

**Task 4.1**: Create TrajectoryPredictor Script
1. In Scripts/Gameplay/Physics/, create "TrajectoryPredictor.cs"
2. Basic implementation:

```csharp
using UnityEngine;

public class TrajectoryPredictor : MonoBehaviour
{
    [SerializeField] private int maxSteps = 50;
    [SerializeField] private float timeStep = 0.05f;
    [SerializeField] private LineRenderer lineRenderer;

    private void Awake()
    {
        lineRenderer = GetComponent<LineRenderer>();
        lineRenderer.startWidth = 0.05f;
        lineRenderer.endWidth = 0.05f;
    }

    public void PredictTrajectory(Vector2 startPos, Vector2 velocity)
    {
        Vector2[] points = new Vector2[maxSteps];
        Vector2 currentPos = startPos;
        Vector2 currentVel = velocity;

        for (int i = 0; i < maxSteps; i++)
        {
            // Apply gravity
            currentVel += Physics2D.gravity * timeStep;

            // Move position
            currentPos += currentVel * timeStep;

            points[i] = currentPos;

            // Stop if off-screen
            if (currentPos.y < -10f) break;
        }

        DrawLine(points);
    }

    private void DrawLine(Vector2[] points)
    {
        lineRenderer.positionCount = points.Length;
        for (int i = 0; i < points.Length; i++)
        {
            lineRenderer.SetPosition(i, points[i]);
        }
    }

    public void ClearTrajectory()
    {
        lineRenderer.positionCount = 0;
    }
}
```

3. Add LineRenderer component to GameController
4. Attach TrajectoryPredictor to GameController

**Task 4.2**: Integrate with InputController
Modify InputController to use predictor:

```csharp
[SerializeField] private TrajectoryPredictor trajectoryPredictor;

private void UpdateDrag()
{
    dragCurrentPos = Camera.main.ScreenToWorldPoint(Input.mousePosition);

    Vector2 dragVector = dragStartPos - dragCurrentPos;
    dragVector = Vector2.ClampMagnitude(dragVector, maxDragDistance);

    Vector2 launchDir = dragVector.normalized;
    float launchPower = dragVector.magnitude / maxDragDistance;

    // Calculate launch velocity
    Vector2 launchVelocity = launchDir * launchPower * 20f; // Use same force as launch

    // Show trajectory
    trajectoryPredictor.PredictTrajectory(ballSpawnPoint.position, launchVelocity);
}

private void EndDrag()
{
    // ... existing code ...

    // Clear trajectory
    trajectoryPredictor.ClearTrajectory();
}
```

### Afternoon (2-3 hours)

**Task 4.3**: Test Trajectory Prediction
- [ ] Drag to aim
- [ ] See predicted path
- [ ] Launch ball
- [ ] Ball should roughly follow predicted path

**Task 4.4**: Improve Prediction Accuracy
- Tune `maxSteps` (try 30-100)
- Tune `timeStep` (try 0.02-0.1)
- Match launch force in predictor to actual launch

**Task 4.5**: Add Visual Polish to Trajectory
```csharp
// In TrajectoryPredictor Awake()
lineRenderer.material = new Material(Shader.Find("Sprites/Default"));
lineRenderer.startColor = new Color(1f, 1f, 1f, 0.8f);
lineRenderer.endColor = new Color(1f, 1f, 1f, 0.2f);
lineRenderer.sortingOrder = 10;
```

**Task 4.6**: Organize Scene
- Create "--- Game ---" empty GameObject (separator)
- Child objects: GameController, BallSpawnPoint
- Create "--- Level ---" separator
- Child objects: Ground, Pegs

### End of Day 4 Checklist
- [ ] Trajectory prediction shows before launch
- [ ] Prediction is reasonably accurate
- [ ] Trajectory clears after launch
- [ ] Visual feedback is clear

**Commit**: `git commit -m "Add trajectory prediction system"`

---

## Day 5: Testing, Tuning, & Polish

### Morning (2-3 hours)

**Task 5.1**: Create Multiple Test Layouts
1. Duplicate peg arrangements
2. Create 3-5 different patterns:
   - Scattered
   - Pyramid
   - Corridor
   - Dense cluster
   - Sparse

**Task 5.2**: Playtest Each Layout
For each layout:
- [ ] Launch 10 balls
- [ ] Note: Does it feel good?
- [ ] Note: Is trajectory accurate?
- [ ] Note: Is bounce satisfying?

**Task 5.3**: Tune Physics Parameters
Based on playtesting, adjust:
- Ball bounciness (0.6-0.8 range)
- Peg bounciness (0.5-0.7 range)
- Launch force (15-25 range)
- Max drag distance (2-5 range)
- Ball mass (0.5-2 range)

**Goal**: Find the "sweet spot" where ball feels good to control

### Afternoon (2-3 hours)

**Task 5.4**: Add Ball Rotation
In BallController:

```csharp
private void FixedUpdate()
{
    // Rotate based on velocity
    float rotationSpeed = 360f;
    float rotationAmount = rb.velocity.x * rotationSpeed * Time.fixedDeltaTime;
    transform.Rotate(0, 0, -rotationAmount);
}
```

**Task 5.5**: Add Simple Screen Bounds
```csharp
// In BallController
private void Update()
{
    // Destroy ball if it falls too far
    if (transform.position.y < -10f)
    {
        Destroy(gameObject);
    }
}
```

**Task 5.6**: Clean Up and Organize
- [ ] Remove unused assets
- [ ] Organize Hierarchy with separators
- [ ] Add comments to scripts
- [ ] Remove Debug.Log statements

**Task 5.7**: Document Your Settings
Create a text file with your final values:

```
WEEK 1 FINAL SETTINGS

Ball:
- Bounciness: 0.7
- Mass: 1
- Launch Force: 20

Pegs:
- Bounciness: 0.6

Input:
- Max Drag Distance: 3

Trajectory:
- Max Steps: 50
- Time Step: 0.05
```

### End of Day 5 Checklist
- [ ] Ball physics feel satisfying
- [ ] Trajectory prediction is useful
- [ ] Multiple test layouts created
- [ ] Code is clean and organized
- [ ] Settings documented

**Commit**: `git commit -m "Week 1 complete: Tuned physics and polished feel"`

---

## Weekend: Buffer & Extra Credit

### Optional Enhancements

If you finish early or want to go further:

**Enhancement 1**: Add Max Velocity Limit
```csharp
// In BallController FixedUpdate()
if (rb.velocity.magnitude > 50f)
{
    rb.velocity = rb.velocity.normalized * 50f;
}
```

**Enhancement 2**: Add Simple Trail Effect
```csharp
// Add TrailRenderer to Ball prefab
TrailRenderer trail = ballPrefab.AddComponent<TrailRenderer>();
trail.time = 0.3f;
trail.startWidth = 0.2f;
trail.endWidth = 0.05f;
trail.startColor = Color.white;
trail.endColor = new Color(1f, 1f, 1f, 0f);
```

**Enhancement 3**: Improve Trajectory Visuals
- Make dotted line instead of solid
- Color-code by velocity (green = slow, red = fast)
- Add small circles at bounce points

**Enhancement 4**: Add Camera Shake on Hard Hits
```csharp
// Simple camera shake on collision
if (collision.relativeVelocity.magnitude > 20f)
{
    Camera.main.transform.position += (Vector3)Random.insideUnitCircle * 0.1f;
}
```

---

## Week 1 Success Criteria

By end of week, you should have:

✅ **Functional**: Ball launches, flies, bounces, and can be controlled
✅ **Satisfying**: Physics feel good, trajectory helps aiming
✅ **Foundation**: Clean code structure, ready to build on
✅ **Tested**: Playtested with different layouts
✅ **Committed**: All work saved to Git with clear commit history

## Troubleshooting

### Ball doesn't fall
- Check Rigidbody2D gravity scale (should be 1)
- Check Physics2D gravity setting (should be 0, -9.81)

### Ball bounces forever
- Reduce bounciness to 0.6-0.7
- Add small linear drag (0.1)

### Trajectory doesn't match actual path
- Check launch force matches between InputController and BallController
- Increase timeStep for more steps
- Add collision detection to prediction (advanced)

### Ball launches in wrong direction
- Check drag vector calculation (should be `startPos - currentPos`)
- Verify camera WorldToScreenPoint conversion

---

## Next Week Preview: Week 2 - Peg System & Collision

What we'll build:
- Smart peg system with different types
- Peg destruction on hit
- Score tracking
- 3 complete playable levels

---

**Week 1 Status**: Ready to start! 🚀

Follow this guide day-by-day, and you'll have a solid foundation for your pachinko game. Don't rush—focus on making the physics feel great. Everything else builds on this!

**Good luck!** 💪🎮
