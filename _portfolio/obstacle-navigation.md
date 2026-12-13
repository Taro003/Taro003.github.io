---
title: "3D Navigation and Obstacle Avoidance"
title_zh: "基于高程图的三维避障导航"
excerpt: "I worked on high-level planning, LiDAR mapping, and operator interface design for AGIbot’s navigation system."
excerpt_zh: "我在智元机器人负责高层规划、激光雷达建图和操作终端设计，为底层越障策略提供实时导航目标。"
collection: portfolio
permalink: /portfolio/obstacle-navigation/
header:
  teaser: obstacle-navigation.svg
---

{% include base_path %}

<p><span class="lang-en">AGIbot · X-Lab · 2026</span><span class="lang-zh">智元机器人 · X-Lab · 2026 年</span></p>

<iframe
  src="https://player.bilibili.com/player.html?isOutside=true&amp;bvid=BV1BjyAzNEfU&amp;cid=44391140788&amp;p=1&amp;autoplay=0&amp;danmaku=0"
  title="Outdoor navigation demo · 把机器人扔到大街上，会发生什么？"
  width="960" height="540"
  style="display:block;width:100%;height:auto;aspect-ratio:16/9;border:0;border-radius:8px;"
  allow="fullscreen; picture-in-picture" allowfullscreen></iframe>

<p><a href="https://www.bilibili.com/video/BV1BjyAzNEfU/" target="_blank" rel="noopener noreferrer"><span class="lang-en">Watch the street demo on Bilibili ↗</span><span class="lang-zh">在 B 站观看《把机器人扔到大街上，会发生什么？》↗</span></a></p>

<div class="lang-en" markdown="1">
I was responsible for **high-level planning, mapping, and operator interface design**. The planner updates navigation targets as the robot moves. The low-level controller uses these targets to traverse obstacles.

## My contribution

* **Mapping.** I used an external LiDAR to scan indoor and outdoor environments and build offline 3D maps.
* **High-level planning.** The system fuses onboard odometry, environmental observations, and proprioception to estimate the robot’s pose. I used that estimate and the elevation map to update navigation targets in real time.
* **Operator interface.** I designed the operator interface and integrated mapping and planning into it.
</div>

<div class="lang-zh" markdown="1">
我负责**高层规划、建图和操作终端设计**。机器人行进时，高层规划模块持续更新导航目标，底层越障策略根据目标控制机器人通过障碍。

## 我的工作

* **建图**　使用外置激光雷达预先扫描室内外环境，离线构建三维地图。
* **高层规划**　系统融合机载里程计、环境观测和本体感知，实时估计机器人位姿。我结合位姿和高程图，为底层越障策略持续更新导航目标。
* **操作终端**　设计操作界面，将建图和规划功能接入同一终端。
</div>
