# DC_LAB Robotic Studio – Version history and progress

*Updated 18 Dec 2026 · covers `robot_visualizer.py` (v1) to `version 10` (v10.1)*

This document lists, for every version: **what it can do**, **what was fixed**, **what changed** compared with the version before, and **how far the project is** compared with the master specification (the "big idea": a modular robotics platform with simulation, hardware, control tools and, later, CAD/ROS2).

> **How to read the status words**
> - **Done**: built and tested (automatic tests, compile checks or the simulated board).
> - **Simulated only**: works against `tools/simulated_board.py`, not yet tried on a real motor/encoder.
> - **Planned**: in the specification, not started.

---

## 1. Overview

| Version | Folder / file | Main theme | Arduino library | Size (lines of code*) |
|---|---|---|---|---|
| v1 | `robot_visualizer.py` | 6-DOF arm visualizer, FK + IK | – | 880 |
| v2 | `robot_visualizer_2.py` | + SCARA robot (multi-robot) | – | 1 097 |
| v3 | `robot_visualizer_3.py` | + dark / light theme | – | 1 140 |
| v4 | `version 4\robot_visualizer_4.py` | Geometry rebuilt, conflicts fixed, collision check | – | 1 899 |
| v5 | `version 5\` | **DC_LAB Robotic Studio**: start screen, Python backend, USB serial, hardware control | DCLabRobot 0.1.0 | ≈ 8 000 |
| v6 | `version 6\` | Robot model panel (D-H, 3D, diagram), MCP2515 CAN, simulated board | DCLabRobot 0.2.0 | ≈ 10 600 |
| v7 | `version 7\` | **Motor lab** (graphs, encoder compare, PID tuning), motors **without CAN** | DCLabRobot 0.3.0 | ≈ 15 500 |
| v7.1 | `version 7.1\` | **Calibration wizard** | DCLabRobot 0.3.1 | ≈ 18 100 |
| v7.2 | `version 7.2\` | **Robot platform + Simulation 2.0**: URDF, CAD renderer, IK, trajectories | DCLabRobot 0.3.1 (unchanged) | ≈ 21 200 |
| v7.3 | `version 7.3\` | **Robot Builder**: joint types R/C/P/F, modules, 9 end effectors, wall/ceiling mounts, paint | DCLabRobot 0.3.1 (unchanged) | ≈ 23 400 |
| v7.4 | `version 7.4\` | **Hardware architectures**: CAN / MCU-driver / direct (servo), driver catalog with verified limits, pin mapping, wiring diagrams | **DCLabRobot 0.4.0** (RC servo) | ≈ 26 000 |
| v7.4 beta | `version 7.4 beta\` | **STEP import**: the robot is drawn from your CAD assembly (each component follows its link); generated model refined | DCLabRobot 0.4.0 (unchanged) | ≈ 27 500 |
| v7.5 | `version 7.5\` | **Robot design refresh**: cast arm bodies, accent colour, new default look, fading floor; **Robot Builder**: picture gallery, Look & size (schemes, arm body, resize), snapshot | DCLabRobot 0.4.0 (unchanged) | ≈ 27 900 |
| v7.6 | `version 7.6\` | **Robots redrawn from scratch**: fork-and-eye joints, smooth joint modules, linear modules / column + collar / sliding boom, new bases and tools, body / joint / accent colours; camera frames the parts | DCLabRobot 0.4.0 (unchanged) | ≈ 28 500 |
| v7.7 | `version 7.7\` | **Builder**: idea or starter → editable assembly of parts, Advanced Features (components, structure, joints, mates, hardware axes), Saved Builds, **STEP export** of assemblies | DCLabRobot 0.4.0 (unchanged) | ≈ 31 900 |
| v7.8 | `version 7.8\` | **Assembly workspace** (replaces the 7.7 Builder): import STEP parts, mates on picked faces (coincident, concentric, parallel, perpendicular, distance, angle, lock), **constraint solver** for all parts at once, joints read from the mates, STEP export with exact geometry | DCLabRobot 0.4.0 (unchanged) | ≈ 35 500 |
| v7.8.1 (test) | `version 7.8.1\` | **Tidier look and themes**: top bar with all pages, 11 themes, assembly workspace laid out again (one command row, View and Export menus, Assembly / Joints tabs, one status line). No new functions | DCLabRobot 0.4.0 (unchanged) | ≈ 36 600 |
| v7.9 | `version 7.9\` | **More CAD, control tools, smaller items** (on the look of v7.8.1): mates on edges and points, tangent / gear / range mates, interference check, mass, URDF with meshes, ROS 2 package and bridge; Motor lab filters, current and torque, motor identification with PID gains, recordings; network (Wi-Fi) link, project file, moves around a collision | **DCLabRobot 0.5.0** (Wi-Fi link, motor current) | ≈ 42 900 |
| v7.10 | `version 7.10\` | **The Assembly is the Custom robot**: *Use as robot* turns an assembly of STEP parts into the studio's robot (D-H rows worked out from the joint lines, the parts on their links); it shows on the Hardware page with a hardware joint per joint, in Simulation and in the Robot kit, and stays linked to the assembly | DCLabRobot 0.5.0 (unchanged) | ≈ 44 600 |
| v8 | `version 8\` | **Projects**: the whole robot saved as one ZIP (CAD as STEP, code for the board, hardware configuration, robot model, URDF with meshes, tables, picture) from the Hardware page; the start page shows the robot being worked on and how far it is set up; continue from a save; autosave | DCLabRobot 0.5.0 (unchanged) | ≈ 47 000 |
| v9 | `version 9\` | **Many microcontrollers**: a catalog of 26 boards (ESP32 family, Arduino Uno / Nano / Mega / Leonardo, Uno R4, SAMD, Due, Pico, STM32, Teensy, ESP8266) with their pin names and what each pin can do; the library runs on boards that are not an ESP32; Wi-Fi and Bluetooth links in the setup; **home switches**; two display errors fixed | **DCLabRobot 0.6.0** (other boards, home switches, Bluetooth) | ≈ 52 800 |
| v9.1 | `version 9.1\` | **Checked and tuned** (no new functions): every file through automatic checks and the pages measured in a browser; the studio **works without internet** (styles, icons, 3D library and font are files of the studio) and keeps the browser two to five times less busy; the code for the boards that are not an ESP32 **run on the PC for the first time**, against simulated hardware, and what that found fixed | **DCLabRobot 0.6.1** (fixes for the boards that are not an ESP32; fewer CAN requests) | ≈ 54 900 |
| v9.2 | `version 9.2\` | **The Assembly as a CAD program, the Simulation with obstacles and the real robot**: the assembly workspace laid out and working like the assembly environment of a CAD program (ribbon, design tree, property pages with tick and cross, view cube, menus on the right mouse button, shortcuts) with copy, linear and circular patterns, a move triad, hide / isolate / appearance, exploded and section views, measure, an interference list, mass properties and a bill of materials; in the Simulation **obstacles** that are checked and avoided, and a **Live** tab that shows where the real robot is and drives it from the simulation (simulated board only) | DCLabRobot 0.6.1 (unchanged) | ≈ 59 100 |
| v9.3 (test) | `version 9.3\` | **A parts library on the Hardware page**: the panel *Joint hardware & wiring* searches 64 parts (motor drivers, encoders, CAN hardware, home switches, level shifters), each with a drawing and an **About** window with its numbers, its pins and a button to its data sheet; a filter for the driver list; 19 more motor drivers can be chosen (35 in all), every one on a kind of driver the library already had, so what is sent to a board does not change | DCLabRobot 0.6.1 (unchanged) | ≈ 62 100 |
| v9.4 | `version 9.4\` | **Photographs of the parts, and the library drives the parts that were to read about**: 50 of the 65 parts of the parts library show a photograph (7 with a free licence, 43 product photographs of their makers, for use on the own PC); eight parts that v9.3 only described can be chosen, sent to an ESP32 and written into a sketch: TMC5160 (set up over SPI), VNH5019 and other DC bridges with three pins, RC servos on a PCA9685 board, DYNAMIXEL servos of the X and AX series, AS5048, TLE5012B and AMT21 encoders; the ESP32 part of the library **run on the PC for the first time**, which found a watchdog fault of every earlier version | **DCLabRobot 0.7.0** (more hardware; ESP32 watchdog fix) | ≈ 71 200 |
| v9.5 | `version 9.5\` | **The Hardware page opens with two cards: *Motor testing and calibration*, and *Connect to robot arm***. The first is one motor by itself, with the same pin set-up as the robot (board, link, buses, driver, encoders, wiring diagram, checks, sketch), the graphs and the advanced tools that were the Motor lab page, **saved motor configurations** (in the browser, in the project file, as a `.json` file), **Put on this joint**, which gives a joint of the robot the tested motor, and the calibration wizard as its second tab. The second is the robot: Hardware control and the Robot model. The Motor lab and the Calibration wizard are no pages of the top bar any more. The four cards of the studio show **real pictures**: a screenshot of the studio's own simulation and three photographs with a free licence. **Robot Kit update:** custom 1–8 axis chains, individual joint previews and a switch between STEP parts and generated geometry | DCLabRobot 0.7.0 (unchanged) | 75,085 |
| v9.6 | `version 9.6\` | **DC Lab workbench**: branded Home with a local joint preview, selection handoff to Robot kit, contextual Guide, clearer Assembly, Simulation and Hardware layouts, phone controls and project navigation. Simulation offers Main and Classic in one menu. Searchable Robot kit, checked demos and live equations with PDF export. | DCLabRobot 0.7.0 (unchanged) | 77 206 |
| v9.7 | `version 9.7\` | **Engineering studies and read-only Twin:** projected dimensions, drive design, load estimates, numerical conditioning, mesh diagnostics, equations and code, CAN observation, constraint review, two interface levels and new guide documents. Industrial models for all eight starters. | DCLabRobot 0.7.0 (unchanged) | 79,617 |
| v9.8 | `version 9.8\` | **Integrated workbench**: Ctrl+K, model YAML, analytical SCARA IK, separate read-only connection audit, optional binary browser telemetry, virtual motor lab, Twin path comparisons, regression automation. | DCLabRobot 0.7.0 · unchanged | 81,681 |
| v9.9 | `version 9.9\` | **Interactive workcell**: world placement, mounting, conveyors, Program 1 transfer sequencing, sampled contacts, monitoring, Project Center and ZIP recovery. | DCLabRobot 0.7.0 · unchanged | 86,223 |
| v10 | `version 10\` | **Contact-driven pick & place**: guided examples, jaw fit, per-pad sensing, click-to-place, grip camera and slow playback. | DCLabRobot 0.7.0 · unchanged | 87,392 |
| v10.1 | `version 10\` · in place | **Motion timeline and multi-stop routes**: preview or play from a selected time, edit waits and dwells, chain the same part, reset, hold or loop a full cycle. | DCLabRobot 0.7.0 · unchanged | 88,850 |

\* Python + JavaScript + firmware (C++) + HTML/CSS + tests. v5–v7.1 include the unchanged v4 visualizer (1 899 lines). The v9.5 and v9.6 counts include example sketches, development tools and launch scripts. See the [v9.5](version%209.5/README.md#verification-and-code-size) and [v9.6](version%209.6/README.md#verification-and-code-size) breakdowns for scope and exclusions.

Library update packages: `Arduino Library` (0.1.0), `Arduino Library - Updated v0.2.0`, `Arduino Library - Updated v0.3.0`, `Arduino Library - Updated v0.3.1`, `Arduino Library - Updated v0.4.0`, `Arduino Library - Updated v0.5.0`, `Arduino Library - Updated v0.6.0`, `Arduino Library - Updated v0.6.1`, `Arduino Library - Updated v0.7.0` – each with `CHANGELOG.txt`, `HOW_TO_INSTALL.txt`, the `.zip` and the `DCLabRobot` folder.

Hardware tests: `Hardware test v9.1` – a list of 129 tests for the real hardware (a Word document to fill in), a tool that records what the board reports during a test, and the folder `results` for what the tests give.

---

## 2. Progress compared with the big idea

**Latest checkpoint · 18 Dec 2026 · v10.1**

- [Windows release](Publish%2010/DC_Lab_Robotic_Studio_10.1.zip) · [Timeline lesson](version%2010/docs/DC_Lab_10.1_Timeline.pdf) · [Studio preview](version%2010/docs/v10.1_timeline.png) · [Source instructions](version%2010/README.md).
- Program 1 follows one part through multiple stations. The default end behaviour rewinds only after the last row. Hold leaves the result available to extend; Loop repeats the cycle. Stop remains distinct from reset.
- Both program editors use the planner’s motion times. Preview is separate from persistent poses. No change to real hardware protocols, contact dynamics or physical validation status. The original 10.0 Windows archive remains available.

**Previous checkpoint · 18 Dec 2026 · v10**

- [Pick & place quick start](version%2010/README.md) · [Illustrated lesson](version%2010/docs/DC_Lab_10_New_Features.pdf) · [Grip camera](version%2010/docs/v10_simulation.png) · [Windows ZIP](Publish%2010/DC_Lab_Robotic_Studio_10.zip).
- Try **Single transfer → Pause at grip → Run** with a simulated board. Inspect the two contacts, then step through the lift. Teach by clicking a part and the destination top face. Use **Conveyor · two parts** for a sequenced feed.
- Main Simulation now checks bounded finger-pad contacts and the swept jaw travel, not just TCP proximity. This improves simulated attachment without changing real hardware. Roadmap estimates for dynamics and hardware validation stay unchanged: the contact model does not predict gripping force or slip.

**Previous checkpoint · 17 Dec 2026 · v9.9**

- **[Project Center](version%209.9/docs/v9.9_projects.png)** brings the current viewport, recent projects, pinned favourites, ZIP actions and recovery together. Search and preview before opening. Ctrl+S updates the current save; Ctrl+Shift+S creates a separate project.
- Main Simulation now has a selectable 3D workcell and a 10 ms simulation clock independent of rendering. Robot Kit D-H data, native program poses and hardware protocols remain separate from world placement.
- **Program → Pick & place** runs an ordered list of transfers. The [two-part example](version%209.9/docs/v9.9_workcell.png) uses the existing gripper, IK and trajectory planner. It is a kinematic exercise, not a rigid-body simulation, measured hardware test or clearance certificate.
- Source and [9.9 instructions](version%209.9/README.md) are in the new version folder; the [Windows ZIP](Publish%209.9/DC_Lab_Robotic_Studio_9.9.zip) uses separate local ports. Earlier versions remain in place.

**Previous checkpoint · 14 Dec 2026 · v9.8**

- **Program editor:** [Current pose and editable waypoint rows](version%209.8/docs/v9.8_program_editor.png). Added direct joint and Cartesian entry with live previews, pose snapshots, limit checks, IK error recovery, first-row timing, and response to the active tip and gripper during linear playback. Tested in Chrome with a simulated board and a clean public ZIP. No physical commissioning change.

- Retained the original interface and model workflows. Added independent implementations of robot interchange, SCARA solving, diagnostic and protocol capabilities; improved simulation, testing and documentation. No third-party repository source or saved projects were incorporated.
- The virtual tests increase software coverage, not the evidence for physical operation. The next physical milestone remains identifying two independently verified ODrive encoders, checking scale, sign and feedback freshness. Earlier percentages are not extrapolated from code count.

**Previous checkpoint · 14 Dec 2026 · v9.7 industrial kit update**

- **Documentation · 14 Dec 2026:** [Industrial field manual](version%209.7/docs/DC_Lab_9.7_Illustrated_Field_Manual.pdf) and [editable Word edition](version%209.7/docs/DC_Lab_9.7_Illustrated_Field_Manual.docx). 62 task pages, current annotated screens, eight workshops and a two-axis worksheet. All 66 PDF pages rendered and all 62 task destinations were checked. Examples use simulated feedback, not physical commissioning.

- [Eight industrial constructions](version%209.7/docs/v9.7_industrial_models.png) replace the shared white starter look. The manufacturing details and tool graphics are illustrative. Existing projects can switch or undo the look without changing joint dimensions. No firmware or physical-hardware advance is claimed.
- All 33 JavaScript suites passed, including the added industrial geometry checks. Sampled 385 poses per starter with the kit guard and simulator checker, and verified the new appearance, a link edit, simulation handoff and undo/redo in Chrome. No full solid-interference or physical robot validation was performed.

**Previous checkpoint · 13 Dec 2026 · v9.7**

- Added physical design assumptions, a sampled point-mass load study, kinematic report/code exports, telemetry comparison and playback, constraint diagnostics and Beginner/Engineering modes. Includes an illustrated manual and presenter deck.
- Software progress is tracked by the release checks below. The earlier percentage estimates are not recalculated from feature count. The physical milestone has not advanced: verify two distinct real node IDs, signs, scale and stale-data behaviour before assessing controlled motion.

**Previous checkpoint · 13 Dec 2026 · v9.6**

- **Kit and simulation:** [Preview starters](version%209.6/docs/v9.6_robot_templates.png) before applying one, match joint finishes and bring the current pose into [Main simulation](version%209.6/docs/v9.6_equations.png). Live kinematics and an [offline PDF](version%209.6/docs/v9.6_kinematics_example.pdf) use the same model and output frame. Hardware validation estimates are unchanged.

- **Navigation:** The [Simulation menu](version%209.6/docs/v9.6_classic_simulation.png) offers **Main simulation** and **Classic simulation** on every Studio workspace. The robot selector is inside Classic.

- **Done in software:** Home now previews the current robot, marks the selected joint and opens that joint in Robot kit. The contextual Guide, hardware shortcuts and menus were checked in Chrome. Isolated saves reopened with their expected robot names. Both the manual and autosave ZIPs passed integrity checks.
- **Progress unchanged:** approximately **81%** of the roadmap and **25%** proven on physical hardware. The UI and simulated-board checks improve usability and confidence, but do not add hardware validation.
- **Next evidence needed:** compare two physical encoder readings with their assigned axes. Check CAN node identity, direction and the effect of each gear ratio before attempting controlled motion.

**Previous checkpoint · 13 Dec 2026 · v9.5**

- **Done in software:** custom arm setup, a live view of each joint and a reversible comparison with the linked STEP assembly. A saved build reopened with its edited dimensions, limits and finish.
- **Estimate unchanged:** about **81%** of the roadmap and about **25%** when counting only hardware-proven work. This update improves the existing visualization phase. It does not add a new hardware capability or a measured hardware result.
- **Next evidence needed:** record a physical encoder reading alongside its mapped joint in the studio. Check the axis identity, direction and scale, then repeat for the second driver.

![Progress by version](docs/progress_by_version.png)

The master specification has six roadmap phases. Each phase gets a weight (how much of the whole project it is), and every version gets a percentage per phase:

$$\text{overall} = \sum_{i=1}^{6} w_i \, p_i$$

| Phase (weight $w_i$) | v1 | v2 | v3 | v4 | v5 | v6 | v7 | v7.1 | v7.2 | v7.3 | v7.4 | v7.4 beta |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 Visualization, FK/IK, robot description (15 %) | 40 | 50 | 55 | 70 | 70 | 80 | 80 | 80 | 92 | 98 | 98 | 98 |
| 2 Python backend, WebSocket, serial (10 %) | 0 | 0 | 0 | 0 | 85 | 90 | 90 | 90 | 90 | 90 | 90 | 90 |
| 3 Embedded integration: ESP32 library, motors, encoders (20 %) | 0 | 0 | 0 | 0 | 30 | 40 | 55 | 65 | 65 | 65 | 68 | 68 |
| 4 Universal hardware: STM32, Arduino, RP2040, abstraction (15 %) | 0 | 0 | 0 | 0 | 15 | 20 | 25 | 25 | 25 | 25 | 35 | 35 |
| 5 Control & analysis: telemetry, graphs, PID, filters, logging (15 %) | 0 | 0 | 0 | 0 | 5 | 8 | 50 | 55 | 55 | 55 | 55 | 55 |
| 6 Advanced: CAD import, URDF, ROS2 (25 %) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 25 | 27 | 27 | 35 |
| **Overall** | **6 %** | **8 %** | **8 %** | **10 %** | **28 %** | **33 %** | **43 %** | **46 %** | **54 %** | **55 %** | **57 %** | **59 %** |

v7.5 and v7.6 are design and usability releases (the look of the generated robots and the Robot Builder): they add no new phase items, so their numbers are the same as v7.4 beta (**59 %**) and they are not in the chart above.

v7.7 adds to two phases: phase 6 goes from 35 to about 40 (STEP export of whole assemblies with their structure, mates, joint import from URDF) and phase 1 from 98 to about 99 (saved builds). With the same weights the overall estimate is about **61 %**. The hardware-proven figure does not change.

v7.8 adds to phase 6 only: an assembly is now built from imported STEP parts with mates, a solver places the parts, the joints are read from the mates, and the STEP export keeps the exact geometry. Phase 6 goes from about 40 to about 50, so the overall estimate is about **64 %**:

$$61\,\% + 0.25 \times (50 - 40)\,\% \approx 64\,\%$$

The hardware-proven figure (about 25 %) does not change.

v7.8.1 is a look-and-layout trial of v7.8 with themes. It adds no phase items, so the estimate stays at about 64 %.

v7.9 adds to five phases. The numbers are what is built and tested in software; none of it has run on real hardware or against a real ROS 2 system yet.

| Phase | v7.8.1 | v7.9 | Why |
|---|---|---|---|
| 1 Visualization, FK/IK, robot description | 99 | 100 | one project file; joint moves that go around a collision |
| 2 Backend, WebSocket, links | 90 | 95 | network (TCP) link next to USB serial |
| 3 Embedded integration | 68 | 70 | library 0.5.0: Wi-Fi link and ODrive motor current (compiled, simulated) |
| 4 Universal hardware | 35 | 35 | no change |
| 5 Control & analysis | 55 | 78 | filters, motor identification with PID gains, current and torque, recordings |
| 6 Advanced: CAD, URDF, ROS 2 | 50 | 68 | edges, points, tangent, gear, range mates, interference, mass, URDF with meshes, ROS 2 package, joint states to ROS 2 |

$$63.5\,\% + (0.15 \times 1 + 0.10 \times 5 + 0.20 \times 2 + 0.15 \times 23 + 0.25 \times 18)\,\% = 63.5\,\% + 9.0\,\% \approx 72\,\%$$

The overall estimate is about **72 %**. The hardware-proven figure (about 25 %) does not change: v7.9 adds more that is waiting for a real board.

v7.10 adds no new area; it joins two that were separate. An assembly of STEP parts is now the robot of the Hardware page, the Simulation and the Robot kit, with its hardware joints. That is part of phase 6 (CAD as the robot description), which goes from 68 to about 72:

$$72\,\% + 0.25 \times (72 - 68)\,\% = 73\,\%$$

The overall estimate is about **73 %**. The hardware-proven figure (about 25 %) does not change.

v8 is about keeping the work, not about a new area of the roadmap: one save file for everything, a start page that says how far the robot is set up, autosave. It adds a little to phase 2 (the backend keeps projects: 95 to about 97), which is 0.2 % of the whole, so the estimate stays at about **73 %**. The hardware-proven figure (about 25 %) does not change.

v9 adds to two phases. The numbers are what is built, compiled and tested against simulated boards; none of it has run on a real board.

| Phase | v8 | v9 | Why |
|---|---|---|---|
| 3 Embedded integration | 70 | 75 | library 0.6.0: home switches (limit-switch homing) and a Bluetooth link |
| 4 Universal hardware | 35 | 65 | the library on Arduino Uno / Nano / Pro Mini / Mega / Leonardo / Micro and the STM32F103 (compiled); a catalog of 26 boards with per-board checks in the studio. Not 100: 14 of the 26 boards were not compiled here, CAN is through an MCP2515 module only on these boards, and the hardware of these boards is set in the sketch, not from the website |

$$73\,\% + (0.20 \times 5 + 0.15 \times 30)\,\% = 73\,\% + 5.5\,\% \approx 78\,\%$$

The overall estimate is about **78 %**. The hardware-proven figure (about 25 %) does not change: v9 adds more that is waiting for a real board.

v9.1 adds no phase items: it checks and tunes what is there, so the estimate stays at about **78 %**. What it changes is how much of the hardware side can be tested without hardware: the code for the boards that are not an ESP32 now runs in a test on the PC, where version 9 could only compile it. The hardware-proven figure (about 25 %) does not change.

v9.2 adds to two phases. The numbers are what is built and tested in software and against the simulated board; nothing of it has run on a real robot.

| Phase | v9.1 | v9.2 | Why |
|---|---|---|---|
| 5 Control & analysis | 78 | 80 | the Simulation drives the board: a pose or a whole program goes to the real robot joint by joint, with a speed limit and checks before and during the move |
| 6 Advanced: CAD, URDF, ROS 2 | 72 | 76 | the Assembly as a CAD workspace: design tree and property pages, patterns and copies, move triad, appearance, exploded and section views, measure, mass properties, bill of materials |

$$78\,\% + (0.15 \times 2 + 0.25 \times 4)\,\% = 78\,\% + 1.3\,\% \approx 79\,\%$$

The overall estimate is about **79 %**. The obstacles of the Simulation belong to phase 1, which was already counted as complete; they close part of what its row below still listed. The hardware-proven figure (about 25 %) does not change: the link to the real robot is one more thing that waits for a real board.

v9.3 is a test version about choosing and looking up hardware, not a new area of the roadmap: more driver boards in the catalog, and a parts library with drawings and data sheets. It adds a little to phase 4 (the catalog of the studio: 65 to about 67), which is 0.3 % of the whole, so the estimate stays at about **79 %**:

$$0.15 \times (67 - 65)\,\% = 0.3\,\%$$

No firmware was added: the 19 new drivers use the kinds of driver the library had. The hardware-proven figure (about 25 %) does not change: none of the new drivers was connected to a board.

v9.4 adds to two phases. The numbers are what is built, compiled and run on the PC against simulated parts; none of it has run on real hardware.

| Phase | v9.3 | v9.4 | Why |
|---|---|---|---|
| 3 Embedded integration | 75 | 80 | library 0.7.0: a stepper driver set up over SPI (TMC5160), RC servos on a PCA9685 board, DYNAMIXEL servos on a serial line, a DC bridge with three pins, four more encoders; the ESP32 part of the library runs in a test on the PC, which found a watchdog fault |
| 4 Universal hardware | 67 | 69 | eight of the eleven parts that were to read about can be used; the DC bridge with three pins and the AS5048A on every board; the size estimate for the 32 KB boards follows 85 compiled sketches |

$$79.3\,\% + 0.3\,\% + (0.20 \times 5 + 0.15 \times 2)\,\% = 80.9\,\% \approx 81\,\%$$

The overall estimate is about **81 %**. The hardware-proven figure (about 25 %) does not change: v9.4 adds more that waits for a real board. Its watchdog fix is the one thing that matters for the first real test with an ESP32: libraries up to 0.6.1 can set the motors to idle by mistake.

v9.5 puts what was there in another place and adds one thing to phase 5: a motor is set up and tested by itself, its configuration is saved with the gains that were tuned, and it goes on a joint of the robot with one button. Phase 5 goes from 80 to about 81, which is 0.15 % of the whole, so the estimate stays at about **81 %**:

$$80.9\,\% + 0.15 \times (81 - 80)\,\% = 81.05\,\% \approx 81\,\%$$

No firmware was added: the library is 0.7.0, the same files. The hardware-proven figure (about 25 %) does not change: the box was tried with the simulated board only.

v9.6 improves existing phases rather than adding a new control capability. The weighted score and physical-hardware estimate therefore carry forward from v9.5.

These are engineering estimates, not measurements. Earlier in the project I rounded v7 to "about 40 %"; the weighted table gives 43 %.

**Verified on real hardware:** much less. Everything from the hardware side (v5–v7.1) has been tested with the simulated board and compiled for ESP32 / ESP32-S3 / ESP32-C3 (Arduino core 2.0.17), but not yet run on a real MKS ODrive Mini, stepper or DC motor. Counting only what is proven on hardware, the project is closer to **25 %** (v7.2 and v7.3 add no hardware features; v7.4 adds RC servo support and wiring checks, still untested on real hardware, so this number does not change). v9 compiles the library for six Arduino AVR boards and an STM32 as well, and adds homing and Bluetooth: all of it still waits for a real board.

### What is still missing for each phase
| Phase | Missing |
|---|---|
| 1 | Collision avoidance inside the IK and for linear moves (joint moves and programs go around a collision since v7.9, and around the **obstacles of the work cell since v9.2**: boxes, posts and balls, typed in, not yet taken from a CAD file; the project file is done in v7.9 and is a ZIP with the CAD and the code, with autosave, since v8) |
| 2 | Other links: UDP, WebSerial, CAN adapters (USB serial and, since v7.9, TCP are implemented; TCP is tried against the simulated board only; since v9 Bluetooth comes in as a COM port of the PC) |
| 3 | Test on real hardware, now also the Wi-Fi link and the current reading of 0.5.0 and the home switches and Bluetooth of 0.6.0; integrate the custom closed-loop stepper PCB; ESP32 core 3.x compile test; a current sensor for ESP32-driven motors (**v9: limit-switch homing and the Bluetooth link, compiled and simulated**); **v9.1: the code for the boards that are not an ESP32 runs in a test on the PC against simulated hardware, and library 0.6.1 fixes what that found**; **v9.4: the hardware of 0.7.0 waits for the real parts too (TMC5160, PCA9685, DYNAMIXEL, the DC bridge with three pins, AS5048, TLE5012B, AMT21); the ESP32 part of the library runs in a test on the PC as well, and 0.7.0 fixes the watchdog fault that found**; field-oriented control for a brushless motor on pins |
| 4 | Compile and try the boards that were not compiled for v9 (Pico, Uno R4, SAMD, Due, Teensy, ESP8266, Nano Every, ESP32-C6); test on real boards; built-in CAN of the STM32, Teensy, Uno R4 and Due; hardware set from the website and Wi-Fi on boards that are not an ESP32; binary protocol option (**v9: library 0.6.0 on Arduino Uno / Nano / Pro Mini / Mega / Leonardo / Micro and the STM32F103, and a catalog of 26 boards in the studio**; v7.4 adds the data-driven driver / architecture catalog: hardware abstraction on the studio side); a move command for all joints in one message, so that boards with a 64-byte serial buffer cannot be overrun (found in v9.1); firmware for the parts that are still to read about: CAN-FD (moteus), field-oriented control on the board (SimpleFOC boards), a drive with its own firmware (B-G431B-ESC1); the new hardware of 0.7.0 on boards that are not an ESP32 (**v9.3: 35 driver boards in the catalog, 19 of them new on the kinds of driver the library had, and a parts library with drawings and data sheets; v9.4: library 0.7.0 drives eight of the eleven parts that were to read about, and the parts have photographs**) |
| 5 | Frequency-response (Bode) test, auto-tuning that runs by itself, gain suggestions for ODrive loops, filters that run on the board; a move of all joints that is timed on the board (**v9.2: the Simulation drives the board, a pose or a program, one joint at a time with a speed limit; tried with the simulated board only**) (v7.9 adds filters on the graphs, identification of the motor with PID gains for ESP32-driven DC motors, current / torque telemetry, and recordings) |
| 6 | A robot with branches or closed loops from an assembly (v7.10 takes one chain from the base to the tool), sub-assemblies that can be opened, configurations, several components selected at once, mirror, a pattern that can be changed after it was made (**v9.2: the assembly workspace as a CAD program, with patterns, copies, a move triad, exploded and section views, measure, mass properties and a bill of materials**), parts deeper than the first level of a STEP file, width / symmetric / cam / slot mates, exact (not mesh-based) interference and clearance, xacro, ros2_control and MoveIt configuration, commands from ROS 2 to the motors, a test against a real ROS 2 system (**v7.9: mates on edges, points, balls and cones; tangent, gear and range mates; interference check; mass; URDF with STL meshes and inertia; a ROS 2 description package; joint states to ROS 2 through rosbridge**; joints are read from the mates since v7.8; URDF import / export and STL / DAE / glTF meshes are done in v7.2; continuous / fixed joints and gripper fingers export since v7.3; STEP assembly import with components attached to links since v7.4 beta) |

---

## 3. Version by version

### v1 – `robot_visualizer.py` (6-DOF arm visualizer)
**Capabilities**
- 6-DOF industrial arm in a Three.js 3D view, served by Python's built-in `http.server`.
- Python math engine: transformation-matrix chain matching the 3D meshes; **damped least-squares (DLS) inverse kinematics**; REST API `/api/ik`.
- FK mode (joint sliders) and IK mode (target position); demo paths: 3D Lissajous, Orbital Circle, Inspection Box.
- Glass-style UI with a live HUD (TCP position, joint values).

**Fixes / changes**: first version.

### v2 – `robot_visualizer_2.py` (multi-robot)
**Capabilities (new)**
- **4-DOF SCARA** assembly robot next to the 6-DOF arm; `/api/ik` dispatches to the selected robot's solver.
- Pick & Place Box demo path (replaces Inspection Box).

### v3 – `robot_visualizer_3.py` (themes)
**Capabilities (new)**
- Dual kinematics engines named explicitly: DLS for the 6-DOF arm, **analytical solver for the SCARA**.
- **Dark / light theme engine** for the UI and the 3D environment.

### v4 – `version 4\robot_visualizer_4.py` (geometry rebuilt)
**Capabilities (new)**
- `ROBOT_GEOMETRY` is the single source of truth: meshes are built from the same link lengths, offsets and joint limits the solvers use.
- **Live interference check**: self-collision, base and floor.
- REST API: `GET /api/config`, `POST /api/ik`, `POST /api/fk`.
- 6-DOF IK keeps the tool pointing down; SCARA IK chooses the feasible elbow branch closest to the current pose.

**Geometry conflicts fixed**
- SCARA: the suction-cup tip was drawn 285 mm below the solved TCP – the tool now sits exactly on the TCP.
- SCARA: links 1 and 2 were coplanar and passed through each other – link 2 now rides on top with a bearing gap.
- SCARA: the quill shaft detached from the arm at long strokes – the spline shaft now runs through a nut housing.
- SCARA: minimum reach ignored the ±140° elbow limit – IK respects it.
- 6-DOF: the gripper fingertip did not reach the tool length – it now ends on the TCP.
- 6-DOF: the forearm passed through the upper arm – the upper arm is a twin-plate yoke, and the hubs have running gaps.
- 6-DOF: IK solutions could go into the pedestal or the floor – base keep-out and reachable shell added.
- The frontend only calls the IK server when the target changes.

### v5 – `version 5\` (DC_LAB Robotic Studio, hardware connection)
**Capabilities (new)**
- **Start screen** "DC_LAB Robotic Studio" with two independent workspaces: *Simulation / Visualization* and *Hardware connection*. Simulation works without any hardware.
- **Python backend** (aiohttp, one port) with **WebSocket** messages `{type, id, payload}`.
- **USB serial discovery**: port list with plug/unplug events and board hints from the USB VID/PID (display only – nothing depends on the board type). Connect / disconnect at any baud rate, raw text log.
- The v4 visualizer is served **unchanged** at `/simulator`, with a "← Studio" back button injected when it is served.
- **Hardware control**: choose the microcontroller (ESP32 / S3 / C3), link, CAN transceiver, pins, the ODrive CAN ID and the encoder of every joint; pin checks (reserved, input-only, strapping, used twice); **Send to board** or **Generate Arduino sketch**; live joints with Enable / Move / Zero / **STOP (Esc)**.
- **DCLabRobot 0.1.0** Arduino library: ESP32 built-in CAN (TWAI) + ODrive CANSimple, AB quadrature / AS5047 / AS5600 encoders, web configuration stored in flash, telemetry, faults, 500 ms watchdog, STOP.
- Protocol: JSON line frames with CRC16, HELLO handshake with capabilities, ACK/NACK, 200 ms heartbeat.

**Fixes / changes**: added the back button to the visualizer page (without changing the visualizer file).

### v6 – `version 6\` (robot model, MCP2515, simulated board)
**Capabilities (new)**
- **Robot model panel** beside Hardware control: 6-DOF / SCARA / custom robots, revolute and prismatic joints (up to 8), **D-H parameter table**, simplified 3D robot with frames, **kinematic diagram** (side / front / top, standard symbols), end-effector pose and $T_0^n$ matrix.
- Joint selection is shared between the hardware table, the 3D view and the diagram; modes **Manual**, **Follow encoders** (the model moves with the real joints), **Demo**.
- **DCLabRobot 0.2.0**: **MCP2515 SPI CAN modules** (`CanBus::mcp2515(cs, bitrate, crystal)`), example `05_MCP2515_ODrive`, larger serial buffer.
- **Simulated board** (`tools/simulated_board.py`): speaks the real protocol, so the whole studio can be tried without hardware.
- Double-click launchers `Start Studio.bat`, `Start Studio (simulated board).bat`.

**Fixes / changes**
- MKS ODrive Mini notes corrected: one motor per board (axis0); park the unused axis1 on a free CAN ID.
- Telemetry no longer delays CAN reading (bigger send buffer).

### v7 – `version 7\` (Motor lab, motors without CAN)
![Motor lab](version%207/docs/motor-lab.png)

**Capabilities (new)**
- **Motor lab** page (`#/lab`):
  - Live graphs from the board's own clock: Position (target vs actual), **Encoder compare**, Velocity, Error & PID output; time window, pause, record all joints to CSV, CSV export.
  - **Motor encoder vs joint encoder comparison**: difference graph, XY plot, mean offset, RMS / max difference, **backlash**, **drift** (slip / missed steps), **gear-ratio check**, tracking error.
  - Move tools: go to an angle, jog, test patterns (back-and-forth, sine, triangle).
  - **Advanced: live PID gains** (ESP32 PID or ODrive), Apply / Save / Copy as code; **step-response test** with rise time, overshoot, settling time, steady-state error, IAE, tuning hints and an overlay of earlier runs.
- **Hardware without CAN**: Step/Dir stepper and DC motor on an H-bridge driven straight from ESP32 pins; motor encoder on the motor shaft; PID on the ESP32; which encoder the PID follows (motor or joint); speed, acceleration and stall (following-error) limits. Up to 4 per board, can be mixed with ODrive joints.
- **DCLabRobot 0.3.0** (protocol 2, backwards compatible): `LocalMotor` with a 1 kHz PID, trapezoid motion profile, following-error fault; two encoders per joint; `GET_GAINS` / `SET_GAINS`; extended telemetry `[pos, vel, state, err, flags, motor_side, joint_enc, target, output]`; examples `06_StepperClosedLoop`, `07_DCMotorPID`.
- Simulated board extended with stepper / DC / ODrive physics and 0.69° gearbox backlash.

**Fixes / changes**
- Gear-ratio check gave false alarms during fast moves: the fit now separates backlash, encoder delay and acceleration effects (and skips the acceleration term when it cannot be told apart from position, e.g. a pure sine).
- The telemetry rate is chosen from the baud rate (115200 baud is too slow for 100 Hz with 6 joints); the board skips frames instead of blocking its control loop and reports them (`tdrop`).

### v7.1 – `version 7.1\` (Calibration wizard)
![Calibration wizard](version%207.1/docs/calibration-wizard.png)

**Capabilities (new)**
- **Calibration wizard** (`#/calibrate`, **Calibrate** button in Hardware control), one joint at a time, changes applied live and saved at the end without a restart:
  1. **Wiring** – turn the joint by hand; each encoder must see it.
  2. **Direction** – open-loop test for ESP32 motors (finds a reversed motor, motor encoder or joint encoder), small closed-loop move for ODrives, then a check by eye of the positive direction.
  3. **Gear ratio** – measured with the joint encoder (±15° back-and-forth) or with a protractor.
  4. **Zero & limits** – permanent zero with an absolute joint encoder, otherwise a **power-on pose**; limits from the two ends with a margin.
  5. **First tuning** – automatic small step tests that adjust kp / pos_gain (and ki for PI loops).
  6. **Save** – stored on the board; **Copy as sketch code** for sketch-configured boards; joints marked "✓ calibrated" in Hardware control and the Robot model.
- **DCLabRobot 0.3.1**: `TEST_DIR` (open-loop direction test), `SET_CAL` (live calibration + save), `ZERO` with a value, stored joint-encoder zero (`Encoder::setZeroOffset`), power-on pose (`Joint::home`), automatic alignment of the motor side to an absolute joint encoder at startup and at every enable.
- Simulator option `--miswired` (reversed stepper + real belt ratio 5.2, reversed joint encoder, reversed DC motor encoder) and `--calibrate`; launcher `Start Calibration wizard (simulated, miswired).bat`.

**Fixes / changes**
- **Step test** now measures the signal the controller really controls (the motor encoder for a motor-encoder PID) in the same frame the position commands use; the joint-encoder response is reported next to it. Before, the gearbox backlash made good tunings look "not settled". This also improves the Motor lab step test.
- **Auto-tune** for PI loops lowers ki first when there is overshoot (lowering kp only removed damping); if no clear optimum is found it keeps the best run.
- The tuner first moves the joint where the test steps fit inside the limits (clamped steps never "arrived").
- Sent configurations now keep the calibration (offset, encoder zero, power-on pose), and generated sketches include it.

### v7.2 – `version 7.2\` (Robot platform + Simulation 2.0)
![Simulation 2.0](version%207.2/docs/sim2-6dof-light.png)

**Capabilities (new)**
- **Robot Platform** (`frontend/js/platform/`) in three layers:
  - *Robot Model System*: `RobotDescription` with the URDF structure (links, joints, origins, axes, limits, mimic, materials); **URDF parser and exporter**; **mesh loader** (STL, OBJ, Collada, glTF/GLB, matched to `package://` paths); **joint hierarchy** for serial and branched robots.
  - *Rendering Engine*: **CAD-style model** generated from the D-H parameters (pedestal, motor housings with bolt circles, link plates, columns, linear axis, gripper), physically based materials, studio lighting, soft shadows, outline edges, perspective / orthographic camera with Iso / Front / Right / Top views, picking, selection glow, frames, PNG export.
  - *Simulation 2.0*: FK on the joint tree, **DLS inverse kinematics** with restarts and soft orientation for robots with fewer than 6 axes, joint limits, **trajectories** (synchronised joint moves, straight-line moves, programs with speed / dwell / loop).
- **Simulation 2.0 page** (`#/sim2`, `Start Simulation 2.0.bat`, `--page sim2`): robots from the Robot model panel or a URDF (files, folder or the demo), joints, IK with a draggable 3D target, programs with tool path, view tools; mirror mode shows the Robot model panel's pose (also live encoders), read-only.
- The **Robot model panel** now draws with the same CAD renderer.
- Sample robot `frontend/samples/urdf/dclab_demo_arm/` (URDF + 2 STL meshes).

**Changes / decisions**
- The v4 simulator was **not merged**: it is monolithic (web page inside a Python string, geometry hard-coded per robot type, no URDF). It stays as the *Classic simulator*; Simulation 2.0 replaces it in the new architecture. The Robot model panel was merged (its D-H model is one input of the platform).
- Fixed during testing: IK from a singular (fully stretched) start pose now succeeds through restarts; 4-axis arms no longer fail when asked to keep the tool orientation; the default end effector prefers links named `tool0` / `tcp` / `flange`; the camera re-frames when the robot type changes.

---

### v7.3 – `version 7.3\` (Robot Builder)
![Robot Builder](version%207.3/docs/v7.3_robot_builder.png)

**Capabilities**
- **Robot Builder** page (`#/builder`, start screen → *Robot Builder*): template cards (6-DOF, SCARA, Custom, **Cartesian, Cylindrical, Polar, Desktop 3-axis, Pan-tilt camera**), a build list of slots (Base → joints → End effector → Paint) with **+ insert**, drag-to-reorder, duplicate, delete, a live CAD preview (turntable, click a part to select it, *Test part*, *Demo*), stat bars with ▲/▼ change indicators (DOF, reach, horizontal reach, vertical range), validation notes, undo / redo (Ctrl+Z / Ctrl+Y), Save / Load robot JSON.
- **Joint types**: Revolute, **Continuous** (endless, slip-ring housing), Prismatic, **Fixed** (brackets, offsets, tool mounts – no motor). Up to 8 moving + fixed = 12 parts.
- **Modules**: spherical wrist (3R), 2-axis wrist, universal joint, linear lift, XY gantry, and single joints.
- **End effectors** with a real TCP: flange, parallel gripper, 3-finger gripper, vacuum cup, electromagnet, welding torch, spindle, pen, camera; tool length slider; grippers get an opening slider and become prismatic finger joints (mimic) in the description / URDF.
- **Base & mount**: pedestal, floor plate, riser column, none; floor / **wall / ceiling** mounts with height – frame {0} moves, so FK, IK, the diagram and URDF all include it.
- **Look**: link style (machined plate, round tube, T-slot beam), linear-axis style (linear rail, telescopic, quill), per-joint housing colour and size, robot paint (housing / link / tool colours, metallic / matte / gloss, quick schemes).
- Robot model panel: C / F in the D-H table, fixed joints skipped by the sliders and by Hardware control, gripper slider, TCP readout.
- Simulation 2.0: **collision check** (self + floor, capsules measured from the CAD parts / URDF meshes, red highlight, moves checked in advance), **workspace** point cloud, **tool jog pad** (world / tool frame, hold to repeat), **Charts** tab (joint positions / speeds, tool speed, CSV), program save / load.
- Builder: Move-joints mode (drag parts), pose sliders, camera view buttons; turntable off by default; pan-tilt heads drawn with a U-yoke.
- Hardware page: every panel opens / closes, Open all / Close all, remembered.

**Fixes**
- Prismatic joints were drawn as long spline shafts hanging to the floor (custom robots): now an extrusion rail on the parent link and a carriage on the moving link, clamped above the base.
- Extrusion beams were mirrored (wrong side of their origin).
- Template tools pointed the wrong way (custom arm gripper upwards, desktop pen sideways); cartesian TCP sat on the floor; SCARA vacuum reached 20 mm below the floor.

### v7.4 – `version 7.4\` (hardware architectures)
![Joint hardware & wiring](version%207.4/docs/v7.4_wiring_stepper_a4988.png)

**Capabilities**
- **Joint hardware & wiring** panel in Hardware control: architecture (CAN driver / MCU-controlled driver / direct motor module / encoder only) → motor type (BLDC, stepper, DC, RC servo) → compatible driver → pin mapping → power & settings → checks → wiring diagram.
- **Data-driven catalog** (`frontend/js/hw-arch.js`): ODrive / MKS ODrive Mini, A4988, DRV8825, TMC2209, TB6612FNG, DRV8871, MD10C, L298N, BTS7960, SimpleFOC Mini (planned), SG90, MG996R, generic servo - each with its firmware path, signals, tie-offs, logic and supply limits and the source of the data.
- **Validation**: incompatible combinations (no bare motor on MCU pins), firmware support, required pins, pin capabilities (input-only, flash, strapping), conflicts across joints, logic level (level shifter for 5 V buffers), motor supply range, servo pulse limits.
- **Wiring diagrams** generated from the selection: logic, PWM, CAN, feedback, logic power, motor power, phases and ground drawn separately; unmapped pins dashed.
- **DCLabRobot 0.4.0**: RC servos (`LocalMotor::servo`, `drv.type = "servo"`, capability `servo`); simulated board updated.
- Docs: `version 7.4\docs\ADDING_HARDWARE.md` (how to add a driver, motor type, firmware path or controller).

**Compatibility**: v7.3 configurations migrate to generic entries and send exactly the same board configuration (tested); the ODrive + CAN workflow is unchanged.

### v7.4 beta – `version 7.4 beta\` (STEP import, refined 3D model)
![STEP import in the Robot Builder](version%207.4%20beta/docs/v7.4beta_step_import.png)

**Capabilities**
- **STEP import** (Robot Builder → *3D model* slot): a `.step` / `.stp` assembly is read in the browser (OpenCascade compiled to WebAssembly, bundled in `frontend/vendor/occt`, works offline, nothing is uploaded) and drawn **instead of the generated parts**.
- Every CAD component is **attached to a link** (base, a joint's link, the tool, a gripper finger) and moves with its joint. Attachment is automatic (names such as `base`, `link_3`, `J5`, `finger`; otherwise position along the arm) and can be corrected per component; a component can be hidden.
- Placement tools: up axis (Z or Y), turn about the vertical axis, move, *Centre on the floor*, scale. Links without CAD can keep their generated parts.
- The same CAD is used in the **Robot model** panel, the **Robot Builder** and **Simulation 2.0** (IK, programs, collision check from the CAD bodies). It is kept in the browser (IndexedDB), so it is still there after a reload.
- Sample assembly `frontend/samples/step/dclab_6dof_arm.step` (10 components, 44 bodies) written by the project's own STEP writer (`frontend/js/platform/model/step-writer.js`, `tools/make_sample_step.mjs`).
- **Generated model refined**: bevelled / rounded blocks instead of sharp boxes, cooling fins and a bearing seam on the motor housings, cover screws on the link plates, connector box on the pedestal.

**Limits (why it is a beta)**
- The CAD must be exported at the **home pose** (all joints at 0) and its joint axes must sit on the axes of the robot built in the Robot Builder. **Joints are not detected from the CAD.**
- Tested with the bundled sample and the public CAx-IF `as1` reference assembly, not yet with a large SOLIDWORKS robot assembly. Big files take time to read and are heavy to draw.
- The CAD is not yet written into the URDF export (the URDF still gets the primitive shapes).

**Compatibility**: without a STEP file everything behaves as in v7.4. Server version 7.4.1-beta, capability `step_import`. Firmware and Arduino library unchanged (0.4.0).

### v7.5 – `version 7.5\` (robot design refresh, Robot Builder gallery)
![Robot Builder in v7.5](version%207.5/docs/v7.5_robot_builder.png)

**Capabilities**
- **Generated robots redesigned** (all templates and custom robots): tapered **cast arm** bodies with a service cover, accent stripe and bearing caps instead of flat plates; tapered arm tubes with a flange and accent ring; motor housings with rounded shoulders, an accent end cap and an accent ring at the output; ribbed pedestal.
- **Accent colour** in the robot style and a new default look (blue / white / orange, gloss). Saved robots keep their colours.
- **Floor**: shader grid that fades with distance, major lines every 5 cells, soft light under the robot. Selection highlight is amber and gentler.
- **Robot Builder**: template **gallery with pictures** (ready-made WebP files in `frontend/assets/templates`, refreshed with `tools/make_template_pictures.py`); *Look & size* slot with 8 schemes, robot-wide **arm body** (cast / plate / tube / beam), accent swatches and **robot resize** (-50 % ... +100 %, one undo step); **snapshot** (PNG) button.
- **Fix (8 Dec 2026)**: an imported 3D model (STEP) is now tied to the joint chain of the robot it was attached to. Before, a model kept from v7.4 beta (e.g. the sample 6-axis arm) was drawn on every robot, including the SCARA and the gallery pictures. Other robots now show their generated parts, the *3D model* slot says *made for another robot*, and **Use it on this robot** re-attaches it.

**Compatibility**: kinematics, joint positions, URDF export, firmware and the Arduino library are unchanged. The cast arm is as wide as its joint housing (about 16 % wider than the old plate, same thickness), and Simulation 2.0 measures its collision capsules from the drawn parts, so they are slightly larger with the cast arm. The 7.4 plate look is still available (*Arm body → Machined plate*). Server version 7.5.0.

---

### v7.6 – `version 7.6\` (robots redrawn from scratch)
![v7.5 and v7.6 side by side](version%207.6/docs/v7.6_before_after.png)

**Capabilities**
- **Part generator rewritten** (`frontend/js/platform/render/geometry.js`); all templates and custom robots are drawn from new parts.
- **Rotary joints**: a *joint module* (body, lid in the joint colour, dark seam, rotating collar) where the joint is reached along its axis; a *fork and eye* (fork with motor pod and bearing cover, the child pivots between the cheeks) where it is reached from the side; one module *through both arm eyes* for a planar elbow (SCARA). Modules are larger and taper toward the tool.
- **Linear joints**: *linear module* with carriage (default; the Cartesian template is a cantilever XYZ robot), new *column + collar* (Cylindrical lift), *sliding boom* through a sleeve (Polar; the old *Telescopic*), *quill* (SCARA). Templates choose a fitting style; a joint's own choice wins.
- **Links, bases, tools**: soft cast arm with a slim accent line, flared tubes, smooth pedestal on a dark foot ring, rounded floor plate, tapered gripper jaws, camera hanging in the tilt fork.
- **Colours**: body (shells, tubes, arms) / joints (lids, motor pods, carriages) / accent (rings, stripes); the 8 quick schemes were retuned.
- **Camera** frames the corners of the drawn parts instead of a bounding sphere, so the robot fills the view in the builder, the Robot model panel and Simulation 2.0. Gallery pictures rendered again.

**Changed for the tools**: `tools/make_template_pictures.py` waits for the studio before it opens the browser and prefers Chrome; fork cheeks describe themselves to the collision check with slim capsules (`userData.colliders`).

**Compatibility**: kinematics, joint positions, limits, URDF export, firmware and the Arduino library are unchanged. A robot saved in v7.5 keeps its colours, but its *housing* colour now paints only lids, motors and carriages. The parts are larger, so Simulation 2.0 finds a self-collision in more poses of the 6-DOF arm and the Polar robot (sampled on 400 random poses: 61 % and 23 %, against 45 % and 9 % in v7.5); the other templates are within 2 points of v7.5. Server version 7.6.0.

---

### v7.7 – `version 7.7\` (Builder: ideas, assemblies, mates, saved builds, STEP)
![Builder in v7.7](version%207.7/docs/v7.7_builder_boat.png)

**Capabilities**
- **Builder** (`#/builder`): start from a plain-language idea (key-word reader, not an AI: boat, rover, crane, arm, catapult, windmill, house, chest; sizes, colours, numbers, extras) or one of 9 starters; the result is an **assembly** of connected parts. Palette of 20 parts; click a part to change parent, side, position, size, colour, material and movement (spins / hinge / slides, axis, pivot, limits, actuator). Play mode, build check, undo / redo, working draft kept in the browser.
- **Advanced Features**: component properties, assembly structure with parent selection, joint definitions with motion limits (import from a joint table or a URDF, export), **mates** (coincident, concentric, parallel, perpendicular, distance, angle) with a solver that reports met / free / conflicting, hardware axes.
- **Hardware Configuration**: the build's moving joints appear in Hardware control as axes and are mapped to hardware joints (`joint.axis`); unmapped axes get hardware joints in one click.
- **Saved Builds**: named builds as JSON files in `saved_builds/` (`/api/builds`, new `backend/builds.py`), listed on the Builder home with open / rename / delete; browser fallback when the backend is offline. Build files for import / export.
- **STEP export** of the whole assembly: one named, coloured product per part with an exact solid (planes, true cylinders, true spheres), nested as the parts are attached (AP214, mm). The STEP writer gained spheres.
- **Robot arm kit** (the Robot Builder of v7.3–v7.6, now `#/robot`): Save build, STEP (simple link solids) and *Edit as assembly*.

**Changed**: `#/builder` is the new Builder; links that meant the robot editor go to `#/robot`. `tools/make_template_pictures.py` opens `#/robot`.

**Limits**: the idea reader knows a fixed list of things; parts are simple solids; mates are solved part by part against the parent (no closed loops); STEP files were read back with OpenCascade, not opened in SolidWorks or Fusion; the Builder's 3D view does not follow live encoders yet. Server version 7.7.0.

### v7.8 – `version 7.8\` (Assembly workspace: STEP parts, mates, solver)
![Assembly workspace in v7.8](version%207.8/docs/v7.8_assembled_arm.png)

**Why**: the Builder of v7.7 turned out to be a block game ("build a boat"). What was wanted is an assembly tool for robot arms that works like SolidWorks: import STEP files, relate the parts with mates, let a solver place them. v7.8 rebuilds `#/builder` as that and keeps the parts of v7.7 that were useful.

**Capabilities**
- **Library** (left, folds away): *Import file* for one or several `.step` / `.stp` files; every part or first-level sub-assembly becomes a picture tile; a click places it (the first component is fixed); *Insert all at file positions* for a file with several parts.
- **Mate tool**: click a face on two components. Flat faces are planes, round faces are centre lines (found from the triangles of each CAD face, `cad/cad-parts.js`). Mates: **coincident, parallel, perpendicular, concentric, distance, angle, lock**, also against the planes and axes of the assembly origin. Preview before adding, value prefilled with what the parts measure now, flip alignment, other side, suppress, delete.
- **Solver** (`cad/mate-solver.js`): all mates of all free components are solved together (damped Gauss–Newton with finite-difference Jacobians, turning about the middle of the mated faces); it reports mates that cannot be met and the degrees of freedom left, and gets a part off the dead points (exactly parallel, exactly the wrong way round). A new mate moves only the part picked first with what hangs on it. Dragging a part solves on every mouse move.
- **Joints from the mates**: one free turn = revolute, one free slide = prismatic, with axis and point; name, limits and actuator per joint; **Play**; the joints go to Hardware control as axes (ids now belong to one assembly).
- **Assembly tree** (right, folds away): components with their state (fixed, held, joint, under defined, not mated, conflict), mates, joints, properties of the selection, hide / show.
- **Saved Builds** keep the STEP text, mates and joints (limit raised from 2 MB to 256 MB, summaries cached); the draft is kept in IndexedDB; **builds of v7.7 open** as assemblies of STEP parts with mates.
- **STEP export** (`cad/step-merge.js`): the entities of the source files are copied and only the placements change, so the geometry is exact; the result is a flat assembly with every component as an occurrence.
- Kept from v7.7: Save build, Save as copy, Continue, undo / redo, build check, Build file, URDF, the robot arm kit and its *Edit as assembly*.

**Fixed while testing in the browser**: STEP numbers written as `1e-7` (invalid, the reader dropped the entity); the file dialog import (a `File` has a `bytes` method in current Chrome); messages above the view moved the view under the mouse during picking (they now lie on the view); panels folded away left the view 14 px wide.

**Changed**: `views/build-hub.js` is removed (idea box, starters, block palette). `assembly.js` stays for the robot arm kit's hand-over and for opening v7.7 builds. New sample `frontend/samples/step/dclab_mate_kit.step` (six parts with a hub and a cap at every joint, `tools/make_mate_kit_step.mjs`). `Start Assembly.bat` opens the workspace, `Start Robot Builder.bat` the robot arm kit. Server version 7.8.0.

**Limits**: only flat faces and cylinders can be mated; no edges, points, cones, spheres, tangent, gear or limit mates; the importer shows the first level of a file's product tree; Play follows the tree (a closed loop is solved but not played) and does not check collisions; STEP files not in millimetres are exported with a note; the exported STEP was read back with OpenCascade, not opened in SolidWorks or Fusion; checked in headless Chrome with software rendering.

### v7.8.1 – `version 7.8.1\` (test version: tidier look, themes)
![Assembly workspace in v7.8.1](version%207.8.1/docs/v7.8.1_workspace.png)

**Why**: the v7.8 workspace worked but looked messy: eight buttons beside the name, eleven above the view, joints shown in two places, a page that scrolled. v7.8.1 is a trial of a calmer arrangement and of themes. **If it is liked it becomes v7.9; if not, `version 7.8` is untouched and work continues from there.**

**Changed (no new functions)**
- **Top bar** with all pages (Home, Assembly, Robot kit, Simulation, Hardware, Motor lab, Calibration) and the active page marked; "Back to start" links removed.
- **Themes**: 11 (Midnight, Graphite, Deep ocean, Forest, Aurora, Ember, High contrast; Daylight, Paper, Frost, Mint). A theme is six colours in `frontend/js/themes.js`; 40 CSS variables are derived from them and written to `frontend/css/themes.css` by `tools/make_themes_css.mjs`. `studio.css` uses the variables instead of fixed colours; the floor grid of the 3D views follows too. The choice is kept in the browser (`dclab-theme-id`; `dclab-theme` still holds dark / light).
- **Look**: Inter font, smaller radii, lighter headings, 40 px / 32 px buttons, drop-down menus (`initMenus` in `util.js`).
- **Assembly workspace**: fills the window; one command row (back, name, saved state, undo, redo, Play, Export menu, Save with Save as copy); Mate plus selection tools above the view, the rest in a View menu; right panel with Assembly and Joints tabs (the joints table below the view is removed); one status line with the build check as a button; states as a word with a dot.
- **Robot kit**: Load / File / STEP in one File menu; page links moved to the top bar.

**Limits**: the classic simulator (v4) does not follow the themes; diagrams and charts only switch dark / light; Motor lab and Calibration wizard were not looked at in every theme. Server version 7.8.1.

### v7.9 – `version 7.9\` (more CAD, control tools, smaller items)
![The Mate tool in v7.9](version%207.9/docs/v7.9_assembly_mate_tool.png)

Built on the look of v7.8.1. Library **DCLabRobot 0.5.0**, WebSocket protocol 5, server version 7.9.0.

**CAD side (Assembly)**
- **Edges and points can be mated**: the Mate tool has a pick filter (Faces, Edges, Points). The STEP reader gives triangles and faces only, so the edges are found again from the borders between faces and recognised as straight, round (circle fit) or curve; corners and centres of round edges are the points. Ball faces (centre) and cones (axis) are recognised (`cad/cad-parts.js`). In the 3D view an edge within 7 pixels or a point within 10 wins over the face behind it, unless something lies in front (`cad/viewport.js`).
- **New mates** (`cad/mate-solver.js`): **tangent** (round on flat, round on round, inside or outside), **gear** (two parts turn together, 1 : ratio, each measured on the part it hangs on), **range** for distance and angle (nothing pulls inside the range), and coincident / distance for points. An angle of 0° or 180° is now written as "in line", so it holds.
- **Joints from the new mates** (`cad/cad-model.js`): a range mate that follows a joint one to one gives the joint its limits; a gear makes the later joint a follower (URDF `mimic`, no hardware axis, no slider in Play).
- **Interference** (`cad/interference.js`): a tree of boxes per part; corners, edge pieces and the centre of one part are tested for being inside the other (signed crossings of three rays) and deeper than the tolerance, which is the measured height of the flat pieces on the round faces of the two parts. Shown in red, listed in the build check, checked in every pose of Play. About 2–10 ms for the sample arm.
- **Mass** (`cad/stl.js`): volume, centre of mass and inertia from the mesh (signed tetrahedra), for six materials.
- **Exports** (`cad/robot-export.js`, `cad/zip.js`): URDF with one STL per part in metres, collision boxes, mass and inertia; a ROS 2 description package (package.xml, CMakeLists.txt, launch file, RViz setup, README). Both as a ZIP written in the browser.
- **ROS 2 bridge** (`backend/ros_bridge.py`, Hardware page): `sensor_msgs/JointState` to rosbridge_server, from the board's telemetry or from Play in the Assembly, at most 50 a second, reconnects by itself. It only sends joint states.
- The interference check found an overlap in the sample kit of v7.8 (wrist shaft 6 mm inside the forearm hub); the kit was corrected.

**Control tools (Motor lab)**
- **Filters** on the graphs (`filters.js`): low-pass (Butterworth, forward and backward, so no lag), median, average; gaps stay gaps; also a Kalman speed estimate and the strongest oscillation of a signal as functions.
- **Current and torque**: the tenth telemetry value is the motor current of an ODrive (A); with the torque constant typed in, the torque at the joint is drawn too.
- **Identify** (`sysid.js`): the closed loop as a second-order system (natural frequency, damping, bandwidth, phase margin), the motor as gain + time constant + dead time + offset by comparing simulated and measured **position**, and PID gains by placing the three poles of the loop, held back by the dead time and by the motor's own speed. On the simulated board the suggested gains took a 10° step from 5.9 % overshoot / 242 ms to 1.5 % / 143 ms.
- **Recordings** (`backend/recordings.py`): windows and step tests as JSON files with CSV download.
- Fixed on the way: the step-test button was freed by a status message while a test ran; the step history crashed for an ODrive whose gains were never set.

**Smaller items**
- **Network link** (`backend/devices/transports/tcp_transport.py`): the Hardware page connects to `host:port`. Firmware 0.5.0 has `DCLabWiFi.h` (`WiFiLink`, station or access point, TCP port 3333, USB stays as fallback, the watchdog covers it). The simulated board can wait on a TCP port (`--tcp 3333`).
- **Project file** (`project-file.js`): robot model, hardware draft, calibration progress, assembly draft with STEP text, programs and settings in one JSON; opening replaces them and reloads the page.
- **Way around a collision** (`platform/sim/planner.js`): RRT-Connect in joint space with corner cutting, one plan through the via poses inside the joints' speed limits; used by Go to pose, Home, Joint move and programs when *Avoid* is on.

**Limits**: the Wi-Fi link and the current reading are compiled and simulated, not tried on a board; the bridge and the ROS 2 package were not tried with ROS 2; interference is mesh-based with a tolerance; gain suggestions are for ESP32-driven DC motors only and come from a model; the planner knows the robot and the floor only.

### v7.10 – `version 7.10\` (the Assembly is the Custom robot)
![The Hardware page with a robot built in the Assembly](version%207.10/docs/v7.10_hardware_robot_model.png)

Asked for: merge the Assembly with the custom robot build, and show the robot built in the Assembly in the hardware configuration. Library and protocol unchanged (DCLabRobot 0.5.0, protocol 5), server version 7.10.0.

**What it does**
- **Use as robot** in the Assembly (top bar and Joints tab) makes the assembly the studio's **Custom robot**. It then shows in the Robot model panel of the Hardware page, in Simulation 2.0 and in the Robot kit, drawn from its own STEP parts.
- **Hardware joints**: every driven joint gets a hardware joint in Hardware control, linked both to the robot joint and to the assembly joint. An existing setup is kept: the joint that already drives the axis, else one with the same name, else the one that drove the robot joint with the same number; the rest is made new; what is left over stays unlinked.
- **Linked**: while the studio's robot is this assembly, a change in the assembly (mate, part, joint name, limit) reaches the robot after half a second. The top bar shows *Is the robot*.
- **Robot kit**: a tile *From STEP parts* beside *Custom*, with a picture of the robot. Joint and base slots of such a robot are read-only and point to the assembly; an end effector from the kit can be added. *Turn into a kit robot* (kit) or *Detach from the assembly* (Hardware page) cuts the tie and makes it a plain custom robot.

**How it is built**
- `cad/assembly-robot.js` (new, no DOM):
  - `dhFromAxes`: D-H frames on a chain of joint lines. The z axis of a frame keeps the direction of the joint in the assembly, so joint values, zero and limits are the same on both sides. Lines that cross, are parallel (also opposite), lie in one line or are skew each have their rule; the tool frame sits at the far end of the last part.
  - `robotChain`: the longest chain of joints from a fixed part; every component gets the link it moves with (rigid parts go with the part they hang on).
  - `assemblyToRobot`: the D-H model, the parts baked at rest in robot coordinates (one mesh per colour), which link carries which part, and remarks for what cannot come along (side branches, loose or unconnected parts, missing geometry, limits the wrong way round). Numbers a hair off a round value (solver tolerance) are rounded to it.
  - `planHardwareJoints`: which hardware joint drives which joint (pure, tested).
- `kinematics.js`: `base.frame` (frame {0} as a matrix instead of a mount), `joint.follows` (gear follower: `q = ratio × q` of its leader), `model.assembly` (which assembly it came from); followers do not count against the 8-joint limit.
- `platform/model/description.js`: a follower is a `mimic` joint, so Simulation solves IK without it and the URDF carries it.
- `cad-store.js`: parts from an assembly belong to that robot only. `cadMatches` asks for the same assembly and the same joint geometry (a short hash), so a robot with edited lengths is never drawn with parts that do not fit.
- Views: `assembly-workspace.js` (button, link, messages, robot picture), `robot-model.js` (note, read-only D-H table, followers), `hardware-control.js` (linking, axis map sets the robot joint too), `robot-builder.js` (tile, read-only slots, guard against edits that would move the joints away from the parts), `simulation2.js` (note).

**Checked**
- `tests/assembly_robot.test.mjs` (new): 240 random chains of joint lines against a direct calculation; the 5-axis sample kit converted and every drawn vertex compared with Play in 18 poses (within 0.002 mm); gear follower; made-up assemblies with slides, brackets and a side branch; base frame; hardware-joint plans. **27 suites, all passing.**
- Headless Chrome: sample kit and the saved build *Sample arm* through the whole flow, an existing hardware setup taken over (5 linked, 1 left), sent to the simulated board and followed by its encoders, changes arriving from the assembly, reload, gear follower, kit tool, another template and back, detach and link again. No page errors.

**Limits**: one chain only (side branches stay still); at most 8 driven joints; the tool axis is the axis of the last joint; the parts live in the browser and are not in the project file (opening the assembly once brings them back); not tried on a real board.

### v8 – `version 8\` (projects: one ZIP for the whole robot, continue, autosave)
![The start page of v8](version%208/docs/v8_home.png)

Asked for: save the whole thing from the hardware configuration as a ZIP with the CAD, the code and whatever else helps; show on the start panel which robot is being worked on and whether it is configured yet; continue from a save there; autosave. Library and protocol unchanged (DCLabRobot 0.5.0, protocol 5), server version 8.0.0.

**What it does**
- **Save project** on the Hardware page (a project bar under the title), on the start page and in the Project menu (*Save as…*, *Download .zip*). The save is `<name>.dclab.zip` in the studio's `projects` folder.
- **In the ZIP**: `cad/` (the assembly as one STEP file with exact geometry, and every imported STEP file; for a Robot kit robot its link shapes as STEP), `code/` (the Arduino sketch written from the hardware configuration, the web-configured sketch, the board configuration, the DCLabRobot library, a README), `hardware/` (configuration, joints and pins as CSV, calibration progress), `robot/` (D-H model as JSON and CSV, a URDF, one STL mesh per part when the robot is drawn from CAD), `simulation/` (programs), `studio/` (the drawn parts), `project.json`, `manifest.json`, `preview.jpg`, `README.txt`.
- **Start page**: the robot of the studio live in 3D, where it came from, and four steps with a tick or a to-do: robot chosen, hardware configured, configuration on the board, calibrated. One line sums it up ("Configured, not on the board yet").
- **Continue from a save**: the list of saved projects with picture, date, size and set-up dots; *Continue*, download, delete; *Open a save file* for a ZIP from the disk (a `.json` project of v7.9 / v7.10 still opens). After continuing, the robot is there with its parts: no STEP file is read again.
- **Autosave**: on / off and 1 to 30 minutes on the start page. It writes `<name>-autosave` beside the save, only when something changed.
- "Changes not saved yet" is shown on the Hardware page, the start page and in the Project menu.

**How it is built**
- `backend/projects.py`: list, store, read, picture and delete of ZIP files; what the list shows comes from `manifest.json` inside the ZIP (remembered until the file changes), so a ZIP copied in by hand is listed too; files are written to a temporary name and renamed.
- `cad/zip.js`: `zipPack` deflates every file that shrinks (the browser's CompressionStream) and `unzip` reads stored and deflated entries; the stored-only functions of v7.9 stay.
- `project-package.js` (no DOM): `buildPackage` makes the list of files from what it is handed, `readPackage` turns the files back into a project (STEP text back into the assembly, the drawn parts back into typed arrays). The STEP text is in the ZIP once (`cad/parts`), not a second time in `project.json`.
- `project-status.js` (no DOM): the four steps from the robot model, the hardware configuration and what was last sent to the board (a short hash of the board configuration, written by Hardware control on *Send to board* and *Read from board*).
- `project-store.js`: packs, saves, lists, opens; the picture of the robot (taken from the 3D view on screen, kept for later saves); autosave (looks every 5 s whether the time is up, compares a fingerprint of the work with the one of the last save). The assembly counts through a short stamp written with its draft (`cad/draft-db.js`), so megabytes of STEP text are not read to see whether something changed.
- `project-ui.js`: the save, download and open actions with their messages, shared by the top bar, the Hardware page and the start page.
- `cad-store.js`: the drawn parts can be put into the browser's store from a project, so they are there after the reload.

**Found on the way**
- This PC runs a download manager (Internet Download Manager). It takes over every address that looks like a file to download (a name ending in `.zip` or `.bin`, a Content-Disposition header) and hands the page an empty answer (HTTP 204). The studio therefore reads the Arduino library and the saved projects through addresses without a file name (`/api/library`, `/api/projects/<id>`), and downloads are handed to the browser as a file made in the page.
- Reading a 3D view back for the picture takes several seconds without a graphics card (headless test: 6 s the first time). The picture is taken once per robot and reused, so an autosave takes about 0.2 s for the sample arm.

**Checked**
- `tests/project_package.test.mjs` (new): ZIP with compression (round trip, damage noticed); the set-up status in every state; the sample arm as a project of 27 files (the STEP assembly read back by OpenCascade, sketch, tables, URDF with six meshes, drawn parts number for number), packed, unpacked and put into another browser; Robot kit robot; hardware with an error; autosave manifest; refusals.
- `tests/test_projects_api.py` (new): store, list, read, picture, replace, delete, bad ids, not a ZIP, not a project, too large, a ZIP copied in by hand. **29 suites, all passing.**
- Headless Chrome: save from the Hardware page, the Project menu and the start page; the ZIP on disk opened with Python (all files, CRCs); download and open in an emptied browser; continue from a save and from an autosave; old `.json` project; Robot kit robot; autosave by the clock; no false "changes not saved yet" after a reload or after opening the assembly. No page errors.

**Limits**: builds saved in the Assembly and Motor lab recordings are not in the ZIP; one autosave per project (the newest); saves belong to the version folder they were made in; the original STEP file of a model imported in the Robot kit (not through the Assembly) is not kept, only its drawn parts; "on the board" means sent from this browser, it is not read back from the board; not tried on a real board.

---

### v9 – `version 9\` (many microcontrollers, links in the setup, home switches)
![The Hardware page with an Arduino Uno](version%209/docs/v9_hardware_arduino_uno.png)

Asked for: complete the missing functions and make the hardware side know many microcontrollers (ESP32, most Arduino types and more). Library **DCLabRobot 0.6.0** (board protocol 2 as before, with new capabilities), studio protocol 6 (new message `robot.home`), server version 9.0.0.

**What it does**
- **26 boards** in a grouped list on the Hardware page: ESP32, FireBeetle 2 ESP32-E, ESP32-S2 / S3 / C3 / C6; Arduino Uno R3, Nano, Pro Mini, Mega 2560, Leonardo, Micro, Nano Every; Uno R4 Minima / WiFi, Nano 33 IoT, Zero, Due; Raspberry Pi Pico / Pico W; STM32 Blue Pill / Black Pill; Teensy 4.0 / 4.1; ESP8266; and *Other Arduino-compatible board* (pin numbers typed). A card says what the chosen board is and what it means for the setup.
- **Per board**: pins with the names printed on the board (`D5`, `A0`, `PA5`, `GP15`) in the lists, the wiring diagram, the pin table and the sketch; PWM and interrupt pins marked and checked; pins a timer takes away (stepper, Servo library); SPI / I2C on the board's own pins; number of joints; exact baud rates; 5 V or 3.3 V logic; an estimate of the sketch size on boards with 32 KB of flash.
- **ESP32 family**: as before (*Send to board*). **Other boards** keep their hardware in the sketch: *Generate Arduino sketch*, upload, connect; the studio reads the joints from the board. Moves, zero, homing, telemetry, Motor lab and gain tuning work the same.
- **Links in the setup**: USB cable, Wi-Fi (ESP32 family) and Bluetooth (ESP32 with classic Bluetooth); name and password go into the sketch.
- **Home switches**: per joint a pin, closes to GND or +V, search direction, speed and the angle at the switch. **Home** and **Home all** in Live control; the state shows *searching*, *homed* and *switch pressed*; STOP ends a search. In the wiring diagram, the pin table, the sketch and the board configuration.
- **Fixed**: the generated sketch named the wrong robot in its first line; the calibration wizard could print "pos_gain=null".

**How it is built**
- `frontend/js/hw-boards.js` (new): the board catalog as data (pins, names, PWM / interrupt pins, fixed buses, limits, links, Arduino core, measured flash model) with helpers; `hw-catalog.js` validates, converts and writes the sketch per board.
- Library 0.6.0: the ESP32 code is unchanged behind `#if defined(ARDUINO_ARCH_ESP32)`; every other board gets a **lite core** (`DCLabLite.h`, `DCLabLiteRobot.cpp`, `DCLabLiteEncoder.cpp`, `DCLabLiteCan.cpp`, `DCLabLiteMotor.cpp`) with the same sketch API and the same messages, without ArduinoJson (frames are parsed and written as streams, 2 KB of RAM is enough). The Servo and Wire libraries are only linked when the sketch includes `DCLabServo.h` / `DCLabAs5600.h`. Stepper pulses come from Timer2 / Timer3 on AVR boards.
- Boards with 32 KB of flash (Uno, Nano, Pro Mini, Leonardo, Micro): 4 joints, no live calibration messages, no CAN scan, a partial configuration. Measured: two ODrives 24.1 KB (75 % of an Uno), three steppers 23.5 KB, ODrive + stepper 30.4 KB (94 %); on a Leonardo two ODrives 26.4 KB (92 %).
- Homing is the same small state machine in both cores and in the simulated board: leave the switch if it is pressed, search at the homing speed, 3 ms debounce, zero at the contact; it gives up after the travel of the joint + 20° or 120 s. Message `HOME`, capability `home`, telemetry flags 32 / 64 / 128, joint configuration `hsw`. On a 32 KB board the search code (about 3 KB) is reached through a pointer that `homeSwitch()` sets, so sketches without a home switch do not carry it.
- Backend: `robot.home` is answered when the search ends, by a task of its own, so STOP from the same browser still arrives during a search.
- `tools/simulated_board.py --board uno` (or `mega2560` ...) simulates a board with its hardware in the sketch; both simulated boards have a joint with a home switch.

**Checked**
- `tests/hw_boards.test.mjs` (new): the catalog, pin names, per-board checks, flash estimate, links, sketches for every board, home switches. `tests/test_sketch_board.py` (new): simulated Uno and Mega. `tests/test_homing.py` (new): search, start on the switch, STOP, refused moves, a switch that never closes, on the simulated ESP32 and Uno. **32 suites, all passing.**
- arduino-cli: ESP32, ESP32-S2, ESP32-S3, ESP32-C3, FireBeetle 2 ESP32-E (core 2.0.17); Uno, Nano, Pro Mini, Mega 2560, Leonardo, Micro (Arduino AVR 1.8.7); STM32F103 Blue Pill. Examples 01 and 10 to 14, and sketches generated by the studio (Uno, Nano, Mega, Leonardo, Blue Pill, ESP32 with Wi-Fi, Bluetooth and home switches).
- Headless Chrome with a simulated ESP32 and a simulated Arduino Uno: read from the board, home switch fields, Home, Home all, STOP usable during a search. No page errors.

**Limits**: nothing was run on a real board; 14 of the 26 boards were not compiled (their Arduino cores are not installed here); boards that are not an ESP32 use an MCP2515 module for CAN and the USB cable only; their hardware cannot be sent from the website; a Leonardo / Micro (28 KB) holds one kind of motor driver and no home switches with steppers; the Bluetooth sketch fills 92 % of the default ESP32 partition; the homing zero is kept until the board restarts; examples 02 to 09 were not compiled again for 0.6.0.

### v9.1 – `version 9.1\` (every file checked, lighter and offline, library 0.6.1)
![How busy each page keeps the browser while nothing happens, version 9 and 9.1](version%209.1/docs/v9.1_browser_idle.png)

Asked for: look through every file, check everything and optimise it. No new functions. Library **DCLabRobot 0.6.1**, board protocol 2 and studio protocol 6 as before, server version 9.1.0.

**What changed**
- **Works without internet.** Until v9 the page loaded Tailwind, Lucide, three.js and the Inter font from five servers at every start (7 requests, 0.5 MB); without a connection it had no layout, icons or 3D. They are files of the studio now (`frontend/vendor`, 2.4 MB), also for the classic simulator, whose file is still not modified (its page is changed as it is served).
- **Lighter in the browser** (headless Chrome, software rendering, simulated board, two rounds): start page ready in 0.8–2.2 s (median 1.8 s) instead of 3.3–11.4 s (median 4.8 s); the share of time a page keeps the browser busy while nothing happens went from 45–50 % to 8–10 % on the Hardware page, 29–33 % to 7–8 % in the Simulation, 23 % to 6–7 % in the Calibration wizard, 11–12 % to 4–5 % on the start page; with live values at 20 Hz from 21–25 % to 13–14 %. The causes: every icon of the studio was drawn again whenever a part of a page changed; the layout styles were worked out in the browser while the page ran; the 3D views of all pages were built at start; the robot of the Hardware page was drawn on every frame with its diagram and table.
- **Library 0.6.1**, from running the code of the boards that are not an ESP32 for the first time (in a simulation):
  - a stepper without an encoder stepped back and forth one step while it held a target between two steps: it stands still now;
  - commands were lost while a telemetry frame went out, because the frame is longer than the 64-byte receive buffer (three joints, 115200 baud: 10 % at 100 Hz telemetry, 3 % at 50 Hz, 12 % of commands in pairs): none now;
  - the zero from a home switch was up to 0.14° off at 10°/s (0.3° with telemetry at 100 Hz) and different every time: within 0.04° now;
  - ODrives through an MCP2515: the position is asked for only when a drive does not send it by itself, the current 50 times a second instead of 100 (four drives: about 2000 frames a second and about 600 of them lost, now 850 and none lost); with no drive answering the board answered after 0.2 s and sent half its telemetry, now it stays quick; no `DRIVER_OFFLINE` at power-up;
  - pin numbers above 127 (STM32); boards with 32 KB report their CAN settings and CAN IDs, so *Read from board* brings them back;
  - ESP32: the same change to the position requests (six drives: over 90 % of a 250 kbit/s bus before, about half now, by calculation). Compiled, not run.
- **Smaller**: the CAN bit rate and crystal are on the Hardware page twice and could show different values after a change; the flash estimate for 32 KB boards uses the sizes of 0.6.1; the nine `Start ... .bat` files written again (stale version numbers, doubled lines; same commands); unused code removed; two timing-dependent tests made steady; licence notes for the bundled libraries.

**How it is built**
- `frontend/vendor/`: three.js 0.160.0 with the 14 add-on files the studio uses, three.js r128 with OrbitControls for the classic simulator, Lucide 1.89.0, Inter (three subsets), and two Tailwind style files (13 KB and 16 KB) made from the studio's own pages by `tools/build_css.py`. `backend/sim_bridge.py` swaps the script addresses of the classic page as it serves it.
- `frontend/js/util.js`: `refreshIcons()` draws only new icons; `whenShown()` builds a 3D view when its element is first shown. `platform/render/renderer.js` and `views/robot-model.js` skip work when the pose, status and selection did not change.
- `tests/firmware_host/`: a stand-in Arduino core (`shim/`) and `host.cpp`, which simulates a UART with 64-byte buffers at the baud rate, step/dir drivers, limit switches, a DC motor with a quadrature encoder, and ODrives behind an MCP2515 (two receive buffers, three transmit buffers, one frame at a time on a 250 kbit/s bus, frames that nobody acknowledges). Time is simulated, so a minute of traffic takes about a second. Two builds: an Arduino Uno (the Timer2 step generator, the tables of a 32 KB board) and a 32-bit board.
- Library: `Robot::takeReceived()` moves received bytes to the line buffer while a frame waits for the transmit buffer; a band of 0.55 step around the setpoint of an open-loop stepper; the home switch is watched from `Robot::realtime()` and the zero belongs to the first contact; `CanBus::send()` reads frames while it waits and gives up the periodic requests at once when nothing acknowledges; a 1.5 s grace time before the first fault check.

**Checked**
- `tests/static_assets.test.mjs` (new): nothing from the internet, every file a page names exists, every icon exists in the bundled Lucide, every Tailwind class of the pages has a style. `tests/test_firmware_host.py` (new): 13 tests on the lite core running on the PC; on the 0.6.0 sources 10 of them fail. `tests/test_server_ws.py` also fetches every file the two pages name. **34 suites, all passing.**
- ESLint on 100 JavaScript files and ruff on the Python files: no errors. The library compiled with all warnings on: none in the library.
- arduino-cli: library 0.6.1 for Uno (examples 11, 12, 14), Nano (12), Pro Mini (14), Leonardo (11, 12), Micro (11), Mega 2560 (13, 14), STM32F103 Blue Pill (11, 14), ESP32 (01, 03). Uno: two ODrives 24 798 bytes (77 %), three steppers 23 918 (74 %), with home switches 27 364 (85 %), ODrive + stepper 31 202 (97 %); 0.4 to 0.8 KB more than 0.6.0, 6 or 7 bytes less RAM.
- Headless Chrome: every page with a simulated ESP32 (read from the board, sketch, live values, Enable, Home, STOP), a simulated Arduino Uno (*Read from board* brings back the CAN settings and IDs), the classic simulator: no page errors, no request to the internet, no icon left undrawn.

**Limits**: nothing was run on a real board, and the firmware numbers are from a simulation that leaves out how long the board's own calculations take; the speed numbers are from headless Chrome with software rendering on a PC that was in use; the ESP32 change was compiled, not run; on boards with a 64-byte serial buffer three or more commands sent right after each other (the studio sends one at a time), or telemetry asked for faster than a link of 57600 baud or less carries it, can still lose a command; an ODrive + stepper sketch now fills 97 % of an Uno; the firmware test needs a C++ compiler (`pip install ziglang`) and is skipped without one; the 14 boards that were not compiled for v9 are still not compiled.

**Added afterwards: a list of tests for the real hardware** (`Hardware test v9.1\`)
- `DC_LAB_Hardware_Test_List_v9.1.docx`: 129 tests in 13 parts (your setup; library, upload and connection; the Setup page; CAN bus and ODrive without enabling; first moves and safety; update speed, load on the PC and a long run; calibration wizard; home switch; encoder on the joint; Wi-Fi and Bluetooth; Arduino boards; motors on the board's own pins; the website itself). Each test says what to do, what to save, what should happen according to the code, and has a cell for the result. 30 tests are marked as the important ones.
- `Save test data.bat` (`tools\save_test_data.py`) records what the board and the studio report during one test into `results\<ID>_<date>_<time>.json`: every telemetry sample, the counters of the link and of the CAN bus before and after, the status of every second (bus voltage, CAN error counters), faults, gains, the CAN scan. It only listens. `Check my progress.bat` (`tools\check_progress.py`) reads the saved document and lists the tests without an answer and the files that are missing. `tools\make_test_list.py` builds the document (needs python-docx).
- Found while the list was written, by reading the code and with the simulated boards:
  - **fixed in 9.1**: with an Arduino board the chip *CAN ...* of Live joints was drawn red although the bus ran: these boards write the state as `RUNNING`, the ESP32 as `running`. `backend/devices/robot_link.py` reads both, the simulated Arduino boards send it as the real ones do, `tests/test_sketch_board.py` checks it. The library is unchanged;
  - **not changed, to be seen on the hardware first** (test in brackets): after a restart of the board that was not planned (reset button, a dip of the supply, an upload) an ODrive that was enabled stays in closed loop and the watchdog of the board is not armed, so closing the studio does not free the motor (E9); the same when the USB cable of a board without a supply of its own is pulled (E13; the watchdog of the ODrive itself is the likely answer, E14); Esc stops only on Live joints, in the Motor lab and in the Calibration wizard (E10); closing the page in the browser leaves the motors enabled while the studio runs (E11); a CAN bus that did not start shows a red pill, the reason only in *Incoming data* (D13); *Clear faults* does not empty the list of faults (D10); after *On* an ODrive holds speed zero, not a position, until the first move (E1); a moving target goes through the trajectory planner of the ODrive (E5); the Motor lab starts with ±20° in 2 s and a step of 10°, hard for a geared joint (E4, E6); an ODrive joint has no speed and acceleration fields in Setup (C9); the search for a home switch does not stop at the travel limits (H8); some texts say "Live control" where the tab is called "Live joints", and the names of the drivers say "(ESP32 pins)" on every board (M3).

### v9.2 – `version 9.2\` (the Assembly as a CAD program, obstacles and the real robot in the Simulation)
![The Assembly workspace of version 9.2](version%209.2/docs/v9.2_assembly_cad.png)

Asked for: improve the simulation and the assembly / CAD, and make the CAD side feel and work like a real CAD program, but only for assemblies. The request named no program and no list of functions. Taken as: the Assembly is laid out and behaves like the assembly environment of SolidWorks (which the earlier requests named) and gets the tools an assembly needs besides mates; the Simulation gets what it lacked most, obstacles around the robot and a way to the real robot. Library **DCLabRobot 0.6.1** unchanged, board protocol 2 and studio protocol 6 as before, server version 9.2.0.

**What changed in the Assembly**
- **Layout of a CAD program.** A ribbon with three tabs (Assembly, Evaluate, View) and named groups; a design tree on the left (the assembly, its origin, every component with **(f)** fixed, **(-)** can still move, **(+)** a mate that cannot be met, its mates under it, the *Mates* folder, the *Patterns* folder, a filter); the properties of the selection under the tree; a task pane on the right with *Parts* and *Joints*; a bar at the top of the view (zoom, orientation, display style, show / hide); a **view cube** and a triad; a status bar with the units. Both side panes fold away.
- **Property pages.** The Mate tool and every command open a page in place of the tree, with a title, a tick and a cross (Enter and Esc). Mate: the same solver and nine mate types; new are the **quick mates** beside the mouse after the second pick, the origin as a folder of the tree, and **Tab** to hide the part under the mouse.
- **New commands**: Copy (Ctrl+D); **Linear and Circular Pattern** with a preview (the copies are components locked to the first one, so they follow it, also in Play; the pattern is one line of the tree); **Move** with a triad (arrows and rings, a label with the distance or angle, or typed values; the mates still hold); Hide / Show / **Isolate**; Transparent and **Appearance** (colour and opacity of one component, kept in the build); **Exploded View** (radial or along an axis, a slider, an animation) and **Section View** (front, top or right plane, a slider, flip), both of the picture only; **Measure** (one or two faces, edges or points: size, distance, angle); an **Interference** page (the pairs and how deep); **Mass Properties** (with the centre of mass in the view); **Bill of Materials** with a CSV file.
- **Working in the view**: drag a part from the pane into the view, or drop STEP files on it; a menu on the right mouse button for a part, a mate, a pattern and the empty view; display styles (shaded with edges, shaded, hidden lines removed, wireframe); Normal To; zoom to selection; zoom to fit keeps the direction of view; renaming with F2 or a double click; shortcuts (M, Enter, Esc, Del, Ctrl+D, F, Alt+1 to Alt+8, arrows, Tab).

**What changed in the Simulation**
- **Obstacles** (tab *Cell*): up to 12 boxes, table tops, walls, posts and balls, typed in mm in the base frame of the robot, drawn in the view and kept in the browser for each robot. They are part of the collision check (the HUD and the check of a program name the obstacle, which turns red) and of **Avoid** (joint moves and programs go around them).
- **The real robot** (tab *Live*), for the robot of the Robot model panel: a table of every joint with the value of the simulation, the value from the board, the gap and the state; *Simulation ← real robot*; the simulation can show the real robot (read only). **Driving**: *Move robot to this pose* and *Follow the simulation* (sliders, jogging, IK moves, programs), **STOP** and Esc. Nothing is sent before a box is ticked; a move starts only with every tied joint online, enabled and without a fault, the pose inside the limits and free of collisions; Follow starts only within 5° (5 mm) of the real pose; positions never change faster than a speed limit (2 to 120 °/s, 20 to start with); the link goes off with a STOP when a joint drops out, faults or is disabled, when the board is quiet for 1.5 s or refuses three positions; leaving the page ends it.
- **Smaller**: started with its output sent to a file or a pipe, the studio stopped at the first line it printed (the tick in that line is not in the character set Windows uses there). It starts now (`backend/server.py`).

**How it is built**
- `frontend/js/views/assembly-workspace.js` (the workspace, about 3 400 lines) keeps its document and `commit()`; the commands are `cmd = {kind, ...}` with one page each. `frontend/css/cad.css` holds the new layout, in the colours of the themes.
- `frontend/js/cad/cad-tools.js` (no DOM): patterns (copies with a lock mate to the first component, a `patterns` list in the document), `dragAndSolve` (what is locked to a dragged part is carried along first), copies, the offsets of an exploded view, measure, bill of materials with CSV, mass summary. `cad-model.js` keeps `look` of a component and `patterns`.
- `frontend/js/cad/viewport.js`: display styles, colour and opacity per component, offsets for the exploded view, clipping plane with caps for the section, the move triad, marks and labels, right-click, `fitView`. `frontend/js/cad/view-cube.js`: the cube (six squares turned with CSS) and the triad. `platform/render/camera.js`: a view from any direction; straight down shows X to the right.
- `frontend/js/platform/sim/obstacles.js`: an obstacle as capsules (a box is rows of rods along its longest side); `collision.js` checks every moving part against them, so the planner and the program check know them without a change. `platform/render/renderer.js` draws them.
- `frontend/js/platform/sim/robot-link.js` (no DOM, no socket): the board joint of every model joint (by name, an ODrive also by its CAN ID), units both ways (a sliding joint in turns of its lead screw), the checks before a move, the gap, and the stream: every joint goes from the value sent last towards its target by at most speed × time. `views/simulation2.js` sends `robot.command` `position` for one joint at a time, the next when the last one was acknowledged, 20 times a second.

**Checked**
- New suites: `tests/cad_tools.test.mjs`, `tests/obstacles.test.mjs` (coverage of boxes by their rods, a hit on a post, the base on a pedestal, the planner around a post), `tests/robot_link.test.mjs`. `tests/static_assets.test.mjs` also checks the 61 icons that are named in code. **37 suites, all passing** (26 JavaScript, 11 Python). One of them did not really run: the firmware test skipped itself, because no C++ compiler was installed this time; the library and its test are the same files as in v9.1, where it ran. ESLint on 105 JavaScript files: no errors.
- Headless Chrome with real mouse clicks and keys: the sample arm mated by clicks (Tab to hide, picks in two views, quick mates), the tree, renaming, menus, drag and drop of a part and of a STEP file, copy, both patterns (preview, undo, redo, a drag of the first component, the axis of a round face, Play), the triad, typed moves, measure, section, exploded view, interference, mass, bill of materials and its CSV, appearance, display styles, view cube and view keys, *Use as robot*, a light theme, a narrow window; in the Simulation the obstacles, a program with and without Avoid, and with the simulated ESP32 the Live tab (refusals, Enable, move to a pose, follow a planned move, the speed limit, Esc, the axes disabled from the Hardware page). No page errors, no icon left undrawn.

**Limits**: the Live tab was tried with the **simulated** board only; a real board answers slower, so the steps of the stream get larger and the robot follows less smoothly, and a program is not timed on the board. One component or one mate is selected at a time; no sub-assemblies that can be opened, configurations, suppressed components, mirror, or patterns that can be edited. Exploded and section views are pictures and are not exported. Obstacles are typed in (not taken from CAD) and rounded at edges and corners for the check (up to about 30 mm on a large block); linear moves and jogging do not avoid them. The view keys use Alt because a browser keeps Ctrl+1 to Ctrl+8. Chrome only; the view was not measured with large assemblies. SolidWorks was the model for layout and names; the two were not compared side by side.

**Documentation (added after the release)**: `version 9.2\docs\DC_LAB_Studio_Documentation_v9.2.docx`, the same as `.pdf` (68 pages), `.html` and `.md`. Part 1 is how to use every page and tool; part 2 is how the studio works: the three programs (pages in the browser, Python backend, Arduino library on the board), the messages between them, the line protocol of the board, one robot for all pages, the Assembly and the Simulation inside, where things are kept, safety, the folders and the tests. 44 screenshots (the Assembly, Simulation and start page taken new from 9.2 with the simulated board; pages that did not change reuse pictures of v8 and v9) and 6 architecture diagrams are in `docs\documentation`. The text is the `.md` file; `tools/make_documentation.py` builds the Word document and the web page from it (python-docx), `tools/make_documentation_diagrams.py` draws the diagrams (matplotlib). The PDF was printed from the web page with Chrome and looked at page by page; the Word document was checked for its structure only, it was not opened in Word.

### v9.3 – `version 9.3\` (test version: a parts library with search, pictures and data sheets)
![The search box of the parts library in version 9.3](version%209.3/docs/v9.3_parts_search.png)

Asked for: more search in the architecture panel, more drivers there, a picture of each driver, and an About button to read the data sheet of each driver, encoder and more; as many parts as possible, with information that can be used as a reference. A test version: kept if it is liked, otherwise the work starts again from v9.2 (which is untouched). The hardware is tested the next day, so nothing that reaches a board was to change. Library **DCLabRobot 0.6.1** unchanged, board protocol 2 and studio protocol 6 as before, server version 9.3.0.

**What changed** (only the panel *Joint hardware & wiring* of the Hardware page)
- **A parts library of 64 parts** in nine groups: 7 CAN drives, 12 stepper drivers, 16 DC motor drivers, 3 BLDC drivers on pins, 7 servos, 8 encoders, 6 CAN hardware, 3 home switches, 2 level shifters.
- **Search**: a box at the top of the panel finds a part by name, chip, number, pin or keyword (every word typed must be in the part; a word that names a group lists that group first); buttons narrow the result to a group; *Browse* lists everything. A second box in step 3 filters the driver cards of the chosen motor type. Esc empties a box.
- **A drawing of every part** on its card and in its About window: 13 kinds (plug-in stepper module, driver in a box, H-bridge board, small breakout, FOC drive, RC servo, bus servo, encoder board, encoder kit, CAN module, small transceiver board, switch, chip), coloured and labelled per part.
- **About**: what the part is, its key numbers, every pin and where it goes (for a driver from the data of the wiring diagram), what to know, buttons to the data sheet, manual or product page (84 links to 75 addresses, opened in a new tab), and which numbers were read in that source. From a card of the library, from a driver card of step 3, and beside the CAN hardware and the encoders in step 4.
- **Use**: one click sets a driver for the picked joint (architecture and motor type follow), an encoder as its joint encoder, or the CAN hardware of the board, exactly as the steps of the panel do. A board without built-in CAN refuses a transceiver for it.
- **19 more motor drivers** (35 in all): steppers TMC2208, TMC2130, DRV8834, TB6600, DM542T, DM556T, CL57T; DC motors DRV8833, DRV8838, L293D, MC33926, Pololu G2 18v17 and 24v13, Cytron MD13S and MD20A; servo MG90S; ODrive S1, Pro and Micro on CAN, marked *not tried*. Each has its supply range and signal level for the checks (the DM542T, DM556T and CL57T ask for a level shifter on a 3.3 V board), its pin names and notes.
- **11 parts to read about only** (*reference only*, no Use button): TMC5160, VNH5019, moteus r4.11, SimpleFOC Shield, B-G431B-ESC1, DYNAMIXEL XL430-W250 and AX-12A, PCA9685, AS5048, TLE5012B, AMT21. Each says what the library lacks for it.

**How it is built**
- `frontend/js/hw-drivers.js` (new, no imports): the 19 driver models, each with an `about` (chip, text, key numbers, links, drawing, keywords); `hw-arch.js` appends them to `DRIVER_MODELS` **after** the 16 older ones, so the first choice of every motor type stays what it was.
- `frontend/js/hw-library.js` (new, no DOM): `LIBRARY` (every driver model plus the other parts), `CATEGORIES`, `searchLibrary`, the entry behind a driver, an encoder kind and a CAN hardware choice, the text of the support badge.
- `frontend/js/part-picture.js` (new, no DOM): the drawings as SVG, made in code. No photographs: those belong to the makers.
- `frontend/js/views/part-about.js` (new): the About window. `views/joint-hardware.js`: the search, the cards, Use, the filter. `css/studio.css`: their styles, in the colours of the themes.
- Nothing else changed. `backend`, `firmware`, `simulation` and `tools` are the files of v9.2 except the version number in `backend/server.py`.

**Checked**
- New suite `tests/hw_library.test.mjs`: every part is complete and has its drawing, Use only sets what the library can drive, the search, and for each of the 31 drivers that can be sent to a board the same board config and generated sketch as the first driver of its kind. `tests/hw_arch.test.mjs` now expects the longer stepper list with the three old drivers first. **38 suites, all passing** (27 JavaScript, 11 Python). One did not really run: the firmware test skipped itself (no C++ compiler on this PC, as for v9.2); the firmware is the same files. ESLint on 110 JavaScript files: no errors.
- **v9.2 against v9.3 with the same hardware**, 118 set-ups (every board, every driver of v9.2 on a 3.3 V and a 5 V board, every transceiver, an ESP32 with an MCP2515 module and two ODrives, a draft from before v7.4): the board config, the sketch, the checks and the wiring diagram are identical in all of them.
- Headless Chrome with real mouse clicks and keys: 67 checks of the panel (search, Browse, groups, About from three places, its links, Use for a driver, an encoder and CAN hardware, the refusal on an Arduino Uno, the filter, the level-shifter error, the panel with no joint left) and 8 with the simulated ESP32 (MCP2515 at 250 kbit/s with ODrive joints: sketch, Send to board, Enable all, Esc is STOP ALL on Live joints). A light theme and narrow windows looked at. No page errors, no icon left undrawn.
- **The sources**: 66 of the 75 addresses answered a script, 5 more a real browser, and all 35 PDF files name their part; 4 (Cytron, servodatabase.com) are behind a check for humans and were confirmed by a web search only. After the entries were written every source was read once more against its numbers. That found one entry made from the wrong page (the TowerPro pages named "mg995" describe the MG996R: the MG995 was taken out) and several texts that were made more exact (currents of the Pololu A4988, DRV8825 and DRV8834 boards, the current steps of the DM542T, the enable input of the TB6600 and CL57T, the SLP pin of older Pololu G2 boards, the MG90S supply, the SG90 speed).

**Limits**: the pictures are drawings, not photographs, not to scale, and were not compared with the real parts. The data sheets are on the makers' sites and need the internet (the studio itself still does not); makers move their pages, so a link can stop working. Only numbers that a source gives are there: the MKS ODrive Mini has no supply or current numbers, and the MG995 is not in the library. The ODrive S1, Pro and Micro have firmware 0.6.x, the library was written for 0.5.x: the messages it uses have the same numbers in their documentation, their error code means something else, and none was tried. Drivers in a box are drawn with their minus inputs on GND; wired the other way round (plus inputs on 5 V) the enable signal works backwards. None of the new drivers was connected to a board or a motor. The documentation of v9.2 (`version 9.2\docs`, copied into `version 9.3\docs`) does not describe the parts library. Chrome only.

---

### v9.4 – `version 9.4\` (photographs of the parts; library 0.7.0 drives the parts that were to read about)
![The Hardware page of version 9.4 with a DYNAMIXEL servo, a TMC5160 stepper, a servo on a PCA9685 and an AMT21 encoder](version%209.4/docs/v9.4_new_hardware.png)

Asked for: support in the studio for all of the hardware of the parts library, and a picture of each component in it, mixing the two ways offered after v9.3 (photographs with a free licence where there is one, product photographs of the makers for the rest). Built on v9.3, which stays untouched, as does library 0.6.1. Library **DCLabRobot 0.7.0**, board protocol 2 and studio protocol 6 as before (new hardware is told by capability words in the board's HELLO), server version 9.4.0. The hardware is tested the next day: a set-up of v9.3 gives the same board configuration and the same sketch in v9.4.

**What changed**
- **Photographs**: 50 of the 65 parts show a photograph on their card, in step 3 and in About. 7 have a free licence (Wikimedia Commons; About names author, licence and original). 43 are product photographs of makers and shops (ODrive Robotics, Makerbase, Pololu, Watterott, Adafruit, Cytron, StepperOnline, ROBOTIS and others); About says whose picture it is and links the page it is from. They are in a folder of their own, `frontend/assets/parts/maker`: deleting it brings the drawings back, which is what to do before the studio is passed on. 15 parts keep their drawing. The photographs are files of the studio (2.2 MB), nothing is loaded from the internet. `frontend/assets/parts/CREDITS.md` lists every picture with its source.
- **Eight parts that v9.3 only described can be used**: TMC5160 (STEP / DIR with its settings sent over SPI: motor current, microsteps, quiet mode), VNH5019 and every other DC bridge with one speed pin and two direction pins (also as the general entry *H-bridge, PWM + INA + INB*, the 65th part), RC servos on a PCA9685 board (I2C, 16 channels), DYNAMIXEL XL430-W250 and AX-12A (X series with protocol 2.0, AX series with protocol 1.0, on one half-duplex serial line), and the encoders AS5048A (SPI), AS5048B (I2C), TLE5012B (SPI) and AMT21 (RS-485). The DC bridge with three pins and the AS5048A work on every board, the rest on the ESP32 family.
- **On the Hardware page**: the new drivers are cards of step 3 with About and a wiring diagram, step 4 has their pins, step 5 their settings; the joints table has the driver *DYNAMIXEL servo (serial line)* with ID and series, a third H-bridge mode, *set up over SPI* under a Step/Dir joint and four more encoders; two bus cards appear when needed (*DYNAMIXEL line*, *RS-485 line*). The checks know the new parts (a missing pin, an ID or an I2C address used twice, a PCA9685 channel used twice, a current the sense resistors cannot give, more serial lines than the chip has spare ports, a part the board cannot drive), and a note names what in the set-up was not tried on hardware. *Send to board* looks first at what the library on the board can do and names the library to install when it is too old. Live control, the Motor lab and the calibration wizard treat a DYNAMIXEL as a servo that controls itself. *Generate Arduino sketch* writes the new parts.
- **Still to read about**: moteus r4.11 (CAN-FD, which neither the ESP32 nor an MCP2515 can), B-G431B-ESC1 (its own firmware), SimpleFOC Shield; the SimpleFOC Mini stays *planned* (driving a brushless motor from pins needs field-oriented control in the library). ODrive S1, Pro and Micro stay *not tried*.
- **The size estimate for boards with 32 KB of flash was measured again**: 85 sketches compiled with library 0.7.0 for an Arduino Uno and a Leonardo. The estimate now counts the kinds and the number of motors and encoders, is 0 to 0.5 KB above every measured size, and speaks in bytes like the Arduino IDE. Two answers changed: an ODrive with a DC motor fits on an Uno (31 854 of 32 256 bytes; v9.3 refused it), an ODrive with an RC servo does not (32 918 bytes; v9.3 said "close").

**Library 0.7.0**
- New: `LocalMotor::dcPwmInIn`, `motor.tmc5160(cs, mA, microsteps)`, `LocalMotor::servoPca9685`, `DynamixelBus` / `DynamixelMotor`, `Encoder::as5048a / as5048b / tle5012b / amt21`, the same from the website (*Send to board*), examples 15 to 19. A sketch for 0.6.1 compiles unchanged; the ODrive and CAN files are those of 0.6.1, byte for byte.
- **Fixed, ESP32: the watchdog fired although the studio was sending.** `Robot::update()` read the clock first and handled the incoming messages after that; a message notes its own arrival time. When the millisecond counter moved on in between, "now minus the last message" was minus one as an unsigned number, far above the 500 ms of the watchdog: all motors were set to idle with `FAULT WATCHDOG`, right after a message. **Every version from 0.2.0 to 0.6.1 has this.** It was found by the new test that runs the ESP32 code on the PC, not measured on a board; from the timing of the code it is to be expected within seconds to minutes while motors are enabled from the studio. The same subtraction could end a homing with `HOME_FAILED` in the moment it was started. Boards that are not an ESP32 never had it. For the hardware test: install 0.7.0 (it works with v9.3 too).
- Fixed before it was given out, found by the same test: a DYNAMIXEL speed command stood still (the target was rounded to whole steps on every pass), and with two or more servos on a slow line a new target was never sent (the regular position requests always came first).
- Enabling one joint whose motor cannot switch on (a servo that does not answer) is refused with the reason.
- On an Arduino Uno a sketch with a motor on pins is 0.3 KB larger than with 0.6.1 (the third pin of a DC bridge), a sketch with ODrives only 6 bytes.

**How it is built**
- `firmware/DCLabRobot/src`: `DCLabDevices.h` (new, no Arduino in it: check sums, registers and packets of the new chips, and the engine that shares one serial line between up to 8 servos), `DCLabDynamixel.h/.cpp` (new), and the new kinds in `DCLabEncoder`, `DCLabLocalMotor`, `DCLabConfig`, `DCLabPins`, `DCLabRobot`; `DCLabLite*` for the DC bridge with three pins and the AS5048A on other boards.
- `frontend/js`: `part-photos.js` (which part has which photograph, with credit and source), `part-image.js` (photograph or drawing), `hw-catalog.js` (the new drivers, encoders and lines in the configuration, the checks, the sketch, `neededCaps`, `flashParts`), `hw-boards.js` (`FLASH_MODEL`, spare serial ports), `hw-drivers.js`, `hw-arch.js`, `hw-library.js`, `wiring-diagram.js`, and the views of the Hardware page, the Motor lab and the calibration.
- `tools/simulated_board.py` knows the new hardware (checks a configuration like the library, simulates a DYNAMIXEL servo, reports library 0.7.0-sim).
- `tests/firmware_host/esp32/` (new): stand-ins for the ESP32 Arduino functions, the flash storage, the CAN driver, SPI, I2C and the serial ports, and simulated parts behind them, so that the ESP32 part of the library compiles and runs on a PC as it is. `docs/ADDING_HARDWARE.md` describes how a part gets a photograph and what a new kind of driver needs.

**Checked**
- **43 suites, all passing** (29 JavaScript, 14 Python). New: `part_photos`, `hw_new_hardware` (the configuration and the sketch of every new part, the checks, 26 configurations written for the firmware test), `test_new_hardware_sim` (the simulated board), `test_firmware_devices` (566 checks of the chip code against the numbers and example packets of the data sheets and against simulated servos) and `test_firmware_esp32` (13 tests: 23 configurations of the studio taken by the ESP32 code, kept over the restart, read back unchanged, every motor moved and every encoder read; TMC5160 registers and faults; PCA9685 pulses; DYNAMIXEL servos unplugged and back; a wrong check sum takes only that encoder offline; an ODrive behind an MCP2515 at 8 MHz and 250 kbit/s with 1500 heartbeats without a false watchdog; a home switch; a generated sketch; an ESP32-C3; the PWM calls of Arduino core 3). The three firmware tests really ran this time, with a C++ compiler fetched for the checks; without one they skip themselves. ESLint on 115 JavaScript files and ruff: no finding.
- **Compiled with arduino-cli**: 38 sketches without an error or a warning from the library (arduino-esp32 2.0.17, Arduino AVR 1.8.7, STM32F1 2022.9.26): all 19 examples for their board, 7 sketches from the studio, and examples for the ESP32-C3, -S2, -S3, the FireBeetle 2 ESP32-E and the STM32F103. `01_WebConfigured` is 421 041 bytes on an ESP32 (32 %). 85 more sketches for the size estimate.
- **v9.3 against v9.4 with the same hardware**: 8000 random set-ups and 2730 prepared ones (every driver of v9.3 on every board, three variants each) give the same board configuration, sketch, checks, pin use and read-back, but for the size estimate of the 32 KB boards and one word (*RC servo* is *Servo* in a message).
- **Headless Chrome with the simulated board**: 57 checks. The four new kinds of part set up through the page, sent to the board, moved from Live control and read back; the photographs in the library, in step 3 and in About in a dark and a light theme; the drawings coming back when the folder `maker` is gone; every page opening without an error; the size estimate on an Arduino Uno.

**Limits**: none of the new hardware was tried with the real parts; a simulated chip answers the way its data sheet was read, a real one can differ in timing, at power-up and in the wiring around it. The watchdog fault was found in simulation, not measured on a board. The product photographs belong to their makers and are not for passing on; a photograph can show another maker's version of a part. A DYNAMIXEL needs a half-duplex buffer with a level shift between its DATA wire and the ESP32, and the same bit rate on every servo of the line. A TMC5160 gets the motor current that is typed: there is no default. A speed command is not held by the travel limits of a joint (as before, for every kind of motor). The ESP32-S2 and -S3 were compiled, their set-ups were not run in the simulation; the ESP32-C6 neither. The ESP32 code was compiled with Arduino core 2.0.17 only; the PWM calls of core 3 ran on the PC against stand-ins. Driving a brushless motor from pins (SimpleFOC boards) is still not in the library. The documentation of v9.2 (`version 9.2\docs`, copied along) does not describe the parts library or the new hardware. Chrome only.

---

### v9.5 – `version 9.5\` (Hardware cards and Robot Kit redesign)
![The Hardware page of version 9.5: the card Motor testing and calibration and the card Connect to robot arm](version%209.5/docs/v9.5_hardware_cards.png)

Asked for: the Motor lab not in the top bar but on the Hardware page; two distinct features, one for the robot and one for testing a motor; *Motor testing* with the same pin set-up as the robot controller, a graph display and the advanced features; the motor configuration can be saved and put on a joint of the robot. A first form of v9.5 had Motor testing as a box below Hardware control. The user then drew what was meant: **Connect hardware leads to two cards, *Motor testing and calibration* on the left and *Connect to robot arm* on the right**, as the start page has its two cards. v9.5 was reworked to that on the same day. The user then asked for real pictures on the cards instead of the drawings; that was added the same evening. Built on v9.4, which stays untouched. The library stays **0.7.0**: the 56 files of `firmware` are the same, by their hash.

**What changed**
- **Two cards.** *Connect hardware* on the start page and *Hardware* in the top bar lead to `/#/hardware`, which shows two cards with a drawing each: **Motor testing and calibration** (buttons *Motor testing* and *Calibration*; it names the motor on the bench and the number of saved motors) and **Connect to robot arm** (it says whether a device is connected and names the robot). A badge *On the board now* is on the card whose set-up the board holds. Each card opens its own screen: `/#/hardware/motor` and `/#/hardware/calibration` (two tabs of one screen), and `/#/hardware/robot`. The panel *Hardware connection* is at the top of both screens and the connection stays open between them; *← Hardware* leads back to the cards.
- **The top bar** is Home, Assembly, Robot kit, Simulation, Hardware. The pages *Motor lab* and *Calibration* are gone: `/#/lab` and `/#/lab?j=2` open Motor testing at its graphs, `/#/calibrate` and `/#/calibrate?j=2` open the wizard in its tab. **Two set-ups, kept apart**: Hardware control (screen *Robot arm*) is the robot with all its joints, the box **Motor testing** is one motor on the bench. Each is kept in the browser under its own key. Nothing in the box changes the robot until *Put on this joint* is pressed.
- **Step 1, the pin set-up of the motor**: the panel of Hardware control for one motor (microcontroller, link, CAN hardware and bus cards, driver, CAN / servo ID, encoders, gear, limits, home switch, *Motor hardware & wiring* with the parts library, wiring diagram and checks, *Send to board*, *Read from board*, *Generate Arduino sketch*, *Scan CAN bus*). *Board and buses of the robot* gives the bench the board, link and bus pins of the robot.
- **Step 2, test**: the Motor lab inside the box: the live graphs (position, encoder compare, velocity, error and output, current and torque), motor encoder against joint encoder, moves and test patterns, STOP ALL, and under *Advanced* the gains, the step-response test and *Identify the motor*; recordings. It works on what the board holds: the test motor, or the joints of the robot.
- **Step 3, keep it**: *Save* and *Save as new* keep the motor configuration under a name (driver with pins and settings, encoders, gear ratio, limits, gains; when the board holds the motor, the gains it runs with are read from the board first). The list of saved motors has *Open*, *Put on the joint* and delete; *Download .json* and *Add from a file* carry them to another browser; the project file has them too.
- **Put on this joint**: the joint of the robot gets the driver with its pins, the encoders, the gear ratio, the gains and the settings of the motor. It keeps its name, its link to the robot model, its direction, its travel limits and its home switch; its calibration starts again. Bus pins of the robot stay when the robot already uses that bus; pins that do not exist on the board of the robot are emptied; the message says what was done. The board is not changed until *Send to board* in Hardware control.
- **Start from**: *New motor*, a saved motor, or *Take from this joint* (the motor of a robot joint as it is set up, to test it by itself). The studio asks before it replaces a bench with changes that are not saved.
- **The board holds one set-up at a time.** A pill in the box says which (this motor, the robot, another set-up, nothing, no board), and so does the badge on the cards. The studio asks before the test motor replaces a robot on the board, and before *Read from board* in Hardware control would replace the robot set-up with the test motor. A calibration goes to the set-up it belongs to: of the test motor into the box, of a robot joint into Hardware control.
- The screen *Robot arm* is what the Hardware page was: project bar, connection with *Workspace* and the *ROS 2 bridge*, Hardware control and the Robot model. The steps of the robot on the start page, the links of the Assembly and of the Simulation lead to the screen they belong to. `Start Motor lab (simulated board).bat` is now `Start Motor testing (simulated board).bat`. One small correction: the note beside the bit rate in step 4 of the wiring panel follows the CAN ID while it is typed.
- **Real pictures on the four cards** (start page: *Simulation mode*, *Hardware mode*; Hardware page: *Motor testing and calibration*, *Connect to robot arm*) instead of the drawings. *Simulation mode* shows a screenshot of Simulation 2.0 of the studio itself. The other three show photographs from Wikimedia Commons: an Arduino Uno compatible board with a CNC shield and a NEMA 17 stepper (DotEagle, CC BY-SA 4.0), a NEMA 17 stepper motor (oomlout, CC BY-SA 2.0), a six-axis robot arm in a laboratory (Caio.st.oliveira, CC BY-SA 4.0). Author and licence are a line on each photograph that opens the original. The drawings stay in the studio: a card shows its drawing when the picture file is missing.

**How it is built**
- `frontend/js/motor-bench.js` (new, no page in it): the bench draft, the saved motors (`dclab-motor-bench-v1`, `dclab-motors-v1`), `motorFromDraft`, `draftFromMotor`, `putMotorOnJoint` (what a joint takes and keeps, buses, another board), `boardHolds`, export and import.
- `frontend/js/views/motor-testing.js` (new): the box. `views/hardware-control.js` is mounted twice: once for the robot, once for the bench (`options.bench`, its own ids with the prefix `mt-`, one motor, its own storage). `views/motor-lab.js` and `views/calibration-wizard.js` have an embedded form. `views/hardware-view.js` has the two cards and the screens: every part of the page carries the screen it belongs to, `data-screen` on the page and a few lines of `css/studio.css` show the right ones; it mounts the box and the wizard. `app.js` reads the screen from the address and sends the old addresses on. `assets/motor-test-mode.svg` and `assets/robot-arm-mode.svg` are the drawings of the cards. `views/joint-hardware.js`, `index.html`, `joint-bus.js` (`apply-motor`), `project-file.js` (the two new keys), `project-status.js` (links) follow.
- `frontend/js/card-photos.js` (new): which picture belongs to which card, with author, licence, original and what was changed; `cardArt()` writes the picture with its credit line, `cardArtFallback()` puts the drawing in when the file is missing. `frontend/assets/cards/` holds the four pictures (JPEG, 1280 x 800, 0.45 MB together) and `CREDITS.md`; `THIRD_PARTY_NOTICES.md` names them. `views/start-view.js` and `views/hardware-view.js` use them.
- Not changed: `firmware`, `backend` (but for the version number), the configuration, the checks and the sketch generator (one sentence of a warning says *Motor testing* instead of *the Motor lab*).

**Checked**
- **45 suites** (31 JavaScript, 14 Python): 42 passing, and the three firmware tests **skipped** this time, because no C++ compiler was fetched; the library files are those of v9.4, where they ran. New: `motor_bench` (bench, saved motors, export and import, what a joint takes and keeps, buses, another board, for every driver model on three boards: bench, saved motor and robot joint give the same driver configuration; and the page: the two cards, the screens, the old addresses) and `card_photos` (the four pictures: file, size, author, licence and original, the list beside them, the drawing behind each).
- **v9.4 against v9.5 with the same robot set-ups**: 6000 set-ups (random and prepared, every kind of driver, all 26 boards) give the same checks, board configuration, sketch, pin use and size estimate, but for the one sentence above.
- **Headless Chrome with the simulated board**: 77 checks. *Connect hardware* on the start page leading to the two cards, each card opening its screen, the 3D view of the Robot model with its size, the motor set up through the page, the question before sending, a move, the graph, a gain changed under *Advanced*, a step test, the motor saved with the tuned gain, put on joint 3, the other joints unchanged, the cards naming the motor and what the board holds, the robot sent back, *Take from this joint*, *Open*, *Save as new*, a reload on the same screen, the tab Calibration with the joints of the board, the old addresses, delete, the sketch for an Arduino Uno, the question of *Read from board*, a calibration going to the right set-up, every page and screen opening without an error, no id twice on the page. That run was before the pictures of the cards were changed; after the change, 10 checks: every page and screen opens without an error and the four cards show their pictures, a click on a picture opens its screen, a missing picture file gives way to the drawing.
- ESLint: 116 files without an error or a warning. ruff (rules E4, E7, E9, F): no finding (run before the pictures were changed; no Python file changed since).

**Limits**: tried with the simulated board only; no real board, driver or motor was connected. The gains of an ODrive stay in the drive: a saved ODrive motor carries its CAN ID, gear and limits, and what the board reported of the gains is only noted with it. Saved motors live in the browser: another browser or PC needs the `.json` file or the project file. The connection panel is at the top of both screens, so the box and Hardware control start below it until the panel is closed. The photographs on the cards show the kind of hardware, not a set-up that was tried: the robot arm in the photograph is a Universal Robots UR3, which the studio does not drive. The documentation in `docs` (v9.2) still shows the Motor lab and the Calibration wizard as pages.

#### 13 Dec 2026 · Robot Kit redesign in v9.5

![Robot Kit showing an editable arm and the selected elbow](version%209.5/docs/v9.5_robot_kit.png)

- **Build:** the component tree replaces the permanent template strip. **Templates → Custom** creates an articulated, planar or lift-and-reach chain with 1–8 moving axes. The starter shows the layout before it replaces the current robot. All eight template pictures were refreshed.
- **Edit:** select a joint in the tree or on the arm. **Geometry**, **Limits** and **Finish** update the whole arm and its independent close-up. The generated parts include detailed servo housings, bearings, fasteners, service panels, cable routing and gripper jaws.
- **Preview:** enlarge or rotate the detail, drag a joint slider or sweep the axis through its limits. The camera frames the sweep and the joint returns to its starting pose. Fixed brackets follow their parent and geared followers use their leader. The tool centre point updates live.
- **Preserve the assembly:** **STEP parts** and **Kit preview** show two representations of the same axes without changing the original meshes, assignments or mates. **Turn into a kit robot** makes the chain editable. Undo restores the link. Use Assembly for exact STEP export; the kit exports simplified solids.
- **Fixes:** entering a number no longer consumes the next click. Reversed limits are rejected, and a slider drag takes one undo step. Short laptop screens and narrow displays have more room for the model and controls.

**Verification:** 31 of 31 JavaScript suites passed. The simulated-board browser checks passed for editing and motion (28), linear and follower behavior and STEP import (14), linked assembly and detail controls (9), and saving and reopening (6). These **57 browser checks** are separate from the earlier Hardware page tests. No physical motor was commanded. The preview does not validate collisions or loads. Firmware remains DCLabRobot 0.7.0.

**Source snapshot:** 75,085 physical lines across 251 files, including 69,816 nonblank lines. [Usage, test scope and breakdown by area](version%209.5/README.md#verification-and-code-size).

---

### v9.6 – `version 9.6\` (DC Lab workbench)

![Home, showing a selectable arm and joint controls](version%209.6/docs/v9.6_home.png)

- **First use:** the supplied DC Lab logo, a simpler navigation bar, a role-specific Guide for each workspace and a Daylight default. All eleven themes remain available. The app remembers earlier theme choices.
- **Home:** try the current arm with an independent pose. The selected joint is highlighted, the slider reports degrees or millimetres and **Edit robot** opens the right component. Linked builds return to Assembly. Fixed brackets and gear followers are not presented as extra actuators.
- **Projects:** the Project menu leads to manual saves and autosave copies. Project ZIPs remain distinct from reusable models and assemblies in Saved builds. A graphics fallback keeps project controls available without WebGL.
- **Assembly and Simulation:** illustrated starting points, keyboard access to the STEP picker, better spacing between the orientation cube and camera buttons, grouped URDF file actions and a Display menu. On phones, the simulation view comes before its controls.
- **Hardware:** separate single-motor and robot setup paths, collapsible panels and shortcuts to pins, graphs, saved configurations and calibration. Simulation status is distinct from an actual connection. Chart legends wrap to the available width. Late replies to a closed browser use the existing quiet WebSocket send path.

**Robot kit and equations · 13 Dec 2026 · in-place update**

- Replaced the thumbnail grid with a search list, a large model or numbered diagram and explicit confirmation. New starters have simplified housings and a matching finish. Saved designs retain their look. Finish matching, speed control, mark/recall and the one-time pose transfer to Main simulation are available without enabling a motor.
- Added sampled preview checks against the rendered geometry, floor and limits. Both kit playback and Hardware model Demo use the checked plan. The planner can reduce travel, hold a blocked joint still or stop. It is not a physical interlock or exact mesh collision guarantee. Fixed a skipped final sample in trajectory checks.
- **Equations** follows the selected link, joint values and current D-H or URDF source. Includes a geometric Jacobian, mount and tool transforms, mimic relationships, numerical matrices and a direct PDF download. Fixed preview-to-simulation pose transfer, gripper initialization and viewport framing when opening the worksheet.
- **Checks:** all 32 JavaScript suites passed with new numerical and motion coverage. Chrome checks included 385 sampled poses per generated starter, a modified arm, both simulation sources, phone layouts, an offline six-page D-H report and five-page URDF report. Body checks use approximations. No firmware changes or physical hardware checks; earlier Python suite results are historical.

**In-place update · 13 Dec 2026:** Classic moved from Home to **Simulation**. The revised menu replaces the split button with two choices: **Main simulation** for the project robot and **Classic simulation** for the original viewer. Verified both destinations, switching between six-axis and SCARA inside Classic, keyboard and mouse navigation, emulated touch, offline behavior, adjacent menus, dark and light themes, and 29 viewport widths. All 32 JavaScript suites passed again.

**Original verification:** all 32 JavaScript suites, 11 Python application suites and 37 browser workflow checks passed. The browser tests used isolated saves, including an assembly with six inserted sample parts, a project ZIP, an autosave and a simulated ESP32. No commands were emitted while adjusting the Home preview with that board connected. Firmware build suites were not rerun, and no physical motor test was performed. DCLabRobot remains at 0.7.0.

**Source snapshot:** 77,206 physical lines across 254 source files, 71,907 nonblank and 57,733 in the core application and library. [First steps and detailed counts](version%209.6/README.md) · [Desktop and mobile screenshots](version%209.6/docs/v9.6_workspaces.png)

---

### v9.7 – `version 9.7\` (Engineering studies and digital twin)

[Release notes](version%209.7/README.md) · [Illustrated book](version%209.7/docs/DC_Lab_9.7_User_Guide.pdf) · [Word](version%209.7/docs/DC_Lab_9.7_User_Guide.docx) · [Presentation](version%209.7/docs/DC_Lab_9.7_Presentation.pptx)

The release was copied independently, excluding previous projects, browser drafts and recordings. Existing 9.6 files were verified unchanged. Updated the kit, simulation, equation tools, observer, assembly and interface. The browser preview does not imply manufacturing acceptance or real motor operation. Hardware inputs are still assumptions pending an actual bench test. The firmware library is unchanged. Current snapshot: 258 files, 79,617 physical lines, 74,275 nonblank, 60,048 core lines.

### v9.8 – `version 9.8\` (Integrated workbench)

[New features](version%209.8/docs/DC_Lab_9.8_New_Features.pdf) · [Release and test notes](version%209.8/README.md) · [Clean public ZIP](Publish%209.8/DC_Lab_Robotic_Studio_9.8.zip)

New controls follow the existing DC Lab styles. The UI keeps its industrial kit, assembly editor, simulation, charts and Twin. Optional binary telemetry operates on the local browser hop only. The applied firmware protocol is unchanged. The browser test observed about 404 bytes per six-axis compact frame versus about 1,650 in JSON. No board speed or real-machine validation is implied. Source snapshot: 270 files, 81,681 physical lines, 76,268 nonblank and 61,629 core lines.

### v9.9 – `version 9.9\` (Interactive industrial workcell)

[Quick start, limits and verification](version%209.9/README.md#99--interactive-workcell) · [Workcell in Main Simulation](version%209.9/docs/v9.9_workcell.png)

- **Project Center** is available from the top bar, Home, Hardware and tool search. Saved thumbnails come from the active renderer. The existing version 2 ZIP manifest now includes optional object, transfer and waypoint counts. Older installs in recognized sibling folders are read-only sources on localhost; duplicate copies are filtered without moving files.
- **Save protection:** separate autosave and previous manual ZIP, create-only Save as, stale-write and stale-delete checks, rollback on failed replacement and browser-setting rollback on failed project open. Project recovery opens a working copy.

- The existing Cell page becomes Workcell: obstacle presets, primitives, benches, tables, fixtures and belts in one selectable hierarchy. Move and rotate with the bundled Three.js handles or synchronized numerical fields. A fixed base follows the support's top frame; unfixing preserves world pose.
- **Program → Pick & place** now builds Program 1 as a numbered sequence, instead of a single form in Workcell. Select parts and destinations in the viewport or lists. Check the tool path and cycle time, reorder or edit rows, run all or step one phase, and reset parts for replay. The two-part example uses belt sensing, grasp, lift, transfer, release and return. Stop retains the payload for explicit release. The original joint/Cartesian editor is under **Program → Waypoints**.
- Workcell now contains Scene and Monitor. Delete acts on the selected free scene object, never on a mounted, locked or held object or a text edit. Program rows keep references by ID; missing objects must be replaced explicitly. The existing project ZIP saves the ordered queue and taught starts. Older single picks load as drafts.
- Original FK, IK, Program and collision machinery remains in use. The 100 Hz clock samples robot motion and belt transport. Pick planning checks reachability, approaches, jaw motion and the carried object before playback. Attachment and release use the TCP-relative pose. No gripper, invalid IK or blocked motion is reported rather than forcing a result.
- Samples and monitoring include world tool pose, goal, tracking error, rates, conveyor and part state. Approximate capsule checks and kinematic support are not continuous collision detection or physical dynamics.
- Project ZIP format 2 gains a versioned layout record and optional detached imported descriptions/meshes. Old projects without it open empty. The Windows release keeps the public asset selection of 9.8. Controller protocol, Arduino library and Classic source are unchanged.

### v10 · Contact-driven Main Simulation

- Added a direct simulated Program 1 launcher, a single-transfer lesson and a conveyor exercise. The examples never overwrite an existing workcell. Work area framing, pickup and placement guides and support-relative landing spots reduce coordinate entry.
- Replaced the approximate centre trigger with finite, FK-driven finger contacts. A grip requires all pads on one eligible part. The same checks serve path preview, Program 1, manual close and jaw scrubbing. Early contact loss interrupts transport; release retains the world pose.
- Added automatic box orientation, per-transfer grip-axis override, stroke checks, phase playback, pause at grip, follow camera, individual touch indicators and replay. The planner, 100 Hz simulation clock, sampled collision system, Project Center and Classic remain in place.
- Kept the project ZIP and workcell schemas. Earlier installations are read-only sources. Simulation is not a force or dynamics solver. Next: compare predicted contacts and release locations against dimensioned test fixtures before considering force or slip models.

### v10.1 · Program timeline and continued pick sequences

- The **One block · three stops** lesson moves one block from Infeed through Buffer and Inspection to Outfeed. **+ Next stop** adds a move from the prior drop. **Continue** starts at the first pending row rather than running the completed prefix again.
- **Reset**, **Hold** and **Loop** operate at the cycle boundary, never between transfers. Automatic reset restores the robot, gripper, parts and belt phase; manual Reset parts remains available. Stop retains any held payload.
- The time ruler samples planned poses and the gripper, part and belt states. Jump by key, drag the playhead, exit a preview without changing the live scene or play from the selected time. Edit timing shifts later events by changing a pickup wait or waypoint dwell, not by overriding actuator limits.
- Saved workcells retain waits, end mode and Hold progress. Temporary timeline frames are excluded. Existing schema 1 workcells and format 2 ZIP projects remain readable. The public release uses ports 18101 and 18121 and recognises sibling 10.0 saves read-only. The next validation step remains comparing the model with physical fixture geometry, not claiming force or slip prediction.

## 4. Testing status per version

| Version | Automatic tests | Firmware compile | Hardware test |
|---|---|---|---|
| v1–v4 | – (checked by running the visualizer) | – | – |
| v5 | robot link, server WebSocket, hardware catalog | compiled during development (ESP32) | – |
| v6 | + kinematics / diagram | compiled during development (ESP32) | – (a separate TJA1050 + encoder test sketch is in `esp32_tja1050_encoder_test`) |
| v7 | + motor lab (sim), lab analysis | 7 examples + generated sketches, ESP32 / S3 / C3 (core 2.0.17) | – |
| v7.1 | + calibration (sim, miswired), calibration logic – **8 suites, all passing** | 7 examples + 7 generated sketches, ESP32 / S3 / C3 (core 2.0.17) | – |
| v7.2 | + platform (D-H ↔ joint-tree frames, URDF round trip, IK 25/25 random 6-DOF poses, limits, trajectories) – **9 suites**; Simulation 2.0 driven in a headless browser (6-DOF, SCARA, URDF demo, IK, linear move, program) | firmware unchanged (0.3.1) | – |
| v7.3 | + builder suite (templates, modules, limits, type changes, stats) and TCP equality D-H ↔ description ↔ URDF for all 8 templates, C/F joints, 2-/3-finger grippers, wall/ceiling mounts – **11 suites** (with sim_tools: collision, workspace, motion analysis); builder, Robot model and Simulation 2.0 driven in a headless browser (all templates, all 9 end effectors, mounts) | firmware unchanged (0.3.1) | – |
| v7.4 | + hw_arch (migration keeps the board config identical, every architecture path, catalog consistency, no motor power from MCU in any diagram) and test_servo_sim (servo on the simulated board) – **13 suites**; Joint hardware panel driven in a headless browser | DCLabRobot 0.4.0 compiled for ESP32 / ESP32-S3 / ESP32-C3 (servo + ODrive + DC + web-configured examples) | – |
| v7.4 beta | + step_import (STEP writer ↔ OpenCascade reader: names, colours, units, placements, true cylinders; automatic link assignment on the 6-DOF template; parts move rigidly with their link and follow FK; repeated components; alignment) – **14 suites, all passing**; STEP import driven in a headless browser (sample, file import, bad file, re-assign, reload, Simulation 2.0, remove) | firmware unchanged (0.4.0) | – |
| v7.5 | builder suite extended (default look, old saves keep their colours, schemes, arm body per robot / per joint, resize scales lengths and the tool point but not angles) + cad_robot (a 3D model is drawn only on its own robot, *Use it on this robot*, v7.4-beta settings) – **15 suites, all passing**; Robot Builder (8 templates, gallery pictures, schemes, arm bodies, resize + undo, snapshot, dark / light), Robot model panel and Simulation 2.0 driven in a headless browser, no page errors | firmware unchanged (0.4.0) | – |
| v7.6 | + design (the part generator runs on all 8 templates, 4 arm bodies, 4 linear styles, 9 tools, 6 bases and 7 awkward chains with a stand-in for Three.js; joint kinds: module / fork / through-module / rail / mast / boom / quill) – **16 suites, all passing**; Robot Builder (8 templates, schemes, dark / light), Robot model panel and Simulation 2.0 opened in headless Chrome, no page errors; self-collision sampled on 400 random poses per template and compared with v7.5 | firmware unchanged (0.4.0) | – |
| v7.7 | + assembly (starters, ideas, editing, six mate types, checks, robots as assemblies, joint import, STEP of 19 assemblies read back with OpenCascade: part count, names, colours, positions of nested parts) and test_builds_api (save, list, reopen, replace, delete, refused requests) – **18 suites, all passing**; the whole Builder flow driven in headless Chrome (idea → edit → save → play → mates → STEP → hardware axes → reload → reopen → robot kit hand-over), no page errors | firmware unchanged (0.4.0) | – |
| v7.8 | + cad_assembly (seven mate types, conflicts, dead points, degrees of freedom, joint axes, dragging, six sample parts mated into a 5-axis arm within 0.001 mm, Play, STEP export read back with OpenCascade, v7.7 builds as assemblies); test_builds_api also saves a build over 1 MB through the real server – **19 suites, all passing**; the whole flow driven in headless Chrome with real mouse clicks on faces (import → place → 10 mates → drag → Play → joints → hardware → save → reload → reopen → STEP / URDF → v7.7 build → robot arm kit), no page errors | unchanged (DCLabRobot 0.4.0) | none (no hardware change) |
| v7.8.1 (test) | + themes (all tokens in every theme, contrast of text, muted text and button labels, themes.css in step with themes.js, no fixed brand colours left in the styles) – **20 suites, all passing**; the assembly flow driven again in headless Chrome in the new layout (10 mates by mouse clicks, joints tab, Play, Export, Save, reload, Continue, robot kit, hardware joints), every theme looked at on the workspace, no page errors | unchanged (DCLabRobot 0.4.0) | none (no hardware change) |
| v7.9 | + cad_mates_plus, cad_export (mass, interference, STL, ZIP, URDF with meshes, ROS 2 package), control_tools (filters, identification, suggested gains tried on the true motor and on motors 30 % off), planner, project_file, test_v79_backend (network link to a simulated board, current, ROS bridge against a stand-in for rosbridge, recordings) – **26 suites, all passing**; in headless Chrome with real mouse clicks: edge and corner picked, range and gear mates added, Play with a collision, ZIP exports opened, Motor lab on the simulated board (identify, apply, step again), network connect, ROS bridge, project saved and opened, move around a pillar – no page errors | DCLabRobot 0.5.0 compiled for ESP32 (core 2.0.17): examples 01, 05 and 09; 392 KB without Wi-Fi, 851 KB with it | none: Wi-Fi link and current reading are untested on a board; ROS 2 untested with a real ROS system |
| v7.10 | + assembly_robot (D-H frames on 240 random chains of joint lines, the chain of an assembly, the sample kit as a robot with every drawn part compared with Play, gear followers, made-up assemblies with slides and side branches, base frame, hardware-joint plans) – **27 suites, all passing**; in headless Chrome: *Use as robot* on the sample kit and on the saved build *Sample arm*, Hardware page (robot from the parts, D-H table, hardware joints made or taken over), sent to the simulated board and followed by its encoders, Simulation 2.0, Robot kit (tile, kit tool, another template and back, detach), linked changes, reload – no page errors | firmware unchanged (0.5.0) | none: the robot follows the **simulated** board only |
| v8 | + project_package (ZIP with compression, set-up status, the sample arm as a project of 27 files read back by OpenCascade and put into another browser, kit robots, errors, autosave) and test_projects_api (store, list, picture, replace, delete, refusals, a ZIP copied in by hand) – **29 suites, all passing**; in headless Chrome: save from the Hardware page, the Project menu and the start page, the ZIP checked with Python, download and open in an emptied browser, continue from a save and from an autosave, old .json project, Robot kit robot, autosave by the clock – no page errors | firmware unchanged (0.5.0) | none: "on the board" was tried with the **simulated** board only |
| v9 | + hw_boards (26 boards, pin names, per-board checks, flash estimate, links, a sketch for every board, home switches), test_sketch_board (simulated Arduino Uno and Mega), test_homing (search, start on the switch, STOP, refused moves, a switch that never closes; simulated ESP32 and Uno) – **32 suites, all passing**; in headless Chrome with a simulated ESP32 and a simulated Arduino Uno: read from the board, home switch in the setup, Home and Home all, STOP during a search – no page errors | **DCLabRobot 0.6.0** compiled for ESP32 / S2 / S3 / C3 / FireBeetle 2 ESP32-E (core 2.0.17), Arduino Uno / Nano / Pro Mini / Mega 2560 / Leonardo / Micro (AVR 1.8.7) and STM32F103 Blue Pill; examples 01 and 10 to 14, sketches from the studio. Not compiled: Nano Every, Uno R4, Nano 33 IoT, Zero, Due, Pico, Black Pill, Teensy 4, ESP8266, ESP32-C6 | none: the other boards, homing and Bluetooth were tried with **simulated** boards only |
| v9.1 | + static_assets (nothing loaded from the internet, every named file and icon exists, a style for every Tailwind class) and test_firmware_host (the lite core of the library **run on the PC** against simulated hardware: steppers hold and follow, homing accuracy, watchdog, broken frames, traffic while telemetry is sent, ODrives through an MCP2515, CAN bus load, a dead CAN bus, DC motor PID; an Arduino Uno build and a 32-bit build) – **34 suites, all passing**; ESLint and ruff without errors; in headless Chrome: every page with a simulated ESP32 and a simulated Arduino Uno, the classic simulator, both versions measured – no page errors, no request to the internet | **DCLabRobot 0.6.1** compiled with all warnings on for Arduino Uno / Nano / Pro Mini / Leonardo / Micro / Mega 2560 (AVR 1.8.7), STM32F103 Blue Pill and ESP32 (core 2.0.17); examples 01, 03 and 11 to 14 | none: the fixes of 0.6.1 were found and checked in a **simulation** of the hardware. A list of 129 hardware tests is ready (`Hardware test v9.1\`), not done yet |
| v9.2 | + cad_tools (patterns locked to their first component, copies, exploded view, measure, bill of materials, mass, view cube), obstacles (boxes as rods, the collision check, a way around a post) and robot_link (board joint of every model joint, units, checks before a move, the speed limit of the stream); static_assets also checks the icons named in code – **37 suites, all passing**; ESLint without errors; in headless Chrome with real mouse clicks and keys: the whole Assembly in its new layout (mates by clicks, tree, menus, patterns, triad, measure, section, exploded view, interference, mass, bill of materials, appearance, view cube, shortcuts), the obstacles and Avoid, the Live tab with a simulated ESP32 – no page errors, no icon left undrawn | firmware unchanged (0.6.1) | none: the Live tab moved the **simulated** board only |
| v9.3 (test) | + hw_library (every part of the parts library complete and with its drawing, Use only for what the library drives, the search, and every driver gives the board config and the sketch of the first driver of its kind) – **38 suites, all passing**; ESLint without errors; 118 hardware set-ups give the same board config, sketch, checks and wiring diagram in v9.2 and v9.3; in headless Chrome with real mouse clicks and keys: the panel with its search, About windows, Use and filter, and with a simulated ESP32 an MCP2515 with ODrive joints sent to the board, enabled and stopped with Esc – no page errors, no icon left undrawn; every data-sheet link opened, every source read again against its numbers | firmware unchanged (0.6.1) | none: no new driver was connected to a board or a motor |
| v9.4 | + part_photos (every photograph exists, is small, has its credit and source), hw_new_hardware (configuration, sketch and checks of every new part), test_new_hardware_sim (simulated board), test_firmware_devices (566 checks of the chip code against the data sheets and simulated servos) and test_firmware_esp32 (the ESP32 part of the library **run on the PC**: 13 tests, 23 configurations of the studio) – **43 suites, all passing**; ESLint and ruff without findings; 8000 random and 2730 prepared set-ups give the same result in v9.3 and v9.4 but for the size estimate of the 32 KB boards; in headless Chrome with the simulated board: 57 checks (new hardware set up, sent, moved and read back; photographs; every page) – no page errors | **DCLabRobot 0.7.0**: 38 sketches without a warning from the library, for ESP32 / S2 / S3 / C3 / FireBeetle 2 ESP32-E (core 2.0.17), Arduino Uno / Mega 2560 / Leonardo (AVR 1.8.7) and STM32F103 Blue Pill: all 19 examples and 7 sketches from the studio; 85 more Uno and Leonardo sketches for the size estimate | none: the new hardware and the watchdog fix were checked in a **simulation** of the hardware only |
| v9.5 | Original Hardware page: **42 of 45 suites passed**, 3 skipped. Motor bench and card photo tests, 6,000 configuration comparisons with v9.4, 77 browser checks and 10 follow-ups. ESLint and ruff reported no issues. **Robot Kit update:** all 31 JavaScript suites and 57 browser checks passed. | Three firmware suites skipped at release (no compiler); library unchanged from v9.4. Not rerun for the Robot Kit. | Simulated board only; physical validation pending. |
| v9.6 | **32 JavaScript suites, 11 Python application suites and 37 Chrome workflow checks passed**. Includes the sample assembly save/reopen, URDF round trip, project ZIP and autosave, MCP2515 setup and simulated graphs. | Three firmware build suites not run; library unchanged from v9.5. | Simulated ESP32 only. No physical board or motor tested. |
| v9.7 | **33 JavaScript suites passed.** Chrome workflows with a simulated board, two-node data fixture, Smart Snap, report download, measured-versus-target trace, UI levels, regression and numerical checks. Physical board, firmware build and full Python suites not rerun. |
| v9.8 | **34 JS and 12 Python suites passed**, plus Chrome tests on the source and the clean download. Eleven external model files opened. CI configured, not yet run remotely. No hardware or board compilation claims. |
| v9.9 | **35 JavaScript and 15 Python suites passed**, TypeScript parity and three Chrome workflows on the simulated board. Included Project Center, recovery, save conflicts, Twin, waypoints, Program 1 ordering and step control, pointer manipulation, conveyor pickup, clean ZIP reopen, URDF meshes and Classic sweeps. Also verified a ZIP from the original 9.8 writer. | Three native firmware-host suites included; no target compilation or flashing in this release check. | Not tested on physical hardware. |
| v10 | **35 JavaScript and 15 Python suites passed**, TypeScript telemetry parity and four Chrome workflows using simulated boards. Includes contact loss, incompatible and separate objects, jaw sweep, custom landing, ordered belt feed, Classic, Project Center, earlier ZIP, mobile controls and clean release exercise. | Three firmware-host suites included. No target build or flashing. | No physical board or motor test. |
| v10.1 | **35 JavaScript and 15 Python suites passed**, TypeScript parity and all five Chrome workflows on the extracted Windows ZIP. Tested three linked drops, a fourth after reopening, timing edits, save during preview, reset, loop, conveyor feed, waypoint scrubbing, Classic, Twin, model exchange and project recovery. | Three firmware-host suites included. No embedded target build or flashing. | Simulated board only. |

---

## 5. How to run each version

| Version | Command (from its folder) |
|---|---|
| v1–v3 | `python robot_visualizer.py` (or `_2`, `_3`) → http://localhost:8000 |
| v4 | `python "version 4\robot_visualizer_4.py"` |
| v5, v6 | `python dc_lab_studio.py` (v6 also: `Start Studio.bat`, `python tools/simulated_board.py`) |
| v7 | `python dc_lab_studio.py`, or `python tools/simulated_board.py --lab` |
| v7.1 | `python dc_lab_studio.py`, or `python tools/simulated_board.py --calibrate --miswired` |
| v7.2 | `python dc_lab_studio.py --page sim2` (Simulation 2.0), or any v7.1 command |
| v7.3 | `python dc_lab_studio.py --page builder` or `Start Robot Builder.bat`, or any v7.2 command |
| v7.4 | same commands as v7.3; Hardware connection → Hardware control → *Joint hardware & wiring* |
| v7.4 beta | same commands as v7.4; `Start Robot Builder.bat` → *3D model* slot → **Sample arm** or **Import STEP** |
| v7.5 | same commands as v7.4 beta; `Start Robot Builder.bat` → template gallery, *Look & size* slot |
| v7.6 | same commands as v7.5; `Start Robot Builder.bat` → pick a template, joint slot → *Linear axis*, *Look & size* slot |
| v7.7 | same commands as v7.6; `Start Robot Builder.bat` opens the Builder: type an idea or pick a starter; robot arms open in the robot arm kit |
| v7.8 | same commands as v7.7; `Start Assembly.bat` opens the Assembly workspace (*Try the sample arm*, or *Import STEP files*); `Start Robot Builder.bat` opens the robot arm kit |
| v7.8.1 (test) | same commands as v7.8; the palette button at the top right changes the theme |
| v7.9 | same commands as v7.8.1; new: `python tools/simulated_board.py --tcp 3333` or `Start Studio (simulated board on the network).bat`, then Hardware → Network → `127.0.0.1:3333` |
| v7.10 | same commands as v7.9; `Start Assembly.bat` → *Try the sample arm* (mate it) or open a saved build → **Use as robot** → Hardware page |
| v8 | same commands as v7.10; `Start Studio.bat` → the start page shows the robot, the saved projects and autosave; Hardware page → **Save project** |
| v9 | same commands as v8; new: `Start Studio (simulated Arduino Uno).bat` or `python tools/simulated_board.py --board uno` (also `mega2560`, `bluepill` ...); Hardware page → choose the board; Live control → **Home** |
| v9.1 | same commands as v9, and no internet is needed any more; `python tests/test_firmware_host.py` runs the library on the PC (needs a C++ compiler: `pip install ziglang`); `python tools/build_css.py` after a new Tailwind class was used on a page |
| v9.2 | same commands as v9.1; `Start Assembly.bat` → *Try the sample arm* → *Insert all* → **Mate** (M); the commands are in the ribbon, the right mouse button opens a menu, **?** lists the keys. `Start Studio (simulated board).bat` → Simulation → tab **Cell** (obstacles) and tab **Live** (the real robot; here the simulated one) |
| v9.3 (test) | same commands as v9.2; `Start Studio.bat` (or `Start Studio (simulated board).bat`) → Hardware → *Joint hardware & wiring*: type in **Search the parts library** or click **Browse all 64 parts**; **About** on a card opens its numbers, pins and data sheet (the data sheet needs the internet); **Use** sets it for the picked joint. Stop a studio of another version first, or start this one on another port (`python dc_lab_studio.py --port 8010`): the browser keeps its data per address |
| v9.4 | same commands as v9.3; `Start Studio (simulated board).bat` → Hardware: the parts show photographs; in *Joint hardware & wiring* choose *SilentStepStick TMC5160*, *RC servo on a PCA9685 board*, a *DYNAMIXEL* or *Pololu VNH5019 carrier* in step 3, or an AS5048, TLE5012B or AMT21 in the encoder list; **Send to board** (the simulated board answers as library 0.7.0-sim). For a real ESP32: install `Arduino Library - Updated v0.7.0` in the Arduino IDE first and upload the sketch again. `python tests/test_firmware_esp32.py` runs the ESP32 code on the PC (needs a C++ compiler: `pip install ziglang`, and ArduinoJson 7 in the Arduino IDE) |
| v9.5 | same commands as v9.4; `Start Studio (simulated board).bat` → **Connect hardware** on the start page (or *Hardware* in the top bar) → the two cards. **Motor testing**: set up the motor in step 1 and press **Send to board**, watch and tune it in step 2, **Save** it or **Put on this joint** in step 3; **Calibration** is the tab beside it. **Connect to robot arm**: Hardware control and the Robot model; **Send to board** there puts the robot back. `Start Motor testing (simulated board).bat` opens Motor testing at its graphs. **Robot kit** → **Templates** → **Custom** → **Create robot**. Select a joint and press **Detail** or **Preview**. |
| v9.6 | From `version 9.6\`, open `Start Studio.bat` or `Start Studio (simulated board).bat`. Choose **J2** on Home, move the preview slider, then **Edit robot**. **Guide** follows the workspace. **Project → Saved projects** returns to the manual saves and autosaves. |
| v9.7 | Open `Start Studio (simulated board).bat` in `version 9.7\` for initial evaluation. Switch to Engineering → Robot kit → Drive. In Main simulation try Loads, Equations and Twin. **Guide** opens the manuals and slides. |
| v9.8 | Open `Start Studio (simulated board).bat`, then Guide → New in 9.8. Ctrl+K opens search. Hardware offers Virtual motor and Connection check. |
| v9.9 | Open `Start Studio (simulated board).bat` → Simulation → Main simulation → Program → Pick & place. With the standard 6-DOF arm in an empty layout choose Load two-part example → Check path → Run or Step. Use Workcell for Scene and Monitor. |
| v10 | In `version 10\`, open `Start Pick and Place.bat` → **Single transfer → Pause at grip → Run → Grip camera**. **Step** lifts the part. **Resume** finishes the transfer. The regular launchers and **Simulation → Pick & place** also remain available. |
| v10.1 | Use the same `Start Pick and Place.bat` launcher → **One block · three stops → Run**. To extend an already placed block select **On finish → Hold** before running, then **+ Next stop → Add transfer → Continue**. **Check path** opens the pick timeline, **Timeline** opens the waypoint ruler. |

First time for v5 and later: `pip install -r requirements.txt` (aiohttp, pyserial).

---

## 6. Suggested next steps

**Release checklist:** For each release or in-place update, refresh the README and this history together. Date the progress checkpoint, record changes, tests passed or skipped, hardware evidence and the next milestone. Refresh screenshots and source counts when they change. Explain any change in roadmap estimates.

1. **Real-hardware bring-up with the test list** (`Hardware test v9.1\DC_LAB_Hardware_Test_List_v9.1.docx`): MKS ODrive Mini over USB first (ESP32, then an Arduino Uno with an MCP2515 module, both with **library 0.7.0**: on an ESP32 the libraries up to 0.6.1 can set the motors to idle by mistake, see v9.4; note in the results whether `WATCHDOG` ever appears while the studio is connected); a home switch at low speed; an encoder on the joint; then Wi-Fi and Bluetooth; check the current reading against `odrivetool`; then a stepper or DC motor driven by the board, with the calibration wizard and *Identify* in the Motor lab. Compare what the board does with what `tests/test_firmware_host.py` says it does. **Then act on the results, the safety ones first**: a drive that stays enabled when the board restarts or loses its USB power (the library sets every drive to idle when the board starts; the watchdog of the ODrive itself for a board that is off), Esc on every page, the motors when the last page is closed; after that the messages and starting values the list points at, and the lite core writes the CAN state in small letters like the ESP32.
2. **Try the Live tab of the Simulation on the real robot** (new in v9.2, so far moved the simulated board only), once the first moves of the test list work: one joint, a speed limit of 5 °/s, a move of a few degrees, a hand on the stop; then all joints; then a short program with *Follow the simulation*. Note how smoothly the robot follows at the baud rate and telemetry rate in use, and whether STOP and Esc act at once.
3. **Compile and try the boards that were not compiled** for v9: install their Arduino cores (Pico, Uno R4, SAMD, Due, Teensy, ESP8266, Nano Every, ESP32 core 3 for the C6).
4. **Try the ROS 2 side for real**: build the exported package with `colcon`, start RViz, connect the bridge.
5. **Built-in CAN** of the STM32, Teensy, Uno R4 and Due in the library; the custom closed-loop stepper PCB.
6. **Frequency-response test and auto-tuning** in the Motor lab; a current sensor for motors driven by the board.
7. **Parts deeper than the first level of a STEP file**, and commands from ROS 2 to the motors (ros2_control).
8. **Robots with branches** from an assembly (grippers with two moving fingers, parallel linkages): v7.10 takes one chain.
9. **One message that moves all joints** (and a telemetry rate the board limits to what its link carries), so that small boards with a 64-byte serial buffer cannot be overrun, and so that the Live tab of v9.2 can send a pose in one piece and a program that is timed on the board (the ESP32 code runs on the PC since v9.4: a message like this can be tried there first).
10. **In the Assembly**: several components selected at once (Ctrl-click, a box drawn with the mouse), sub-assemblies that can be opened, a pattern that can be changed after it was made, mirror; obstacles of the Simulation taken from a STEP file instead of typed in.
11. **The hardware of library 0.7.0 on the bench, one part at a time**, each with the mechanics free to turn: a DC bridge with three pins and an AS5048A first; a PCA9685 with one servo; a TMC5160 at a low motor current; a DYNAMIXEL behind its half-duplex buffer (ID and bit rate set with DYNAMIXEL Wizard first); an AMT21 or a TLE5012B. Compare what each part does with what `tests/test_firmware_esp32.py` says it does, and correct the library where the real part differs. Also one driver of each older kind (a TMC2208 or a TB6600 with a stepper, a DRV8833 with a small DC motor), and an ODrive S1, Pro or Micro if one is there, the first moves with care. Then: put the parts library and the new hardware into the documentation; field-oriented control for the SimpleFOC boards; a current sensor and more encoders; the hardware of 0.7.0 on boards that are not an ESP32 (it needs the room of an Arduino Mega or an STM32); compile the library with ESP32 Arduino core 3.
