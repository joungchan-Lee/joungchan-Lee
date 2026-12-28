# Hi, I'm LEE JOUNGCHAN 

**An automotive engineering student who builds autonomous driving systems that actually make it to the finish line on real vehicles.**
I study Future Automotive Engineering at Yeungnam University and led the autonomous driving club **MANIAC** as president in 2026. Over 16 months, I competed in 8 autonomous driving competitions.
I have been evolving a single autonomous driving stack (GPS path tracking + LiDAR obstacle avoidance + camera perception + a mission state machine) to fit each competition's environment and rules.

---

## 🏆 Highlights
- **Grand Prize (1st), HL FMA 2026 자율주행 경진대회** — HL Group, Sep 2026
- **Grand Prize (1st), 2026 미래형 이동수단 자작 경진대회** — Aug 2026
- 3rd Place, 국제대학생 EV 자율주행 경진대회 — Mar 2026
- 3rd Place, 2025 자율주행 모빌리티 레이싱대회 — Nov 2025
- 3rd Place, 2025 대학생 창작 모빌리티 경진대회 — Oct 2025
- Bronze Prize, 2026 YU 창의적 종합설계 경진대회 (emergency vehicle avoidance system) — Oct 2026
- Autonomous driving demo featured on 대구MBC「시민의 품격」 — Sep 2025

## 🚗 What I've Worked On
| Area | Experience |
|---|---|
| Planning | Extended a DWA-based real-time obstacle avoidance planner (drivable corridor filter, speed-adaptive trajectories, speed-dependent E-stop) |
| Control | Pure Pursuit path tracking, speed-adaptive Pure Pursuit (look-ahead and steering limit scaled by speed), per-section speed and steering tuning, hill-hold stop control |
| Perception | 2D/3D LiDAR point cloud clustering, YOLO traffic light and sign detection, camera lane detection |
| Localization | RTK-GNSS setup (u-blox, NTRIP), GPS·IMU Kalman filter fusion with dead reckoning when GPS is unstable, experiments on positioning errors, LiDAR-based driving in GPS-denied zones |
| Parking | T-parking state machine with 2D LiDAR feedback |
| Simulation | MORAI simulator integration (UDP, rosbridge) |

## 🛠 Tech Stack
**Language** &nbsp; C++ · Python
**Framework** &nbsp; ROS1 (Noetic) · PCL · Eigen · OpenCV · YOLO (Ultralytics)
**Platform** &nbsp; ERP-42 · ERP-Racing (1/2 scale) · HENES (1/5 scale) · MORAI Simulator
**Sensor** &nbsp; Velodyne VLP-16 · RPLiDAR A3/S3 · Webcam · u-blox F9P GNSS · IMU

## 📂 Featured Projects
| Project | Summary |
|---|---|
| [MANIAC: One Year of Autonomous Driving](https://github.com/joungchan-Lee/maniac-autonomous-driving) | A logic-and-operations portfolio showing what improved at each competition |
| [2026 미래형 이동수단 자작 경진대회 (1st)](https://github.com/joungchan-Lee/maniac-autonomous-driving/tree/main/03_future_mobility_2026) | Simple, robust driving under a heat wave and a 2D-LiDAR-only rule; LiDAR-based T-parking |
| [국제대학생 EV 자율주행 경진대회 (3rd)](https://github.com/joungchan-Lee/maniac-autonomous-driving/tree/main/02_jeju_ev_2026) | DWA upgrades for a 6-car simultaneous race; handling GPS positioning failures on site |
| [2026 대학생 AI·S/W 모빌리티 경진대회 (MORAI)](https://github.com/joungchan-Lee/maniac-autonomous-driving/tree/main/05_morai_2026) | LiDAR driving in GPS-denied tunnels; a retrospective on over-conservative design |

## 💡 How I Work
- **The environment drives the design** — I re-chose sensors and algorithms for indoor tracks, heat waves, and simulators.
- **Simple and robust logic** — I favor what keeps working on site until the end.
- **Balancing safety and performance** — I aim to size safety margins quantitatively to fit the goal.

## 📫 Contact
- Email: `wjdcks2918@naver.com`
