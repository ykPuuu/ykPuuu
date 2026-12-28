# Hi, I'm yk 👋 / 你好，我是 yk

电子信息科学与技术本科生，正在学习机器人软件与无人机自主导航。我希望从可复现的数学、控制和状态估计实验出发，逐步完成 SLAM、规划与 PX4 仿真集成。

I am an Electronic Information Science and Technology undergraduate learning robotics software and UAV autonomy. My goal is to build from reproducible experiments in robot math, control, and state estimation toward SLAM, planning, and PX4 simulation.

## Current focus / 当前方向

- **Robot fundamentals / 机器人基础** — C++17、Python、坐标变换、PID 和确定性测试。C++17, Python, coordinate transforms, PID, and deterministic tests.
- **Perception and navigation / 感知与导航** — 占据栅格、位姿估计、激光 SLAM 与路径规划的分阶段实现。Stepwise work on occupancy mapping, pose estimation, LiDAR SLAM, and planning.
- **UAV software / 无人机软件** — 轨迹分析、ROS/ROS 2 与 PX4 仿真学习。Trajectory analysis and learning toward ROS/ROS 2 and PX4 simulation.

## Project / 项目

### [wire-approach-uav](https://github.com/ykPuuu/wire-approach-uav)

让无人机自主飞到**不带电**导线的正下方并平稳悬停。避障规划会绕开导线，而这里需要贴近它，所以最后一段的找线与接近单独实现。项目 fork 自 [Diff-Planner](https://github.com/DifferentialRobotics/Diff-Planner)，我新增的部分是 [`line_approach`](https://github.com/ykPuuu/wire-approach-uav/tree/main/src/line_approach) 包。

Fly a UAV to a stable hover directly below a **de-energized** wire. Obstacle-avoidance planners steer around wires, so the final approach needs its own module. The project is a fork of [Diff-Planner](https://github.com/DifferentialRobotics/Diff-Planner). My addition is the [`line_approach`](https://github.com/ykPuuu/wire-approach-uav/tree/main/src/line_approach) package.

| Stage / 阶段 | Status / 状态 |
| --- | --- |
| Interface review / 接口核查 | Done / 已完成 |
| Offline wire detection, C++17 / 离线找线 | Simulation meets the target at 1–4 m, not at 5 m / 仿真 1～4 m 达标，5 m 未达标 |
| Approach control and closed-loop simulation / 接近控制与闭环仿真 | Next / 下一步 |
| ROS 1 nodes, full simulation, onboard tests / 在线节点、全流程仿真、上机测试 | Not started / 未开始 |

Detection rate on synthetic sparse Mid-360 scans, target ≥ 95% / 合成 Mid-360 稀疏点云上的识别率，目标不低于 95%：

| Distance to wire / 到导线距离 | 1 m | 2 m | 3 m | 4 m | 5 m |
| --- | --- | --- | --- | --- | --- |
| Detection rate / 识别率 | 98.6% | 97.4% | 96.2% | 95.3% | 90.0% |

These are simulation results only. The module has not been tested on real recordings and sends no flight commands. Methods and limits are in the [report](https://github.com/ykPuuu/wire-approach-uav/blob/main/src/line_approach/docs/report.md). / 以上仅为仿真结果，尚未用真实录包验证，模块也不发送飞行指令。方法与限制见[评估报告](https://github.com/ykPuuu/wire-approach-uav/blob/main/src/line_approach/docs/report.md)。

## Reproduce a result / 复现一个结果

On Ubuntu 20.04 with ROS Noetic, without any hardware. The script builds the package, runs four test groups, the synthetic benchmarks, and a synthetic rosbag replay. / 在 Ubuntu 20.04 + ROS Noetic 下运行，无需硬件。脚本会编译模块，并运行四组测试、合成评估和合成录包回放。

```bash
git clone https://github.com/ykPuuu/wire-approach-uav.git
cd wire-approach-uav/src/line_approach
source /opt/ros/noetic/setup.bash
bash tools/verify.sh
```

## Hardware and learning path / 硬件与学习路线

Available for future experiments / 后续实验可用设备：Livox Mid-360、RealSense D435i、RK3588、Pixhawk 6C Mini、STM32。设备集成和真机结果将在完成实验并留下可复现记录后更新。

Robot math and C++ → occupancy mapping and estimation → ROS/ROS 2 interfaces → PX4 simulation and trajectory evaluation. / 机器人数学与 C++ → 占据栅格和状态估计 → ROS/ROS 2 接口 → PX4 仿真与轨迹评估。

## Project notes / 项目说明

My work here is AI-assisted. I label software experiments and synthetic data explicitly, document code and test entry points, and credit third-party projects and their licenses. Hardware flight results have not been published here. / 这里的代码由 AI 辅助编写。软件实验和合成数据均明确标注，第三方项目注明来源及许可证。目前主页未发布真机飞行结果。
