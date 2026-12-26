# Hi, I'm yk 👋 / 你好，我是 yk

电子信息科学与技术本科生，正在学习机器人软件与无人机自主导航。我希望从可复现的数学、控制和状态估计实验出发，逐步完成 SLAM、规划与 PX4 仿真集成。

I am an Electronic Information Science and Technology undergraduate learning robotics software and UAV autonomy. My goal is to build from reproducible experiments in robot math, control, and state estimation toward SLAM, planning, and PX4 simulation.

## Current focus / 当前方向

- **Robot fundamentals / 机器人基础** — C++17、Python、坐标变换、PID 和确定性测试。C++17, Python, coordinate transforms, PID, and deterministic tests.
- **Perception and navigation / 感知与导航** — 占据栅格、位姿估计、激光 SLAM 与路径规划的分阶段实现。Stepwise work on occupancy mapping, pose estimation, LiDAR SLAM, and planning.
- **UAV software / 无人机软件** — 轨迹分析、ROS/ROS 2 与 PX4 仿真学习。Trajectory analysis and learning toward ROS/ROS 2 and PX4 simulation.

## Projects / 项目

| Repository / 仓库 | What is available now / 当前可查看的内容 | Next milestone / 下一步 |
| --- | --- | --- |
| [Robotics-Cpp](https://github.com/ykPuuu/Robotics-Cpp) | [C++17 PID and `Pose2` library](https://github.com/ykPuuu/Robotics-Cpp/blob/main/include/robotics.hpp), [first-order simulation](https://github.com/ykPuuu/Robotics-Cpp/blob/main/src/main.cpp), [CMake tests](https://github.com/ykPuuu/Robotics-Cpp/blob/main/tests/test.cpp). Includes point transforms, pose composition, and inverse. / PID、二维坐标变换、位姿组合与求逆，以及可运行测试。 | Add a measured response comparison and introduce Eigen with tests. / 对比控制响应，并用测试引入 Eigen。 |
| [UAV-Autonomous-Navigation](https://github.com/ykPuuu/UAV-Autonomous-Navigation) | [Python trajectory analysis](https://github.com/ykPuuu/UAV-Autonomous-Navigation/blob/main/analyze.py) with CSV validation, position RMSE, maximum error, and traveled distance. Includes [synthetic samples](https://github.com/ykPuuu/UAV-Autonomous-Navigation/blob/main/samples/synthetic.csv) and [tests](https://github.com/ykPuuu/UAV-Autonomous-Navigation/blob/main/test_analyze.py). / 合成轨迹的离线分析与测试。 | Define coordinate frames and timestamp alignment, then evaluate recorded data. / 明确坐标系与时间对齐，再分析记录数据。 |
| [SLAM-From-Scratch](https://github.com/ykPuuu/SLAM-From-Scratch) | [Learning plan](https://github.com/ykPuuu/SLAM-From-Scratch/blob/main/README.md). The repository currently contains documentation only. / 目前仓库只有学习规划文档。 | Implement the first runnable occupancy-grid module and tests. / 实现首个可运行的占据栅格模块与测试。 |

## Reproduce a result / 复现一个结果

`Robotics-Cpp` uses CMake and CTest. The Windows Release build completed with MSVC 19.44 and CMake 4.3.1 on 2026-12-23, with 1/1 CTest test passing. The toy PID simulation reported a position of `0.985254` at 10 s for a unit-step target. / `Robotics-Cpp` 可通过 CMake 与 CTest 复现。上述数字来自软件仿真。

```bash
git clone https://github.com/ykPuuu/Robotics-Cpp.git
cd Robotics-Cpp
cmake -S . -B build
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

`UAV-Autonomous-Navigation` has a four-sample synthetic trajectory that can be analyzed with `python analyze.py samples/synthetic.csv`. Its [README](https://github.com/ykPuuu/UAV-Autonomous-Navigation#readme) records the input format and synthetic metrics. / 无人机仓库提供四条合成轨迹样本、分析命令和指标说明。

## Hardware and learning path / 硬件与学习路线

Available for future experiments / 后续实验可用设备：Livox Mid-360、RealSense D435i、RK3588、Pixhawk 6C Mini、STM32。设备集成和真机结果将在完成实验并留下可复现记录后更新。

Robot math and C++ → occupancy mapping and estimation → ROS/ROS 2 interfaces → PX4 simulation and trajectory evaluation. / 机器人数学与 C++ → 占据栅格和状态估计 → ROS/ROS 2 接口 → PX4 仿真与轨迹评估。

## Project notes / 项目说明

These repositories are AI-assisted learning projects. I label software experiments and synthetic data explicitly, document code and test entry points, and will credit third-party projects and their licenses when integrating them. Hardware flight results have not been published here. / 这些仓库包含 AI 辅助生成的学习代码。软件实验和合成数据均明确标注，第三方项目集成时将注明来源及许可证。目前主页未发布真机飞行结果。
