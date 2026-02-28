# DragonBall Arena - Pose Controls (Camera Mode)

Control the game with your body using computer vision! Pose detection tracks your body segments and keypoints to map poses to game actions.

## Quick Start

### 1. Install Python dependencies

```bash
pip install -r pose_requirements.txt
```

Or manually:
```bash
pip install mediapipe opencv-python
```

### 2. Enable Pose Mode

Before launching a battle, set `GameConfig.poseModeEnabled = true` in your code, or modify `GameConfig.java`:

```java
public static boolean poseModeEnabled = true;
```

### 3. Start the Pose Server

In a terminal, run:

```bash
python pose_server.py
```

A camera preview window will open. Stand in front of your webcam.

### 4. Launch the Game

Start DragonBall Arena and enter a battle. Player 1 will be controlled by your poses!

## Pose-to-Action Mapping

| Pose | Action |
|------|--------|
| **Power Pose** – Both arms raised above head | KI attack / fire (ATTACK_C) |
| **Kamehameha** – Both arms extended forward | Special KI (ATTACK_SPE) |
| **Left Punch** – Left arm extended forward | Punch (ATTACK_A) |
| **Right Punch** – Right arm extended forward | Kick (ATTACK_B) |
| **Block** – Both arms in front of chest | Defense / Ki blast (ATTACK_D) |
| **Left Hand Up** – Raise left arm above shoulder | Move Left |
| **Right Hand Up** – Raise right arm above shoulder | Move Right |
| **Jump Pose** – Both arms raised high | Jump |
| **Squat** – Crouch down | Crouch / Move Down |

## Tips for itch.io

1. **Bundle the pose server** with your game - include `pose_server.py` and `pose_requirements.txt`.
2. **Provide clear instructions** - Users need Python 3.7+ and a webcam.
3. **Alternative: PyInstaller** - You can bundle the pose server as a standalone `.exe`:
   ```bash
   pip install pyinstaller
   pyinstaller --onefile pose_server.py
   ```
   Then users run `pose_server.exe` before the game.
4. **Lighting** - Good lighting improves pose detection.
5. **Camera position** - Place camera at chest height, facing you.

## Troubleshooting

- **"Failed to bind port"** – Another process is using port 9999. Stop it or change the port with `--port 9998` in pose_server.py and `GameConfig.posePort = 9998`.
- **No pose detected** – Ensure your full body is visible. Stand back so your arms and legs are in frame.
- **Wrong poses** – Adjust your position. The camera view is mirrored - your left hand controls in-game left.

## Architecture

- **pose_server.py** – Captures webcam, runs MediaPipe Pose, sends 33 landmark coordinates via UDP to localhost:9999.
- **PoseInputController** – Java thread receives UDP packets, parses JSON, maps landmarks to EInput via PoseMapper.
- **GameController** – When pose mode is enabled, starts PoseInputController which injects events into GameObjectController.
