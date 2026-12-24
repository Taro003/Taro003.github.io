---
title: "MOCT: Towards Real-World Multi-Humanoid Object Interaction for Cooperative Transport"
title_zh: "MOCT：面向真实场景协作搬运的多人形机器人与物体交互"
excerpt: "Two to four Lingxi X2 humanoids share one whole-body policy. Each adjusts its steps and forearm support as the table tilts and its teammates move."
excerpt_zh: "两至四台灵犀 X2 共用一套全身控制策略。每台机器人根据桌面倾斜和队友的动作，独立调整步伐和前臂支撑。"
collection: portfolio
permalink: /portfolio/humanoid-collaborative-carrying/
redirect_from:
  - /portfolio/humanoid-object-interaction/
header:
  teaser: moct/Fig01_teaser.png
---

{% include base_path %}

<p><span class="lang-en">AGIbot · X-Lab · 2026</span><span class="lang-zh">智元机器人 · X-Lab · 2026 年</span></p>

<p class="lang-en">When two humanoids carry a table, one walks forward while the other backs up. A step that steadies one robot can unbalance its partner. MOCT lets two, three, or four Lingxi X2s share one whole-body policy while each adjusts its own footwork and forearm support.</p>
<p class="lang-zh">两台机器人面对面抬桌子，一台前进，另一台就得后退。让自己站稳的一步，可能让对面的队友失去平衡。MOCT 让两台、三台或四台灵犀 X2 共用一套全身控制策略，各自根据桌子和队友的动作调整步伐与前臂支撑。</p>

{% include moct-video.html clip="Camera_Ready" en="Project overview · 1:15" zh="项目概览 · 1 分 15 秒" %}

{% include moct-figure.html file="Fig01_teaser" en="Approaching the table in simulation (left) and carrying it on hardware (right). Faded poses show earlier positions." zh="左侧是仿真中接近圆桌的过程，右侧是真机搬运。半透明轮廓标出机器人此前的位置。" %}

## <span class="lang-en">One policy, different timing</span><span class="lang-zh">同一套策略，各自掌握动作时机</span>

<p class="lang-en">One robot may already have its forearms under the rim while another is still stepping into place. Each X2 represents the rim, goal and teammates relative to its own heading. Attention combines information about teammates, and each robot continuously blends commands for locomotion, carrying and lowering. A shared cue starts set-down when the table center comes within 3 cm of the goal.</p>
<p class="lang-zh">一台机器人已经把前臂伸到桌沿下方时，另一台可能还差一步才到位。每台 X2 都以自己的朝向为基准，表示桌沿、目标和队友的位置，通过注意力机制整合队友信息，再独立调节基础运动、搬运和下放三组指令的权重。桌心进入目标点 3 厘米以内时，全队收到下放信号。</p>

{% include moct-figure.html file="Fig02_framework" en="Training and deployment. Each robot runs the same policy with its own observations." zh="训练与部署流程。各台机器人使用各自的观测，运行同一套策略。" %}

<p class="lang-en">The table center can rise while a leg still drags. MOCT detects lift from the center height, then scales the reward for new progress by how far the lowest point on the rim has risen. Retracing a path earns no extra progress. Near the goal, robots earn credit for withdrawing their arms only once the table is stable.</p>
<p class="lang-zh">桌心升高了，倾斜一侧的桌腿仍可能拖地。MOCT 用桌心高度判断是否起抬，每当桌子刷新到目标的最短距离，就根据最低桌沿的抬升量计算这段进展的奖励。来回走同一段路不会重复得分。到达目标附近后，只有桌子放稳，机器人撤臂才有奖励。</p>

{% include moct-figure.html file="Fig03_clearance" en="How the lowest point on the rim affects the reward for progress." zh="最低桌沿的抬升量如何影响前进奖励。" %}

<details>
<summary><span class="lang-en">Command blending and training ablations</span><span class="lang-zh">查看指令权重变化与训练消融实验</span></summary>
{% include moct-figure.html file="Fig04_routing" en="How the command weights change during approach, transport and set-down." zh="从接近圆桌到搬运、下放，各组指令的权重随动作进程变化。" %}
{% include moct-figure.html file="Fig05_reward_ablation" en="Four-carrier training experiments on braking, lift detection, motion priors and lowering." zh="四机训练中分别比较接近减速、起抬判定、运动先验和下放奖励的影响。" %}
</details>

## <span class="lang-en">Simulation · 47 of 48 deliveries</span><span class="lang-zh">仿真中完成 48 次交付中的 47 次</span>

<p class="lang-en">We tested 16 goal directions for each team size. A delivery required the team to set the table down, release it, meet the placement criterion again and stay clear for five seconds. MOCT completed 47 trials, compared with one for Heave-Ho alone and 23 when FoundationWalk handled release and retreat.</p>
<p class="lang-zh">双机、三机和四机各测试 16 个目标方向。机器人要把桌子放到地面上，完全松开后再次满足稳放条件，并连续 5 秒不接触桌子，才算完成交付。MOCT 完成 47 次，单独使用 Heave-Ho 完成 1 次，给 Heave-Ho 加入 FoundationWalk 执行释放和后撤后完成 23 次。</p>

{% include moct-figure.html file="Fig06_comparison" en="MOCT, Heave-Ho and TeamHOI in matched layouts. The traces show distance to the goal and foot support." zh="对比 MOCT、Heave-Ho 和 TeamHOI 在相同布局下的动作、到目标的距离和双脚支撑时序。" %}

<details>
<summary><span class="lang-en">What determines impact at set-down?</span><span class="lang-zh">下放时，什么因素影响触地冲击？</span></summary>
{% include moct-figure.html file="Fig07_contact" en="Across 36 paired trials, smoothing arm commands reduced peak force in 14 and increased it in 19. Descent speed just before contact tracked peak force more closely." zh="36 组配对试验中，平滑手臂指令后，14 组峰值接触力下降，19 组上升。触地前的下降速度与峰值接触力关系更密切。" %}
</details>

## <span class="lang-en">Real-world trials</span><span class="lang-zh">实机搬运与稳放</span>

<p class="lang-en">I built the MuJoCo Lab simulation pipeline, designed rewards, trained the policy with PPO and tested it across simulators before deploying it on the X2s. The policy runs at 50 Hz with motion capture tracking the table and teammates.</p>
<p class="lang-zh">我搭建了 MuJoCo Lab 仿真环境，设计奖励函数，用 PPO 训练策略，完成跨仿真器测试后部署到灵犀 X2 上。实机策略以 50 Hz 运行，动捕系统提供圆桌和队友的位姿。</p>

{% include moct-video.html clip="Hardware_Side_by_Side" en="Real-time hardware trials · 1:05 · Silent" zh="双机、三机和四机实测对照 · 1 分 05 秒 · 无声" %}

<p class="lang-en">Two robots demonstrated lifting and carrying. For teams of three and four, 17 of 26 recorded intervals had valid tracking and overlapping control by all robots. All 17 teams lifted the table, 14 settled it near the goal, and 13 also kept every robot standing for the final two seconds (7/9 for three robots and 6/8 for four). Only the simulation test required full release.</p>
<p class="lang-zh">双机演示了起抬和搬运。三机与四机共记录 26 个执行区间，其中 17 个满足动捕跟踪有效、全队控制时间重叠的计分条件。17 次均成功起抬，14 次在目标附近放稳桌子，其中 13 次所有机器人还在最后两秒保持站稳，三机为 7/9，四机为 6/8。完全松开桌子是仿真交付的额外要求。</p>

{% include moct-figure.html file="Fig08_keyframes" en="Key moments from physical transport with the Lingxi X2." zh="灵犀 X2 实机协作搬运的关键帧。" %}
{% include moct-figure.html file="Fig09_hardware" en="The table tilted more on hardware in all 17 matched layouts. The median paired loss in fifth-percentile rim rise was 6.24 cm." zh="复现 17 组起始布局后，每组真机桌面倾角都比仿真大。以最低桌沿抬升量的第 5 百分位数衡量，实机相对仿真的配对损失中位数为 6.24 厘米。" %}

## <span class="lang-en">Full walkthrough</span><span class="lang-zh">完整讲解</span>

{% include moct-video.html clip="Supplementary" en="Policy, training, comparisons and hardware trials · 4:59" zh="策略设计、训练、对比实验与实机测试 · 4 分 59 秒" %}
