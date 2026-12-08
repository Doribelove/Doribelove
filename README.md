# YongQi Li

**机器人导航与运动规划开发 · C++ / Python · ROS 2 / Nav2**

电子科技大学硕士在读。我主要做移动机器人的全局路径规划和 Ackermann 底盘的局部规划与控制，也做过无人清扫车的系统集成与实地测试。

[个人网站与在线简历](https://doribelove.github.io/) · [可打印简历](https://doribelove.github.io/resume/) · [项目图文与视频](https://doribelove.github.io/projects/) · [doribelove@gmail.com](mailto:doribelove@gmail.com)

## 代表项目

### IGO · Ackermann 局部规划与控制

我为 Ackermann 转向底盘开发局部规划与控制模块，支持 ROS 1 Noetic 和 ROS 2 Jazzy。Jazzy 版本接入 Nav2，源码条目已收录到 ROS 的 `rosdistro`。

[项目源码](https://github.com/Doribelove/IGO_planner) · [ROS 2 Jazzy 分支](https://github.com/Doribelove/IGO_planner/tree/ros2-jazzy) · [ROS Index](https://index.ros.org/p/igo_nav2_controller/) · [源码收录记录](https://github.com/ros/rosdistro/pull/55324)

### 三层全局路径规划器

我在 ROS 2 / Nav2 中将全局规划分为三层，让通道选择、路径更新和车体约束各有明确的处理步骤。

1. 根据地图拓扑选择通道，确定路径搜索的走廊。
2. 在走廊内搜索参考路径，通行条件变化时用增量 D* 更新路径。
3. 用三次 B 样条平滑路径，再沿曲线校核车体通行空间与转弯曲率。

[规划器源码](https://github.com/Doribelove/pudu_robot_ws) · [分层规划图解与演示](https://doribelove.github.io/projects/#layered-planner)

### 净途智行 · 无人清扫车

我负责项目的系统集成，将感知、定位、覆盖规划与清扫执行接入实车，在机场和地下停车场开展实地测试。

- **地平线征程 6M（J6M）** 处理车端定位、导航与控制，包括覆盖规划、局部避障和控制指令仲裁。
- **Jetson AGX** 运行本地大模型和交互程序，将自然语言清扫指令拆解为清扫盘启停、区域覆盖、返航等执行步骤。

实车回放可对照车辆轨迹、相机画面和点云，查看作业过程。

[车端源码](https://github.com/Doribelove/autolabor-robot-nav/tree/robot_j6m_ws) · [机场实车测试与同步回放](https://doribelove.github.io/projects/#autolabor-field) · [清扫指令解析与执行](https://doribelove.github.io/projects/#huawei-vehicle)

### BRIGHT · 双臂真机操作

我在 BRIGHT 双臂平台上做方巾折叠和积木分拣，仓库中的实机 GIF 展示了两项任务的执行过程。

在使用 Harness 的流程中，Agent 选择任务阶段，Harness 管理观测与会话，WALL-X 根据指令和反馈生成动作。

[BRIGHT 源码与实机 GIF](https://github.com/Doribelove/Bright-xr#readme)

## 论文

### SDERI: Autonomous Navigation with Safe Subgoal Distributions and Exploration-Replanning Index in Dynamic Environments

**IROS 2026 · 合著**

这项工作研究动态环境中的自主导航，用安全子目标分布描述候选子目标，并通过探索与重规划指标决定何时调整导航计划。

[会议论文入口与摘要](https://2026.ieee-iros.org/program/contributed_talks/#eeb7f7:775) · [项目与演示视频](https://sites.google.com/view/sderifornavigation)

### 通航机场动态环境下无人车路径规划方法

**《系统工程与电子技术》 · 第一作者 · 已录用**

我研究机场动态环境下的路径规划与跟踪。全局规划在 Hybrid A* 中引入 Reeds–Shepp 回溯，局部规划在 TEB 中加入加加速度约束，再用级联 PID 修正跟踪误差，并通过仿真和实车实验考察路径平滑性与运动稳定性。

[作者稿 PDF](https://doribelove.github.io/papers/ssee-2026-1172-author-manuscript.pdf)

## 开源贡献

我向机器人软件与科学计算库提交的上游合并修改包括以下几项。

- **ROS / rosdistro** 修复 `flake8-black` 的 rosdep 依赖解析，在新版 Ubuntu 和 Debian 上优先使用系统包，并保留旧版系统的 pip 安装支持。[PR #55197](https://github.com/ros/rosdistro/pull/55197)
- **Robotics Toolbox for Python** 为 `mstraj` 生成的多段轨迹补全速度、加速度和时间轨迹标记。[PR #706](https://github.com/petercorke/robotics-toolbox-python/pull/706)
- **SpatialMath** 修复三维直线关系判定对尺度敏感的问题，并修正直线距离计算。[PR #232](https://github.com/rai-opensource/spatialmath-python/pull/232) · [PR #224](https://github.com/rai-opensource/spatialmath-python/pull/224)
- **PyData / Sparse** 优化稀疏数组切片的内存使用，并为 `flatten` 补充按列优先顺序展开的支持。[PR #957](https://github.com/pydata/sparse/pull/957) · [PR #964](https://github.com/pydata/sparse/pull/964)

[查看上游已合并 PR](https://github.com/search?q=is%3Apr+is%3Amerged+author%3ADoribelove+-user%3ADoribelove&type=pullrequests)

## 其他作品

### PiPER · 六轴机械臂操作电梯按钮

团队在六轴 PiPER 上部署了电梯按钮操作策略。ROS 2 采集主相机、腕部相机和关节反馈，视觉–语言–动作模型根据观测与指令生成动作序列，控制器将序列转为关节指令。任一路反馈超时，控制器停止下发动作。

[项目源码](https://github.com/Doribelove/robot_arm-main) · [上行按钮控制程序](https://github.com/Doribelove/robot_arm-main/blob/main/main_dns_1128_offset_from_real_up.py)

### WALL-OSS-0.5 · Isaac Sim 双臂仿真

我为 Isaac Sim 中的 EX001 双臂实现推理接口与任务控制器。控制器根据仿真物体位姿协调双臂，用 WALL-OSS-0.5 的输出修正右手位置。录像展示了教具分装、定向擦板、旋盖、折巾和 USB 插接。

[仿真源码、录像与复现方法](https://github.com/Doribelove/wall-x/blob/main/examples/isaac_sim/README.md)

### 多旋翼无人机 · 消防通道导航与视觉抓取

我负责飞行平台设计与系统集成，用 PX4、MAVROS 和 Jetson 联调导航与视觉抓取。

[项目图文](https://doribelove.github.io/projects/#drone) · [实机识别与悬停](https://doribelove.github.io/projects/#drone-field)

### 双臂魔方机器人

四路相机采集魔方六面的颜色状态，Two-Phase 算法生成复原步骤，再由 ODrive 和 Arduino 控制双腕与夹爪执行转动。

[项目源码](https://github.com/Doribelove/robot_mofang) · [实机复原视频](https://doribelove.github.io/projects/#cube-tests)

### 不二鸟 · 多模态检索问答（MRAG）

项目用 BGE-M3 检索 PDF 中的文本、表格和图像，经重排后交给 Qwen3-VL-8B 阅读。系统将回答绑定到原文证据，并在证据不足时拒答。

[项目源码](https://github.com/Doribelove/huawei-storage-cup-mrag) · [问答案例与系统架构](https://doribelove.github.io/projects/#huawei)

### 机器人软件与工具

[Qt 机器人操作界面](https://github.com/Doribelove/QT-UI) · [EGO-Planner 地面车适配](https://github.com/Doribelove/egoplanner_on_ground) · [覆盖导航](https://github.com/Doribelove/autolabor-coverage-navigation) · [AIFS 分布式文件系统](https://github.com/Doribelove/AIFS) · [GitHub 贡献报告工具](https://github.com/Doribelove/github-contribution-report)
