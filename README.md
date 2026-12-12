<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/profile-intro-static.svg">
    <img src="./assets/profile-intro.svg" width="100%" alt="YongQi Li · Robotics">
  </picture>
</p>

<p align="center">
  <strong>机器人导航与双臂操作</strong> · 电子科技大学硕士在读<br>
  <a href="https://doribelove.github.io/">作品集</a> &nbsp; / &nbsp; <a href="https://doribelove.github.io/resume/">在线简历</a> &nbsp; / &nbsp; <a href="https://doribelove.github.io/YongQi-Li-Robotics-Resume.pdf">PDF 下载</a> &nbsp; / &nbsp; <a href="mailto:doribelove@gmail.com">邮箱</a>
</p>

## 代表项目

**净途智行 · 机场无人清扫车**　[实测](https://doribelove.github.io/projects/#autolabor-field) · [源码](https://github.com/Doribelove/autolabor-robot-nav/tree/robot_j6m_ws)<br>带队集成多源定位、异物识别和覆盖规划，让清扫车在机坪与滑行道自主避障、回收异物。

**BRIGHT · 双臂操作**　[实机源码](https://github.com/Doribelove/Bright-xr) · [仿真源码](https://github.com/Doribelove/wall-x/tree/main/examples/isaac_sim)<br>团队用 WALL-X 控制双臂[折叠方巾、分拣积木](https://doribelove.github.io/projects/#bright)。我在 Isaac Sim 中接入 WALL-OSS-0.5，实现[双臂插接 USB](https://doribelove.github.io/projects/#wall-x)。

**IGO · 阿克曼底盘控制**　[ROS Index](https://index.ros.org/p/igo_nav2_controller/) · [源码](https://github.com/Doribelove/IGO_planner/tree/ros2-jazzy)<br>开发阿克曼底盘的局部规划器与控制器，Nav2 插件已收录于 ROS 2 Jazzy 源码索引。

**双臂魔方机器人**　[实机复原](https://doribelove.github.io/projects/#cube-tests) · [源码](https://github.com/Doribelove/robot_mofang)<br>四路相机读色，双腕协同复原魔方。获中国高校智能机器人创意大赛国家级二等奖。

**Nav2 · 三层全局路径规划**　[规划图解](https://doribelove.github.io/projects/#layered-planner) · [源码](https://github.com/Doribelove/pudu_robot_ws)<br>按地图拓扑选路，用增量 D* 绕开受阻通道，再用三次 B 样条平滑路径。

**PiPER · 六轴机械臂**　[项目介绍](https://doribelove.github.io/projects/#piper) · [源码](https://github.com/Doribelove/robot_arm-main)<br>团队在端侧部署 VLA，用双相机和关节反馈引导机械臂按下呼梯键与楼层键。

更多　[无人机视觉抓取](https://doribelove.github.io/projects/#drone) · [华为存储杯多模态检索](https://doribelove.github.io/projects/#huawei)

## 开源贡献

[**39** 个 PR](https://github.com/search?q=is%3Apr+is%3Amerged+is%3Apublic+author%3ADoribelove+-user%3ADoribelove&type=pullrequests) 已合入 **14** 个上游仓库，含 [**6** 个 ROS PR](https://github.com/ros/rosdistro/pulls?q=is%3Apr+is%3Amerged+author%3ADoribelove)。

- [#55228](https://github.com/ros/rosdistro/pull/55228)　按 YAML 键定位 `null` 规则变更，修复 rosdep 误查相邻依赖的问题。
- [#55324](https://github.com/ros/rosdistro/pull/55324)　将 `igo_nav2_controller` 登记到 ROS 2 Jazzy 源码索引。
- [#55230](https://github.com/ros/rosdistro/pull/55230)　为 Robot Raconteur 的 C++ 库和 Python 绑定添加 rosdep 规则。

<details>
<summary>更多 ros/rosdistro 贡献</summary>

- [#55229](https://github.com/ros/rosdistro/pull/55229)　让 backoff 和 fasteners 优先使用 Debian、Ubuntu 原生包。
- [#55231](https://github.com/ros/rosdistro/pull/55231)　补充 RHEL 二进制包核验指南，更新 PR 模板。
- [#55197](https://github.com/ros/rosdistro/pull/55197)　让 flake8-black 默认使用 Debian、Ubuntu 原生包。
- [#55567](https://github.com/ros/rosdistro/pull/55567)　为 OSQP 的 Python 绑定补充构建依赖映射（开放中）。

</details>

## 论文

[**通航机场动态环境下无人车路径规划方法**](https://doribelove.github.io/papers/ssee-2026-1172-author-manuscript.pdf)<br>《系统工程与电子技术》 · 第一作者，已录用

[**SDERI · 动态环境自主导航**](https://sites.google.com/view/sderifornavigation "SDERI: Autonomous Navigation with Safe Subgoal Distributions and Exploration-Replanning Index in Dynamic Environments")<br>IROS 2026 · 合著

[**弱纹理场景下的深度特征视觉惯性里程计**](https://doi.org/10.1109/ICUS70319.2026.11800892 "A Deep Feature-Based Visual-Inertial Odometry Method for Texture-Degraded Scenes")<br>ICUS 2026 · 合著
