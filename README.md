<div align="center">

<!-- Header Banner (capsule-render) -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:0f4c81,100:00b4d8&height=210&section=header&text=c9476k&fontSize=58&fontColor=ffffff&fontAlignY=38&desc=Robotics%20%C2%B7%20Embodied%20AI%20%C2%B7%20Verifiable%20Engineering&descAlignY=62&descSize=18&animation=fadeIn" alt="c9476k Header Banner" />

<!-- Typing Animation (readme-typing-svg) -->
<a href="https://github.com/c9476k">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=3200&pause=1200&color=38BDF8&center=true&vCenter=true&width=720&height=42&lines=ROS+2+Humble+%C3%97+Gazebo+%C3%97+DeepSeek+Mobile+Manipulation;SLAM+%C2%B7+Nav2+%C2%B7+MoveIt+2+%C2%B7+YOLOv5+Real-Time+Perception;pytest+%26+launch_testing+%E2%80%94+Evidence+Over+Claims" alt="Typing SVG" />
</a>

<p>
  <img src="https://img.shields.io/badge/Focus-Robotics_%26_Embodied_AI-0f4c81?style=flat-square" alt="Focus" />
  <img src="https://img.shields.io/badge/Stack-ROS_1_%26_ROS_2_Humble-22314E?style=flat-square&logo=ros&logoColor=white" alt="ROS" />
  <img src="https://img.shields.io/badge/Principle-Reproducible_First-059669?style=flat-square" alt="Principle" />
  <img src="https://komarev.com/ghpvc/?username=c9476k&style=flat-square&color=00b4d8&label=Profile+Views" alt="Profile Views" />
</p>

**让机器人听懂任务、走对路径、抓稳物体——并且每一项结论都可复现。**  
*Building closed-loop robotics systems across perception, LLM planning, navigation, manipulation, and automated verification.*

</div>

---

### `$ ros2 topic echo /developer/profile --once`

```yaml
node: /c9476k
role: Robotics & Autonomous Systems Builder
pipeline:
  perception:  [YOLOv5, 2D LiDAR, RGB Camera, OpenCV]
  reasoning:   [DeepSeek Function Calling, Two-Stage Task Planner]
  motion:      [Nav2 (AMCL/MPPI/EKF), move_base (DWA), MoveIt 2, 6-DOF Arm]
  simulation:  [Gazebo Classic 11, Gazebo 9, URDF/Xacro, RViz]
  validation:  [pytest, launch_testing, Offline Geometry Checks, Log Evidence]
philosophy:    "Honest boundaries. Reproducible results. Document every pitfall."
```

---

### Closed-Loop Engineering

```text
┌───────────────────┐     ┌───────────────────────┐     ┌─────────────────────┐     ┌─────────────────────────┐
│  1. Perception    │ ──▶ │  2. LLM & Planning    │ ──▶ │  3. Motion & Action │ ──▶ │  4. Verification        │
│  YOLOv5 · LiDAR   │     │  DeepSeek · Nav2      │     │  6-DOF Arm · Patrol │     │  pytest · launch_test   │
│  Latest-frame Q   │     │  gmapping · AMCL/EKF  │     │  Retry & Skip Logic │     │  Offline Repro · Logs   │
└───────────────────┘     └───────────────────────┘     └─────────────────────┘     └─────────────────────────┘
```

---

### Featured Projects

<table>
  <tr>
    <td colspan="2" width="100%">
      <h3><a href="https://github.com/c9476k/LLM-PickPlace">LLM-PickPlace</a> &nbsp;<img src="https://img.shields.io/github/stars/c9476k/LLM-PickPlace?style=flat-square&color=f59e0b" alt="Stars" /> &nbsp;<img src="https://img.shields.io/badge/ROS_2_Humble-DeepSeek-0f4c81?style=flat-square" alt="ROS 2 DeepSeek" /></h3>
      <p><b>LLM 驱动的移动抓取机器人（ROS 2 Humble + Gazebo Classic 11 + DeepSeek）</b><br />
      通过两阶段大模型将自然语言或随机应用题转化为结构化搬运方案（如 <code>[red,4,A;blue,1,C]</code>），衔接 Nav2 自主导航、六轴机械臂 IK 抓取、LinkAttacher 吸附与 coStudio 可视化看板，形成端到端闭环。</p>
      <ul>
        <li><b>核心实现</b>：<code>deepseek_all_controller.py</code>（2,051 行控制编排）、<code>ai.py</code>（648 行独立解题器）、坐标自动扫描与动态障碍脚本</li>
        <li><b>量化验证</b>：方块两两间距 ≥ 2 m（<b>45 / 45 对，最小 2.454 m</b>）；任务解析离线校验全部通过；底盘轮加速度调优 <b>1.0 → 3.0 rad/s²</b></li>
        <li><b>工程透明</b>：清晰标注第三方 <code>yzbot</code> 基础与本人贡献，沉淀 TF、物理参数与目标容差调试记录</li>
      </ul>
      <p>
        <a href="https://github.com/c9476k/LLM-PickPlace/blob/main/portfolio/README.md"><b>📖 项目文档</b></a> ·
        <a href="https://github.com/c9476k/LLM-PickPlace/blob/main/portfolio/docs/architecture.md"><b>🧭 系统架构</b></a> ·
        <a href="https://github.com/c9476k/LLM-PickPlace/blob/main/portfolio/docs/llm-solver.md"><b>🧠 解题设计</b></a> ·
        <a href="https://github.com/c9476k/LLM-PickPlace/blob/main/portfolio/docs/debugging-log.md"><b>🛠️ 调试记录</b></a> ·
        <a href="https://github.com/c9476k/LLM-PickPlace/tree/main/portfolio/verification"><b>✅ 离线校验</b></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/c9476k/smart-patrol">smart-patrol</a></h3>
      <p><b>智慧社区移动巡检机器人</b><br />
      <sub>ROS 1 · Gazebo 9 · YOLOv5 · gmapping · AMCL</sub></p>
      <ul>
        <li>虚拟社区建图、定位与 DWA 局部规划调优，发布初始位姿锚定世界坐标系</li>
        <li><b>13 个航点</b>自主循环巡航（<code>auto_patrol.py</code>），支持超时重试 2 次与异常跳过</li>
        <li>YOLOv5 <b>6 类目标检测</b>：采集与推理线程解耦、单帧队列丢旧帧、<code>0.1 s</code> 过期丢弃、修复 BGR/RGB 通道顺序</li>
        <li>实训报告记录：虚拟机 CPU 下约 <b>8–12 FPS</b>（80–120 ms/帧）</li>
      </ul>
      <p>
        <a href="https://github.com/c9476k/smart-patrol#readme"><b>📖 README</b></a> ·
        <a href="https://github.com/c9476k/smart-patrol/blob/main/scripts/auto_patrol.py"><b>巡航节点</b></a> ·
        <a href="https://github.com/c9476k/smart-patrol/blob/main/scripts/yolo_unified_detector.py"><b>检测节点</b></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/c9476k/ros2-robot-test-automation">ros2-robot-test-automation</a></h3>
      <p><b>ROS 2 自动化测试两层演示</b><br />
      <sub>ROS 2 Humble · pytest · launch_testing · Shell</sub></p>
      <ul>
        <li>纯 Python 状态机逻辑与 ROS 运行时解耦：<b>5 个</b>毫秒级单元测试 + <b>1 个</b>真实拉起节点的集成测试（<b>6/6 通过</b>）</li>
        <li>覆盖合法/非法状态转移、安全停机路径、速率边界及非法参数退出码 1</li>
        <li>提供 <code>run_regression.sh</code> 一键回归、原始日志与截图渲染脚本，并真实捕获过残留发布者导致的 <code>seq</code> 异常</li>
      </ul>
      <p align="center">
        <a href="https://github.com/c9476k/ros2-robot-test-automation/blob/main/docs/TEST-RUN.md">
          <img width="96%" src="https://raw.githubusercontent.com/c9476k/ros2-robot-test-automation/main/docs/screenshots/00-summary.png" alt="ros2-robot-test-automation 6/6 passed" />
        </a>
      </p>
      <p>
        <a href="https://github.com/c9476k/ros2-robot-test-automation/blob/main/docs/TEST-RUN.md"><b>🧪 实测记录</b></a> ·
        <a href="https://github.com/c9476k/ros2-robot-test-automation/blob/main/run_regression.sh"><b>一键回归</b></a>
      </p>
    </td>
  </tr>
</table>

---

### Tech Stack

<div align="center">

**Robotics & Simulation**  
<img src="https://img.shields.io/badge/ROS_2-Humble-22314E?style=flat-square&logo=ros&logoColor=white" alt="ROS 2 Humble" />
<img src="https://img.shields.io/badge/ROS_1-Gazebo_9-22314E?style=flat-square&logo=ros&logoColor=white" alt="ROS 1" />
<img src="https://img.shields.io/badge/Gazebo-Classic_11_%26_9-F58113?style=flat-square&logo=gazebo&logoColor=white" alt="Gazebo" />
<img src="https://img.shields.io/badge/Nav2-AMCL_%7C_MPPI_%7C_EKF-0f4c81?style=flat-square" alt="Nav2" />
<img src="https://img.shields.io/badge/MoveIt_2-6--DOF_Arm-1d4ed8?style=flat-square" alt="MoveIt 2" />
<img src="https://img.shields.io/badge/ros2__control-URDF_%2F_Xacro-334155?style=flat-square" alt="ros2_control" />
<img src="https://img.shields.io/badge/RViz_%26_coStudio-Visualization-0284c7?style=flat-square" alt="Visualization" />

**Perception & Embodied AI**  
<img src="https://img.shields.io/badge/DeepSeek-Function_Calling-4F46E5?style=flat-square" alt="DeepSeek" />
<img src="https://img.shields.io/badge/YOLOv5-Object_Detection-00B4D8?style=flat-square" alt="YOLOv5" />
<img src="https://img.shields.io/badge/PyTorch-Inference-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
<img src="https://img.shields.io/badge/OpenCV-Image_Pipeline-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV" />

**Languages, Build & Testing**  
<img src="https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/C%2B%2B-Plugin_Patch-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
<img src="https://img.shields.io/badge/Shell-Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Shell" />
<img src="https://img.shields.io/badge/CMake-catkin_%2F_colcon-064F8C?style=flat-square&logo=cmake&logoColor=white" alt="CMake" />
<img src="https://img.shields.io/badge/pytest-Unit_Testing-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest" />
<img src="https://img.shields.io/badge/launch__testing-Integration_Testing-059669?style=flat-square" alt="launch_testing" />
<img src="https://img.shields.io/badge/Ubuntu-22.04-E95420?style=flat-square&logo=ubuntu&logoColor=white" alt="Ubuntu" />
<img src="https://img.shields.io/badge/Git-Version_Control-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />

</div>

---

### GitHub Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats-fast.vercel.app/api?username=c9476k&show_icons=true&hide_border=true&bg_color=0d1117&title_color=38bdf8&icon_color=00b4d8&text_color=c9d1d9&rank_icon=github" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats-fast.vercel.app/api?username=c9476k&show_icons=true&hide_border=true&bg_color=f6f8fa&title_color=0f4c81&icon_color=0284c7&text_color=24292f&rank_icon=github" />
  <img height="165" src="https://github-readme-stats-fast.vercel.app/api?username=c9476k&show_icons=true&hide_border=true&theme=tokyonight" alt="c9476k's GitHub Stats" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=c9476k&layout=compact&hide_border=true&bg_color=0d1117&title_color=38bdf8&text_color=c9d1d9" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=c9476k&layout=compact&hide_border=true&bg_color=f6f8fa&title_color=0f4c81&text_color=24292f" />
  <img height="165" src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=c9476k&layout=compact&hide_border=true&theme=tokyonight" alt="Top Languages" />
</picture>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=c9476k&hide_border=true&background=0D1117&ring=00B4D8&fire=38BDF8&currStreakLabel=38BDF8&sideLabels=C9D1D9&currStreakNum=FFFFFF&sideNums=FFFFFF&dates=8B949E" />
  <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com?user=c9476k&hide_border=true&background=F6F8FA&ring=0F4C81&fire=0284C7&currStreakLabel=0F4C81&sideLabels=24292F&currStreakNum=0F4C81&sideNums=24292F&dates=57606A" />
  <img src="https://streak-stats.demolab.com?user=c9476k&hide_border=true&theme=tokyonight" alt="GitHub Streak" />
</picture>

<!--
可选：启用贡献贪吃蛇动画（搭配 .github/workflows/snake.yml 运行一次后取消下方注释）
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/c9476k/c9476k/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/c9476k/c9476k/output/github-contribution-grid-snake.svg" />
  <img alt="GitHub Contribution Grid Snake" src="https://raw.githubusercontent.com/c9476k/c9476k/output/github-contribution-grid-snake.svg" />
</picture>
-->

</div>

---

### Engineering Principles

- **诚实标注边界**：明确区分仿真验证与实车能力、第三方基础与本人贡献，不夸大未经验证的指标。
- **证据优先于口号**：用 `pytest`、`launch_testing`、离线几何校验和原始终端日志支撑每一个结论。
- **沉淀真实踩坑**：把 TF 坐标系对齐、目标容差超时、BGR/RGB 通道错位与僵尸发布者等问题整理为可复查文档。

<div align="center">

<!-- Footer Banner (capsule-render) -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:00b4d8,50:0f4c81,100:0d1117&height=100&section=footer" alt="Footer Banner" />

<sub><i>Status: <code>IDLE → RUNNING</code> · Always building, debugging, and verifying.</i></sub>

</div>
