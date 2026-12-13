---
title: "Multi-Humanoid Collaborative Carrying"
title_zh: "多台人形机器人协作搬运"
excerpt: "At AGIbot, I trained a shared policy that lets teams of two, three, or four Lingxi X2 humanoids lift and carry a table together."
excerpt_zh: "在智元机器人实习期间，我训练了一套共享策略，让两台、三台或四台灵犀 X2 协作抬起并搬运圆桌。"
collection: portfolio
permalink: /portfolio/humanoid-collaborative-carrying/
redirect_from:
  - /portfolio/humanoid-object-interaction/
header:
  teaser: collaborative-carrying.jpg
---

{% include base_path %}

<p><span class="lang-en">AGIbot · X-Lab · 2026</span><span class="lang-zh">智元机器人 · X-Lab · 2026 年</span></p>

<video width="960" height="540" controls playsinline preload="metadata" poster="{{ base_path }}/images/collaborative-carrying.jpg" aria-label="Lingxi X2 robots carrying a table" style="display:block;width:100%;height:auto;border-radius:8px;">
  <source src="{{ base_path }}/files/collaborative-carrying.mp4" type="video/mp4">
  <a href="{{ base_path }}/files/collaborative-carrying.mp4">MP4</a>
</video>

<p><span class="lang-en">Three robots at 0:00 · Four at 0:11 · Two at 0:20</span><span class="lang-zh">00:00 三机搬运　00:11 四机搬运　00:20 双机搬运</span></p>

<div class="lang-en" markdown="1">
Each Lingxi X2 runs the same Transformer policy. The robots approach the table from different directions, take their places around the edge, lift it together, and carry it to the target.

I built the simulation pipeline in MuJoCo Lab, designed the rewards, and trained the policy with PPO. I then tested it across simulators and deployed it on the robots using motion capture.

**Paper coming soon.**
</div>

<div class="lang-zh" markdown="1">
每台灵犀 X2 都运行同一套 Transformer 策略。机器人从不同方向靠近圆桌，沿桌边站好后一起抬起桌子，搬到目标位置。

我搭建了 MuJoCo Lab 仿真环境，设计奖励函数，用 PPO 训练共享策略。完成跨仿真器测试后，我借助动捕系统将策略部署到真机上。

**论文即将发布。**
</div>

## <span class="lang-en">Training and Deployment</span><span class="lang-zh">训练与实机部署</span>

[![Training and deployment framework]({{ base_path }}/images/co-carry/framework.png)]({{ base_path }}/images/co-carry/framework.png)

<span class="lang-en">Related work</span><span class="lang-zh">相关工作</span> · [TeamHOI](https://github.com/sail-sg/TeamHOI) (Lionar & Lee, CVPR 2026)
