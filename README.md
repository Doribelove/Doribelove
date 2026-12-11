<h1 align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/profile-intro-static.svg">
    <img src="./assets/profile-intro.svg" width="100%" alt="YongQi Li · 机场无人车导航、双臂操作与 ROS 2 控制器">
  </picture>
</h1>
<p align="center"><strong>机器人导航与具身智能</strong> · 电子科技大学硕士在读</p>
<p align="center">
  <a href="https://doribelove.github.io/">作品集</a> ·
  <a href="https://doribelove.github.io/resume/">简历</a> ·
  <a href="https://doribelove.github.io/YongQi-Li-Robotics-Resume.pdf">下载 PDF 简历</a> ·
  <a href="mailto:doribelove@gmail.com">doribelove@gmail.com</a>
</p>
### 代表项目

<table>
<tr>
<td width="50%" valign="top">
<h4>净途智行 · 机场无人清扫车</h4>
<p>我负责整车系统集成，在地平线 J6M 和 Jetson AGX 上部署多源定位、异物识别与覆盖规划，让清扫车在机场机坪与滑行道自主避障、回收异物。</p>
<p><a href="https://doribelove.github.io/projects/#autolabor-field">机场实测与回放</a> · <a href="https://github.com/Doribelove/autolabor-robot-nav/tree/robot_j6m_ws">车端源码</a></p>
</td>
<td width="50%" valign="top">
<h4>BRIGHT · 双臂真机操作</h4>
<p><strong>实机</strong> · 在具亮计划黑客松上，团队用 WALL-X 驱动双臂折叠方巾并放入收纳框，把混放的积木按颜色分碗。</p>
<p><strong>仿真</strong> · 将 WALL-OSS-0.5 接入 Isaac Sim 中的 EX001 双臂，开发推理接口与任务控制器，控制双臂协同对准并插接 USB。</p>
<p><a href="https://doribelove.github.io/projects/#bright">实机演示</a> · <a href="https://github.com/Doribelove/Bright-xr">实机源码</a> · <a href="https://github.com/Doribelove/wall-x/tree/main/examples/isaac_sim">仿真源码与录像</a></p>
</td>
</tr>
<tr>
<td valign="top">
<h4>IGO · 阿克曼底盘局部规划与控制</h4>
<p>为阿克曼转向底盘开发局部规划器与控制器，支持 ROS 1 Noetic 和 ROS 2 Jazzy。Jazzy 版接入 Nav2，已收录至 ROS 官方源码索引。</p>
<p><a href="https://github.com/Doribelove/IGO_planner/tree/ros2-jazzy">Nav2 控制器源码</a> · <a href="https://index.ros.org/p/igo_nav2_controller/">ROS Index</a></p>
</td>
<td valign="top">
<h4>双臂魔方机器人</h4>
<p>用多视角相机识别魔方状态，将 Two-Phase 求解步骤转换为双腕转动与夹爪换手动作，驱动双臂复原魔方。项目获中国高校智能机器人创意大赛国家级二等奖。</p>
<p><a href="https://doribelove.github.io/projects/#cube-tests">实机复原</a> · <a href="https://github.com/Doribelove/robot_mofang">控制源码</a></p>
</td>
</tr>
<tr>
<td valign="top">
<h4>三层全局路径规划器 · ROS 2 / Nav2</h4>
<p>根据地图拓扑选择通道，用增量 D* 更新参考路径，再用三次 B 样条优化曲线，为移动机器人生成满足车体通行和转弯约束的全局路径。</p>
<p><a href="https://doribelove.github.io/projects/#layered-planner">分层规划图解</a> · <a href="https://github.com/Doribelove/pudu_robot_ws">规划器源码</a></p>
</td>
<td valign="top">
<h4>PiPER · 六轴机械臂操作电梯按钮</h4>
<p>团队在机器人端侧部署视觉语言动作模型，用主相机、腕部相机和关节反馈引导机械臂，在候梯厅按下呼梯键，在轿厢内调整姿态并按下楼层键。</p>
<p><a href="https://doribelove.github.io/projects/#piper">项目介绍</a> · <a href="https://github.com/Doribelove/robot_arm-main">控制源码</a></p>
</td>
</tr>
</table>

---

### ROS 开源贡献

截至 2026 年 12 月 9 日，我在 **ros/rosdistro** 提交的 **6 个 PR 已合并**。

| 合并日期 | 改动 |
| --- | --- |
| 2026-11-30 | 修复 rosdep 校验误报。依赖规则改为 `null` 时，按 YAML 键定位变更，避免误查相邻软件包。[#55228](https://github.com/ros/rosdistro/pull/55228) |
| 2026-11-16 | 将 `igo_nav2_controller` 登记到 ROS 2 Jazzy 源码索引，可从 ROS Index 找到控制器及对应源码分支。[#55324](https://github.com/ros/rosdistro/pull/55324) |
| 2026-11-11 | 为 Robot Raconteur 的 C++ 开发库、Companion 库和 Python 绑定添加 rosdep 键，支持从 Debian 和 Ubuntu 安装原生软件包。[#55230](https://github.com/ros/rosdistro/pull/55230) |

**进行中** · 为 OSQP 的 Python 绑定补充构建依赖，添加 `pybind11` 与 `setuptools-scm` 的跨平台 rosdep 映射。[#55567](https://github.com/ros/rosdistro/pull/55567)

[ROS 的 6 个已合并 PR](https://github.com/ros/rosdistro/pulls?q=is%3Apr+is%3Amerged+author%3ADoribelove) · [全部上游贡献 · 14 个仓库，39 个已合并 PR](https://github.com/search?q=is%3Apr+is%3Amerged+author%3ADoribelove+-user%3ADoribelove&type=pullrequests)

---

### 更多作品

[多旋翼无人机与视觉抓取](https://doribelove.github.io/projects/#drone) · [华为存储杯多模态检索问答](https://doribelove.github.io/projects/#huawei)

### 论文

- **SDERI: Autonomous Navigation with Safe Subgoal Distributions and Exploration-Replanning Index in Dynamic Environments** · IROS 2026，合著。[论文与实机演示](https://sites.google.com/view/sderifornavigation)
- **A Deep Feature-Based Visual-Inertial Odometry Method for Texture-Degraded Scenes** · ICUS 2026，合著。[论文 DOI](https://doi.org/10.1109/ICUS70319.2026.11800892)
- **通航机场动态环境下无人车路径规划方法** · 《系统工程与电子技术》已录用，第一作者。[作者稿 PDF](https://doribelove.github.io/papers/ssee-2026-1172-author-manuscript.pdf)
