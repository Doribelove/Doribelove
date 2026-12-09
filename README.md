<h1 align="center">YongQi Li</h1>
<p align="center"><strong>机器人导航与具身智能</strong> · 电子科技大学硕士在读</p>
<p align="center">
  <a href="https://doribelove.github.io/">作品集</a> ·
  <a href="https://doribelove.github.io/resume/">简历</a> ·
  <a href="mailto:doribelove@gmail.com">doribelove@gmail.com</a>
</p>

我为移动机器人开发路径规划与控制算法，带队把无人清扫车开上机场机坪，也在双臂机器人上做折叠、分拣和魔方复原。日常使用 C++、Python、ROS 2 和 Nav2。

---

### 代表项目

<table>
<tr>
<td width="50%" valign="top">
<h4>净途智行 · 机场无人清扫车</h4>
<p>我负责整车系统集成，用地平线 J6M 和 Jetson AGX 接通定位、避障和清扫执行。在机坪与滑行道的四个时段测试中，完成 24 次异物回收、12 次避障。</p>
<p><a href="https://doribelove.github.io/projects/#autolabor-field">机场实测与回放</a> · <a href="https://github.com/Doribelove/autolabor-robot-nav/tree/robot_j6m_ws">车端源码</a></p>
</td>
<td width="50%" valign="top">
<h4>BRIGHT · 双臂真机操作</h4>
<p>在具亮计划黑客松中，用 WALL-X 驱动双臂，将方巾连续对折两次后放入收纳框，并把混放的红蓝积木按颜色分碗。</p>
<p><a href="https://doribelove.github.io/projects/#bright">折巾与积木分拣演示</a> · <a href="https://github.com/Doribelove/Bright-xr">项目源码</a></p>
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
<p>四路相机识别六面 54 个色块，将 Two-Phase 解法转换为双腕转动和夹爪换手动作。7 秒完成识别、求解与实体复原，获中国高校智能机器人创意大赛国家级二等奖。</p>
<p><a href="https://doribelove.github.io/projects/#cube-tests">实机复原</a> · <a href="https://github.com/Doribelove/robot_mofang">控制源码</a></p>
</td>
</tr>
<tr>
<td valign="top">
<h4>三层全局路径规划器 · ROS 2 / Nav2</h4>
<p>从地图拓扑中选择通道，用增量 D* 搜索参考路径，再用三次 B 样条优化曲线。10 张地图、100 个固定任务各运行三轮，297 次规划精确匹配目标位姿，另 3 次满足终点容差。</p>
<p><a href="https://doribelove.github.io/#experiments">实验结果</a> · <a href="https://github.com/Doribelove/pudu_robot_ws">规划器源码</a></p>
</td>
<td valign="top">
<h4>PiPER · 六轴机械臂操作电梯按钮</h4>
<p>团队在机器人端侧部署视觉语言动作模型，结合主相机、腕部相机与关节反馈控制机械臂。在候梯厅按下呼梯键、点亮指示灯，进入轿厢后调整末端姿态并按下楼层键。</p>
<p><a href="https://doribelove.github.io/projects/#piper">项目介绍</a> · <a href="https://github.com/Doribelove/robot_arm-main">控制源码</a></p>
</td>
</tr>
</table>

---

### ROS 开源贡献

截至 2026 年 12 月 9 日，我在 **ros/rosdistro** 提交的 **6 个 PR 已合并**。

| 合并日期 | 改动 |
| --- | --- |
| 2026-11-30 | 修复 rosdep 校验误报。依赖规则改为 `null` 时，按 YAML 键定位变更，避免误查相邻软件包。新增 10 个回归测试用例。[#55228](https://github.com/ros/rosdistro/pull/55228) |
| 2026-11-16 | 将 `igo_nav2_controller` 登记到 ROS 2 Jazzy 源码索引，可从 ROS Index 找到控制器及对应源码分支。[#55324](https://github.com/ros/rosdistro/pull/55324) |
| 2026-11-11 | 为 Robot Raconteur 的 C++ 开发库、Companion 库和 Python 绑定添加 rosdep 键，支持从 Debian 和 Ubuntu 安装原生软件包。[#55230](https://github.com/ros/rosdistro/pull/55230) |

**进行中** · 为 OSQP 的 Python 绑定补充构建依赖，添加 `pybind11` 与 `setuptools-scm` 的跨平台 rosdep 映射。[#55567](https://github.com/ros/rosdistro/pull/55567)

[ROS 的 6 个已合并 PR](https://github.com/ros/rosdistro/pulls?q=is%3Apr+is%3Amerged+author%3ADoribelove) · [全部上游贡献 · 14 个仓库，39 个已合并 PR](https://github.com/search?q=is%3Apr+is%3Amerged+author%3ADoribelove+-user%3ADoribelove&type=pullrequests)

---

### 更多机器人作品

- **WALL-OSS-0.5 双臂仿真** · 在 Isaac Sim 中控制 EX001 双臂完成 USB 插接，插入 9.56 mm，松手后保持插接 3.20 秒。[仿真源码与录像](https://github.com/Doribelove/wall-x/tree/main/examples/isaac_sim)

[多旋翼无人机与视觉抓取](https://doribelove.github.io/projects/#drone) · [华为存储杯多模态检索问答](https://doribelove.github.io/projects/#huawei)

### 论文

- **SDERI: Autonomous Navigation with Safe Subgoal Distributions and Exploration-Replanning Index in Dynamic Environments** · IROS 2026，合著。[论文与实机演示](https://sites.google.com/view/sderifornavigation)
- **通航机场动态环境下无人车路径规划方法** · 《系统工程与电子技术》已录用，第一作者。[作者稿 PDF](https://doribelove.github.io/papers/ssee-2026-1172-author-manuscript.pdf)
