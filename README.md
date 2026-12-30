<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/profile-intro-static.svg">
    <img src="./assets/profile-intro.svg" width="100%" alt="YongQi Li · Robotics">
  </picture>
</p>

<p align="center">
  <strong>敢想敢做 · 高效执行 · 长期主义 · 沉稳坚韧 · 真诚可靠 · 持续精进</strong>
</p>

<p align="center">
  <a href="https://doribelove.github.io/">作品集</a> &nbsp; / &nbsp; <a href="https://doribelove.github.io/resume/">在线简历</a> &nbsp; / &nbsp; <a href="https://doribelove.github.io/YongQi-Li-Robotics-Resume.pdf">PDF 下载</a> &nbsp; / &nbsp; <a href="mailto:doribelove@gmail.com">邮箱</a>
</p>

## 代表项目<picture><img align="right" src="./assets/projects.svg" width="54%" height="26" alt=""></picture>

<picture><source media="(max-width: 1180px)" srcset="./assets/runway.svg 2x"><img align="left" src="./assets/runway.svg" alt=""></picture> **净途智行 · 机场无人清扫车** [实测](https://doribelove.github.io/projects/#autolabor-field "带队集成多源定位、异物识别和覆盖规划，完成机场实车测试")·[源码](https://github.com/Doribelove/autolabor-robot-nav/tree/robot_j6m_ws "J6M + AGX 车端源码")·[下载](https://github.com/Doribelove/autolabor-robot-nav/releases "v1.0、v2.0、v3.0 独立下载")·[数据论文](https://darxiv.nbsdc.cn/detail?id=2122576278312808448&s=true "机场机坪场景数据集")　<picture><img src="./assets/label-airport.svg" align="absmiddle" alt="机器人领域揭榜挂帅挑战杯国家级一等奖 · 队长"></picture><br>带队在机坪和滑行道实现自主避障与异物回收，在走廊和校园道路联调导航，为[厂区、地下车库和商场](https://doribelove.github.io/projects/#demo-scenes)规划清扫路线。

<picture><source media="(max-width: 1180px)" srcset="./assets/arms.svg 2x"><img align="left" src="./assets/arms.svg" alt=""></picture> **BRIGHT · 双臂操作** [实机源码](https://github.com/Doribelove/Bright-xr) · [仿真源码](https://github.com/Doribelove/wall-x/tree/main/examples/isaac_sim)　<picture><img src="./assets/label-bright.svg" align="absmiddle" alt="具亮计划全球具身智能黑客松三等奖 · 队长 · 被爱的多莉.exe"></picture><br>团队用 WALL-X 驱动双臂[折叠方巾、按颜色分拣积木](https://doribelove.github.io/projects/#bright)。我在 Isaac Sim 中接入 WALL-OSS-0.5，实现[双臂插接 USB](https://doribelove.github.io/projects/#wall-x)。

<picture><source media="(max-width: 1180px)" srcset="./assets/steering.svg 2x"><img align="left" src="./assets/steering.svg" alt=""></picture> **IGO · 阿克曼底盘控制** [绕障](https://doribelove.github.io/projects/#igo-video) · [源码](https://github.com/Doribelove/IGO_planner/tree/ros2-jazzy) · [Docker](https://github.com/Doribelove/IGO_planner/pkgs/container/igo-scenarios "在 CPU 上运行 IGO 仿真场景") · [ROS Index](https://index.ros.org/p/igo_nav2_controller/) <a href="https://github.com/Doribelove/IGO_planner/tree/ros2-jazzy#install-with-apt" title="Ubuntu 24.04 · amd64 / arm64"><picture><img src="./assets/label-igo.svg" align="absmiddle" alt="ROS 2 Jazzy · APT 安装"></picture></a><br>开发 Nav2 局部控制器，联合优化车速与曲率。 <samp>sudo apt install ros-jazzy-igo-nav2-controller</samp>

<picture><source media="(max-width: 1180px)" srcset="./assets/cube.svg 2x"><img align="left" src="./assets/cube.svg" alt=""></picture> **双臂魔方机器人** [实机复原](https://doribelove.github.io/projects/#cube-tests) · [源码](https://github.com/Doribelove/robot_mofang) · [Docker](https://github.com/Doribelove/robot_mofang/pkgs/container/robot-mofang "运行内置示例，导出双臂动作回放")　<picture><img src="./assets/label-cube.svg" align="absmiddle" alt="中国高校智能机器人创意大赛国家级二等奖 · 队长"></picture><br>四路相机识别六面颜色，双臂按 Two-Phase 求解结果换手、转腕，复原魔方。

<picture><source media="(max-width: 1180px)" srcset="./assets/path.svg 2x"><img align="left" src="./assets/path.svg" alt=""></picture> **Nav2 · 超大规模地图三层全局路径规划** <picture><img src="./assets/label-map.svg" align="absmiddle" alt="＞20 万平方米"></picture> [视频](https://doribelove.github.io/projects/#p6-video) · [图解](https://doribelove.github.io/projects/#layered-planner) · [对照](https://doribelove.github.io/garage-b/) · [源码与地图](https://github.com/Doribelove/pudu_robot_ws)<br>根据地图拓扑选择通道，用增量 D* 搜索参考线，再用三次 B 样条优化跨区路径。

<picture><source media="(max-width: 1180px)" srcset="./assets/drone.svg 2x"><img align="left" src="./assets/drone.svg" alt=""></picture> **无人机视觉抓取** [项目](https://doribelove.github.io/projects/#drone) · [试飞](https://doribelove.github.io/projects/#drone-field) · [仿真](https://doribelove.github.io/projects/#drone-simulation) · [夹爪模型](https://doribelove.github.io/projects/#drone-gripper)　<picture><source media="(max-width: 500px)" srcset="./assets/label-drone-compact.svg"><img src="./assets/label-drone.svg" align="absmiddle" alt="四川省未来飞行器大赛一等奖（队长） · 翱翔计划优秀 A 结项（副队长）"></picture><br>带队在四旋翼上部署 YOLOv8 和 EGO-Planner，通过视觉伺服对准目标，控制夹爪抓取并定点投放。

<picture><source media="(max-width: 1180px)" srcset="./assets/huawei.svg 2x"><img align="left" src="./assets/huawei.svg" alt=""></picture> **华为存储杯 · 多模态检索** [项目](https://doribelove.github.io/projects/#huawei) · [实车](https://doribelove.github.io/projects/#huawei-vehicle "车端清扫任务解析实车回放") · [源码](https://github.com/Doribelove/huawei-storage-cup-mrag)　<picture><img src="./assets/label-huawei.svg" align="absmiddle" alt="华为 AI+ 致远班二等奖 · 队长"></picture><br>从 PDF 的文本、表格和图像中检索并重排证据，用 Qwen3-VL-8B 生成回答并标出原文出处。

<picture><source media="(max-width: 1180px)" srcset="./assets/piper.svg 2x"><img align="left" src="./assets/piper.svg" alt=""></picture> **PiPER · 六轴机械臂**　[项目介绍](https://doribelove.github.io/projects/#piper) · [源码](https://github.com/Doribelove/robot_arm-main)<br>团队在端侧部署 VLA，用双相机和关节反馈引导机械臂按下呼梯键与楼层键。

## 开源贡献<picture><img align="right" src="./assets/opensource.svg" width="54%" height="26" alt=""></picture>

[**42** 个已合并 PR](https://github.com/search?q=is%3Apr+is%3Amerged+is%3Apublic+author%3ADoribelove+-user%3ADoribelove&type=pullrequests) · **14** 个上游仓库 · [**9** 个 ROS PR](https://github.com/ros/rosdistro/pulls?q=is%3Apr+is%3Amerged+author%3ADoribelove "ros/rosdistro 已合并贡献")

- **ros/rosdistro**　[#56493](https://github.com/ros/rosdistro/pull/56493) 修正 NixOS 的 7 项 Python 依赖映射 · [#55228](https://github.com/ros/rosdistro/pull/55228) 修复 `null` 规则变更引起的相邻包误检。
- **ROS 发行与依赖**　[#56212](https://github.com/ros/rosdistro/pull/56212) 将 IGO 控制器发布到 ROS 2 Jazzy · [#55567](https://github.com/ros/rosdistro/pull/55567) 补齐 OSQP 的 Python 构建依赖映射。
- **Robotics Toolbox**　[#669](https://github.com/petercorke/robotics-toolbox-python/pull/669) 修复逆解将移动关节位移当作角度处理的错误。
- **Gymnasium**　[#1692](https://github.com/Farama-Foundation/Gymnasium/pull/1692) 回合提前结束时，用当前跳帧周期的有效帧生成观测。
- **GitHub Spec Kit**　[#4726](https://github.com/github/spec-kit/pull/4726) 支持查询扩展历史版本，按版本安装并校验下载包。

## 论文<picture><img align="right" src="./assets/papers.svg" width="54%" height="26" alt=""></picture>

[**通航机场动态环境下无人车路径规划方法**](https://doribelove.github.io/papers/ssee-2026-1172-author-manuscript.pdf)<br>《系统工程与电子技术》 · 第一作者，已录用

[**机场机坪场景数据集**](https://darxiv.nbsdc.cn/detail?id=2122576278312808448&s=true "CSTR:16666.36.nbsdc.darxiv.B94W1KnC")<br>国家基础学科公共科学数据中心 · 数据论文预印本 · 第一作者 · 2026.12.28 · V1.0

[**SDERI: Autonomous Navigation with Safe Subgoal Distributions and Exploration-Replanning Index in Dynamic Environments**](https://sites.google.com/view/sderifornavigation)<br>IROS 2026 · 第二作者（不计通讯作者）

[**A Deep Feature-Based Visual-Inertial Odometry Method for Texture-Degraded Scenes**](https://doi.org/10.1109/ICUS70319.2026.11800892)<br>ICUS 2026 · 第四作者（不计通讯作者）

## 专利<picture><img align="right" src="./assets/patents.svg" width="54%" height="26" alt=""></picture>

[**一种动态场景下融合动目标信息的环境表征方法**](https://patents.google.com/patent/CN121883581A/zh "CN121883581A · 2026-04-17") · 共同作者<br>
[**基于子目标生成分层强化学习的动态环境自主导航方法及系统**](https://patents.google.com/patent/CN121956519A/zh "CN121956519A · 2026-05-01") · 共同作者<br>
[**一种面向几何退化场景的强度辅助激光定位方法及系统**](https://patents.google.com/patent/CN122860429A/zh "CN122860429A · 2026-10-02") · 共同作者<br>
[**一种面向特征稀疏场景的视觉惯性定位方法及系统**](https://patents.google.com/patent/CN123292596A/zh "CN123292596A · 2026-12-15") · 共同作者
