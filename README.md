# DC LAB Robotic Studio

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/license/mit/)

**DC LAB Robotic Studio** is a locally hosted robotics simulator for students, makers and developers. Build a robotic arm, teach it a motion and inspect the result in your browser. Once the Python dependencies are installed, you can run the simulation offline.

**Current release:** Studio 10.1 includes an interactive timeline and multi-stop pick-and-place programs. The DCLabRobot 0.7.0 Arduino library is optional. You do not need a board or motors for the examples below.

[Download Studio 10.1](Latest/DC_Lab_Robotic_Studio_10.1.zip) · [Arduino library 0.7.0](library%20legacy/DCLabRobot-0.7.0.zip) · [Release history and legacy downloads](DC_LAB_Version_History.md)

[![Studio 10.1 preview: a six-axis arm carries the teal block toward Inspection. The orange playhead marks transfer two of three.](images/timeline.png)](images/timeline.png)

The orange marker shows the current time. Green spans show when the gripper holds the block. Select any picture to see it full size.

## Getting Started

Try the three-stop lesson: a six-axis arm moves one teal block from Infeed to Buffer, Inspection and Outfeed.

**Windows:** Install Python 3 with pip and make sure the `python` command works. This release was checked with Python 3.11. Extract the Studio ZIP, open **DC Lab Robotic Studio 10.1** and double-click **Start Pick and Place.bat**. Keep the console open. The first run needs internet access to install missing Python packages.

**Prefer a terminal?** Open PowerShell in the extracted folder beside the launchers and run:

```powershell
cd .\Studio
python -m pip install -r requirements.txt
python -B tools\simulated_board.py --pick --port 19231
```

The browser should open automatically. If it does not, visit `http://localhost:19231/#/sim2?pick`. Look for **Simulated board** and keep **Live** off. Press `Ctrl+C` in the console to stop the server.

1. In **Program → Pick & place**, select **One block · three stops**. If the example is missing, start with the standard six-axis arm, its gripper, an empty workcell and an empty queue.
2. Choose **Check path**, enable **Pause at grip** and press **Run**. At the pause, open **Grip camera**. Both pads should touch the same block.
3. Use **Step** for one phase or **Resume** for the rest. With **On finish → Reset**, the part returns to its taught start after the final transfer, not after each stop.

> Simulation is not a hardware safety test. Sampled paths and pad contacts do not establish grip force, friction or clearance on a real machine. Live control can move motors.

## Build and pose a robot

[![Robot templates, a joint editor, the STEP mate tool and a SCARA inverse kinematics solution.](images/robot.png)](images/robot.png)

1. **Robot kit:** Browse templates. Choose a six-axis arm for the guided lesson or a SCARA for a planar reach exercise.
2. **Joint editor:** Select a link and change one dimension. Watch how the tool position changes before saving a copy.
3. **Assembly:** Import STEP parts, select two mating faces and preview the alignment. Define the movable joints before choosing **Use as robot**.
4. **Simulation → IK:** Start from the current tool position. Change a target coordinate and choose **Solve**. If the target is out of reach, move it closer.

## Chain transfers and edit the timeline

[![Blue pickup and green placement rings, a two-pad grip, a timing edit and the two-part conveyor example.](images/moves.png)](images/moves.png)

1. **Teach a route.** Add a movable block and supports in **Workcell**. In **Program**, select the block and a destination. Choose **Pick a spot** for an offset, then **+ Add transfer**.
2. **Pick the same block again.** On its last row, choose **+ Next stop** and select another surface. The next pickup uses the preceding drop. Check the route and inspect both contacts at each grip.
3. **Change a wait.** While idle, select **Edit timing**, choose transfer 3 and enter `2` seconds. Choose **Apply → Done**. Drag the playhead to inspect the wait, then **Play from here** or **Exit preview**.
4. **Try a conveyor.** From a fresh example, choose **Conveyor · two parts**. Step through Feed and watch the belt pause at pickup.

**On finish:** Choose **Reset** to return to the start, **Loop** to repeat the queue, or **Hold** to leave the block in place. After Hold, add another stop and press **Continue** for pending moves. **Stop** keeps the current pose and payload. In simulation, release a held part before resetting it.

## Program motion and inspect the model

[![Waypoint table, joint loads and transforms, sampled workspace and read-only Twin overlay.](images/analysis.png)](images/analysis.png)

1. **Waypoints:** Set a pose in **Joints** or **IK**, then select **Program → Waypoints → Add current pose**. Add a second pose, edit speed and dwell, and press **Play**.
2. **Equations and loads:** Compare the joint transforms at both poses. Change the payload and inspect the estimated joint torques. These estimates are not motor ratings.
3. **Workspace:** Display sampled positions to see where the tool can reach. Check the actual transfer path separately for collisions.
4. **Twin:** Compare reported positions with the model. Record and replay a trace to inspect a mismatch without commanding a move.

## Explore hardware without a board

[![Virtual motor response, simulated connection report, motor testing and calibration direction panels.](images/hardware.png)](images/hardware.png)

1. **Virtual motor:** Run a step, pin the baseline and change one parameter. Compare the response and final error.
2. **Connection check:** Review the simulated board, protocol and joint mapping. A passing check is not permission to move hardware.
3. **Motor testing:** Inspect one simulated motor, its driver and encoder setup.
4. **Calibration:** Practice the direction check with simulated wiring mistakes. No physical rewiring is needed.

From the same **Studio** directory, stop the previous server first. Run just one of these commands at a time:

```powershell
# Simulated board: Hardware
python -B tools\simulated_board.py --port 19231

# Simulated board: Motor testing
python -B tools\simulated_board.py --lab --port 19231

# Calibration exercise with simulated wiring errors
python -B tools\simulated_board.py --calibrate --miswired --port 19231
```

## Save a project or use Arduino

[![Project save and download controls beside the Studio-configured Arduino sketch.](images/sharing.png)](images/sharing.png)

**Projects → Save as** keeps a separate copy. Choose **Download ZIP** to share a project. The project ZIP is different from both the Studio download and the Arduino library. Review any saved code and connection settings before sharing it.

**Optional ESP32 example:** Skip this for simulation. In Arduino IDE, select **Sketch → Include Library → Add .ZIP Library** and choose the intact DCLabRobot 0.7.0 ZIP. Install the ESP32 board support and the declared dependencies: ArduinoJson 7 or later, autowp-mcp2515 and Servo. Select the appropriate ESP32 board and verify the bundled **01_WebConfigured** example:

```cpp
#include <DCLabRobot.h>

void setup() {
  robot.begin(115200);
}

void loop() {
  robot.update();
}
```

The sketch initializes communication at 115200 baud and services the library continuously. It does not define a robot or a motion sequence. Keep motor power isolated during setup. Close Serial Monitor before opening the same port in Studio.

## Troubleshooting

- **Python not found:** Try `py -3` instead of `python` in both the installation and launch commands on Windows.
- **Port in use:** Stop the old server or choose another port with `--port`. Use the same port in your browser.
- **Missing module:** Run the pip command from the directory containing `requirements.txt` with the same Python interpreter you use to launch Studio.
- **Blank 3D view:** Use a current WebGL-capable browser with hardware acceleration enabled. Open the local server address rather than an extracted HTML file.

Screenshots come from the DC Lab Studio guides. The timeline shows 10.1; some Robot kit, Assembly, analysis and hardware panels show earlier layouts. Menu labels and available controls may differ by mode.

## Project Goals

- Make robotics experiments accessible in a browser, even without a network connection.
- Teach robotic arm motion through joint control, inverse kinematics and hands-on simulation.
- Let learners test a program without buying or connecting hardware.
- Support local extensions and contributions from the community.

## Collaboration

This project is developed collaboratively with [Sokthearith](https://github.com/Sokthearith). Each repository explores the same idea through a distinct implementation.

- **Creator:** [sokunnasa](https://github.com/sokunnasa)
- **Collaborator:** [Sokthearith](https://github.com/Sokthearith)
- **Related project:** [Robotic Simulator](https://github.com/Sokthearith/Robotic_Simulator)

## Contributing

Share ideas, feature requests and bug reports through repository issues or discussions. For a bug report, include your Studio version, operating system, browser and steps to reproduce the problem. Remove personal project data and connection details before posting screenshots or logs.

## License

DC LAB Robotic Studio is licensed under the [MIT License](https://opensource.org/license/mit/). Bundled third-party software, fonts and images retain their own licenses and attribution notices.
