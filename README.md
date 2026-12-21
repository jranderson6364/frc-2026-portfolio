# FRC 5531: 2026 robot software

**Jason Reyes Anderson** · Stanford, Electrical Engineering (intended) · Software Lead, FRC Team 5531, Sept. 2023 – May 2026
Looking for Summer 2027 robotics, controls and embedded internships · [Email](mailto:jander63@stanford.edu) · [LinkedIn](https://www.linkedin.com/in/jander6364/)

### [→ Read the write-up: videos, deep dives and code](https://jranderson6364.github.io/frc-2026-portfolio/)

[![The robot shooting on the practice field at our first event](media/troy-poster.jpg)](https://jranderson6364.github.io/frc-2026-portfolio/#video)

For the 2026 FIRST Robotics Competition season I wrote the robot's control software in Java: a turret that keeps aiming at the goal while the robot drives, two-camera AprilTag localization, a shooting model fit from test data, and one-button path planning.

| | |
|---|---|
| **Award** | Autonomous Award (team award), FIRST in Michigan Troy Event #2, April 2026 |
| **Results** | Ranked 12 of 43 and 9 of 40; alliance captain (picks its own playoff partners) at both events |
| **My code** | 38 of the 46 commits to the robot code during the season |
| **Robot** | Swerve drive, 311° turret, hooded dual-motor flywheel, 2 vision cameras, 21 motor controllers and sensors |

## Highlights

1. **Shooting while driving.** Every loop: time-of-flight lead, rotation-lag compensation, and flywheel and hood corrections for speed toward or away from the goal.
2. **Turret dead zone → drivetrain handoff.** Cable routing left a 48.9° arc the turret can't reach. When the goal falls there, the turret holds near its limit and the drivetrain rotates the robot to bring the goal back in range.
3. **Two-camera localization.** Between our two events I moved pose estimation to PhotonVision on a turret camera and a rear camera. The turret camera's transform is rebuilt every loop, and each estimate passes 7 rejection checks before fusion.
4. **One-button pathfinding.** On-the-fly PathPlanner paths to 8 alliance-aware target poses, then an automatic switch to shooting or passing.
5. **Honest lessons.** The page covers what I'd do differently, including a known bug in the dead-zone code.

Videos (our own footage plus official FIRST match video) are on the [write-up page](https://jranderson6364.github.io/frc-2026-portfolio/#video).

The robot code lives in Team 5531's private repository; the write-up includes excerpts from my commits.
