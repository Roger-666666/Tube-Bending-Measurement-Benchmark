# 15° 以下的小弯角、不到 10mm 的短直线段：难点在哪，怎么测？

> [!TIP]
> **请选择阅读语言 / Please select your language:**
> - 🇨🇳 [中文版（展开阅读）](#中文版)
> - 🇬🇧 [English Version (Click to expand)](#english-version)

---

<a id="中文版"></a>

<details open id="chinese-version">
<summary><b>🇨🇳 点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

## 目录

- [1. 为什么小弯角难](#1-为什么小弯角难)
- [2. 15° 以下与小于 10mm 的难点拆解](#2-15-以下与小于-10mm-的难点拆解)
- [3. 连续弯、端头、变径的叠加](#3-连续弯端头变径的叠加)
- [4. 识别口径：1~6° 小角度折弯点定位](#4-识别口径16-小角度折弯点定位)
- [5. 局部指定折弯段单独测量](#5-局部指定折弯段单独测量)
- [6. 对修正与编程的意义](#6-对修正与编程的意义)
- [7. Tube Qualify 的角色与边界](#7-tube-qualify-的角色与边界)
- [8. 测量前准备与测不了的情形](#8-测量前准备与测不了的情形)
- [9. 结语](#9-结语)

---

## 1. 为什么小弯角难

航空发动机管件摆上检测台，最容易读错的不是大弯，而是几乎看不出转折的小角度。样品材质为钛合金、不锈钢，管径 5–50mm，常有 15° 以下小弯角，个别直线段小于 10mm，同时连续弯曲、有端头、有变径，精度要求高。

折弯是核心工艺动作，空间形态随折弯持续变化，折弯尺寸偏差成了关键约束。根源是材料回弹、模具装备、工具磨损、工艺环境多因素耦合，表现为折弯角度不对、直线段长度偏差、空间扭转角度偏移，即「弯多、弯少、转错方向」。小角度把困难放大：同样的读数波动，落在 15° 以下的弯上就足以改变判断。

回弹尤其绕不开。钛合金弹性模量 110–120 GPa、屈服强度 800–1100 MPa，回弹量大，小角度折弯后角度损失明显；不锈钢 190–210 GPa、350–700 MPa，回弹中等，连续多弯累积角度误差。所以问题不是「能不能看出弯」，而是能不能把每一处折弯的位置与角度读成数值。角度范围 1~345°、数秒完成三维采集并输出 3D 偏差显示，都围绕这一点。

---

## 2. 15° 以下与小于 10mm 的难点拆解

| 特征 | 难在哪 | 要拿到什么 |
|---|---|---|
| 常有 15° 以下小弯角 | 转折弱，折弯点与切点靠近；钛合金回弹后角度损失明显 | 每一处折弯位置偏差数值、折弯点 XYZ |
| 个别直线段小于 10mm | 相邻弯缺少直段参照，长度偏差易被吸收 | 切点、展开长度 |
| 管径 5–50mm、各种长度 | 局部特征占比小，抽检容易跳过 | 完整三维形貌 |
| 钛合金与不锈钢混用 | 回弹量不同，补偿量不能只按一种材质 | 弯曲参数及修正值 |

前两行是核心：小弯角考角度与位置分辨，短直线段考切点判定稳定性，两者并存时误差互相传递。传统机械检具只拿局部关键点位尺寸，手工量具只量单段角度、直线长度，效率低、人为误差大，都得不到完整三维几何信息。代价也具体：反复试弯调试、废品率高；装配错位与装配应力，服役失效风险上升；形态偏差干涉装配，设计边界受限。

---

## 3. 连续弯、端头、变径的叠加

| 叠加项 | 对识别的影响 | 相关输出 |
|---|---|---|
| 连续弯曲 | 前一段角度与扭转偏移传到后一段，需逐弯定位 | XYZ/YBC 参数、圆心坐标 |
| 有端头 | 端部参与装配，余量要单独读 | 端头余量、护套偏差、总长度 |
| 有变径 | 直径变化处易与切点、折弯点混淆 | 直径、切点、轴线、展开长度 |

难点清单是成组出现的：弯曲参数及修正值、连续弯曲、有端头、有变径、有小弯角、个别管路直线段小于 10mm、常有 15° 以下小弯角、精度要求高。单独一项好办，叠起来才成问题。连续弯要按串读，不锈钢连续多弯累积角度误差；端头与变径把几何属性（轴线、折弯点 XYZ、直径、切点、展开长度）和工艺数据（YBC、折弯半径、圆心坐标）绑在一起，一项读偏，护套偏差、端头余量、工艺偏差跟着偏。分支管、螺母头、三通、法兰、球头、直角头属于同类叠加，需要适配器测量时还要看型号支持。

---

## 4. 识别口径：1~6° 小角度折弯点定位

小角度管检测对应 1~6° 小角度折弯点准确算位，角度范围 1~345°。「算位」不是圈出图像上像弯的地方，而是由重建后的轴线与切点反推折弯点，给出 XYZ 坐标与角度。路径是：多相机柔性空间标定定下相机关系，图像识别找轮廓，三维立体匹配重建形态，自动提取轴线、切点与折弯点；设备侧有自主标定、自动校准与温度补偿，软件侧有一键测量、自动生成检测报告，数秒获取完整测量结果。原理属工业近景摄影测量，无需复杂工装。转折越弱，轴线方向变化越小，切点的微小波动越容易把折弯点推偏，1~6° 定位正好覆盖 15° 以下最吃力的一档。

---

## 5. 局部指定折弯段单独测量

整根采集之外，支持局部指定折弯段单独测量：先采下整根三维形貌，用 3D 偏差显示找出可疑段，再对该段复测，绕开短直段过短带来的干扰。局部分段测量、局部折弯段检测，以及对齐检测、多点权重对齐，都是为这步准备的。好处是读数集中在一个弯上，弯曲参数及修正值更贴近该段；测量数据数字化保存，同一段跨批次可对照。数秒完成完整三维采集、输出 3D 偏差显示、定位每一处折弯位置偏差数值是案例给出的结果，局部测量给了更细的粒度。但局部不替代整根：端头余量、护套偏差、总长度、空间扭转角度偏移仍要在整根语境下读。

---

## 6. 对修正与编程的意义

| 输出 | 落到哪里 | 对修正与编程的意义 |
|---|---|---|
| XYZ/YBC 参数、折弯半径 | 可直接生成弯管机加工修正数据 | 反复试弯调试有量化起点 |
| 3D 偏差比对、每一处折弯位置偏差数值 | 弯曲参数及修正值 | 明确哪一弯偏了多少、往哪个方向补 |
| 逆向工程由实物获取三维数据 | 产品设计与弯管机编程 | 由实物反推设计数模 |
| 端头余量、护套偏差、总长度 | 调试数据、检测报告 | 数据数字化留存、可追溯 |

报告 xlsx/pdf、数据 txt/asc/xlsx、数模 step，调试数据可按 mes、用户定义等格式输出；检测数据输出给弯管机，把停机调试时间转化为生产时间。航空管件常有变径与端头，由实物取三维数据用于产品设计与弯管机编程，等于把设计边界与编程输入统一到同一基准。测量给的是修正量与方向，模具间隙怎么调、回弹机理怎么判，仍属工艺经验。

---

## 7. Tube Qualify 的角色与边界

把前面几节串起来看，Tube Qualify 在这类航空管件上承担三段动作：数秒采集完整三维形貌、与设计数模比对出偏差、把偏差转成可交付的参数与报告；它不替工艺下结论。

配套软件提供数据库管理、独立工艺数据、测量分析、对齐检测、自动管型修正、重力修正、3D 偏差显示；无需复杂工装，不受人员操作水平影响。型号上 D8 为 8 相机、X10 为 10 相机、X16 为 18 相机，相机 6M 或 12M；适配器测量、自动化通讯、CAD 数模编辑只有 X10、X16 支持，D8 不支持。测量范围 550×550×200mm、1200×600×400mm、2600×1250×700mm，最大测量管长无限制（具备拼接测量功能）。边界是给修正量与方向，不给模具间隙与回弹机理的工艺答案。

反向判断也要写清：只有两三种简单弯型、批量不大、公差宽松且检具能覆盖的工位，上三维光学系统属于配置过剩，投入不划算，检具加手工量具加首件确认更直接，很多功能用不上；需要适配器测量的复合管路却只配了 D8，同样用不上。反过来，弯型多、换型勤、弯段多、人工测量反复出错，又有逆向工程与数字化留存需求时，替代实体检具与试错的价值才显现。先数清管型数量、换型频次与检具覆盖面。

---

## 8. 测量前准备与测不了的情形

| 情形 | 准备动作 / 结论 |
|---|---|
| 表面反光严重、油污未清洁、散斑或特征点不足 | 先做表面处理，否则成像质量打折、折弯点定位受影响 |
| 需要 3D 偏差比对 | 备好设计数模，或先建立量规基准 |
| 管径 5–50mm、各种长度 | 确认落在所选型号的测量范围与管径覆盖内 |
| 有端头、有变径、复合管路 | 确认是否需要适配器测量并核对型号支持 |

自主标定、自动校准与温度补偿在设备侧，清洁、装夹、数模版本仍要做实；一键测量降低的是操作门槛，不是免除准备。测不了或用不上的情形：只做少量简单直弯管、不需要 YBC 参数与逆向数据的工位，检具够用，属于配置过剩；表面处理后仍无法稳定成像，读数不可信，不应硬出报告；超出测量范围又不做拼接测量的长管，拿不到整根参数；需要判断回弹机理、模具间隙调整方案的问题，超出几何测量范围。这些情形改用工艺试验或检具更实事求是。

---

## 9. 结语

15° 以下的小弯角与不到 10mm 的短直线段，把「测不清」放大到每一处折弯点：转折弱、直段短、连续弯与端头变径叠加，再碰上钛合金小角度折弯后角度损失明显，检具判像不像、手工量具量一段都不够。路径清楚：数秒完成三维采集并输出 3D 偏差显示，用 1~6° 小角度折弯点准确定位覆盖最吃力的一档，用局部指定折弯段单独测量读细可疑段，再由逆向工程从实物取三维数据落到产品设计与弯管机编程；角度范围 1~345°、数据数字化留存与可追溯，让修正有据可查。边界同样清楚：简单管型、低频换型、宽松公差，检具依然够用。从弯管测量、护套公差、数字化设计到弯管机折弯参数修正，把每个环节变成可控变量，靠的是先把偏差读成数值。

</details>

---

<details id="english-version">
<summary><b>🇬🇧 Click to Expand: English Version (点击展开：英文版)</b></summary>

## Table of Contents

- [1. Why small angles are hard](#1-why-small-angles-are-hard)
- [2. Breaking down bends under 15° and straights under 10mm](#2-breaking-down-bends-under-15-and-straights-under-10mm)
- [3. Consecutive bends, ends and diameter changes](#3-consecutive-bends-ends-and-diameter-changes)
- [4. The identification rule: locating 1~6° bend points](#4-the-identification-rule-locating-16-bend-points)
- [5. Measuring a specified bend segment on its own](#5-measuring-a-specified-bend-segment-on-its-own)
- [6. What it means for correction and programming](#6-what-it-means-for-correction-and-programming)
- [7. The role and boundary of Tube Qualify](#7-the-role-and-boundary-of-tube-qualify)
- [8. Preparation and cases that cannot be measured](#8-preparation-and-cases-that-cannot-be-measured)
- [9. Conclusion](#9-conclusion)

---

## 1. Why small angles are hard

On an aero-engine tube, the features most often misread are not large bends but the near-invisible ones. Samples are titanium alloy and stainless steel, diameter 5–50mm, with frequent bends under 15°, some straight segments under 10mm, consecutive bends, ends, diameter changes and tight accuracy demands. Springback, tooling, tool wear and process environment couple into wrong bend angle, straight length and twist. A small angle amplifies this: the same scatter can flip the judgement. Titanium alloy, 110–120 GPa and 800–1100 MPa, shows large springback and clear angle loss after small-angle bends; stainless steel, 190–210 GPa and 350–700 MPa, accumulates angle error over consecutive bends.

---

## 2. Breaking down bends under 15° and straights under 10mm

| Feature | Why it is hard | What to deliver |
|---|---|---|
| Bends under 15° | Weak turn; titanium loses angle | Deviation of every bend position, bend point XYZ |
| Straights under 10mm | Little straight reference; length deviation absorbed | Tangent points, developed length |
| Diameter 5–50mm, various lengths | Local features are small, sampling skips them | Complete 3D form |
| Titanium mixed with stainless | Springback differs across materials | Bend parameters and corrections |

Small angles demand resolution in angle and position; short straights demand stable tangent points. A mechanical gauge returns local key points only, hand tools a single angle and straight length; neither yields complete 3D geometry. The cost is repeated trial bends and scrap, assembly stress and service-failure risk, and form deviation that restricts design limits.

---

## 3. Consecutive bends, ends and diameter changes

| Stacked item | Effect on recognition | Related output |
|---|---|---|
| Consecutive bends | Angle and twist carry forward | XYZ/YBC parameters, circle centre coordinates |
| Ends | Allowance read separately | End allowance, sleeve deviation, total length |
| Diameter changes | Confused with tangent and bend points | Diameter, tangent points, axis, developed length |

The difficulty list arrives as a group: bend parameters and corrections, consecutive bends, ends, diameter changes, small bends, straights under 10mm, bends under 15° and tight accuracy. Any one item is manageable; the stack is the problem. Consecutive bends must be read as a chain, since stainless steel accumulates angle error. Ends and diameter changes tie geometric attributes to process data (YBC, bend radius, circle centre coordinates).

---

## 4. The identification rule: locating 1~6° bend points

Small-angle detection means accurate location of bend points down to 1~6°, within an angle range of 1~345°. Location is not circling what looks bent in an image: the bend point comes from the reconstructed axis and tangent points, reported as XYZ and an angle. Flexible multi-camera calibration, image recognition and stereo matching rebuild the form; automatic extraction and one-click measurement follow, with a complete result in seconds. The principle is close-range photogrammetry, with no complex fixture or operator dependence. The weaker the turn, the more easily a wobble in tangent points pushes the bend point off.

---

## 5. Measuring a specified bend segment on its own

A specified bend segment can also be measured on its own: capture the whole tube, use the 3D deviation display to find a suspect segment, then re-measure it alone, avoiding interference from an overly short straight. Local segment measurement and multi-point weighted alignment support this step. Readings concentrate on one bend, and digitally stored data allows cross-batch comparison. Complete 3D capture in seconds, a 3D deviation display and the deviation of every bend position are the reported case result; local measurement adds granularity.

---

## 6. What it means for correction and programming

| Output | Where it lands | Meaning for correction and programming |
|---|---|---|
| XYZ/YBC parameters, bend radius | Bender correction data | Quantitative start for trial bends |
| 3D deviation, deviation of every bend position | Bend parameters and corrections | Which bend is off, and the direction to compensate |
| Reverse engineering: 3D data from the part | Design and bender programming | Design model from the part |
| End allowance, sleeve deviation, total length | Debugging data, inspection report | Traceable archiving |

Reports come as xlsx/pdf, data as txt/asc/xlsx, models as step; debugging data can be exported in mes or user-defined formats and passed to the bender, turning downtime into production time. Taking 3D data from the physical part for design and bender programming puts design limits and programming input on one baseline. Measurement gives the amount and direction of correction; die clearance and springback mechanism remain process know-how.

---

## 7. The role and boundary of Tube Qualify

Read together, the sections above describe three moves that Tube Qualify performs here: capture the complete 3D form in seconds, compare it with the design model, and turn deviation into deliverable parameters and reports; it does not make process decisions. Its inspection software adds database management, independent process data, measurement analysis, alignment, automatic tube correction, gravity correction and 3D deviation display, with no complex fixture or operator dependence. On models, D8 carries 8 cameras, X10 10 cameras and X16 18 cameras (6M or 12M); adapter measurement, automation communication and CAD editing come only with X10 and X16.

The reverse judgement: a cell with two or three simple tube types, low volume, loose tolerance and working gauges would be over-investing, and many functions go unused; gauges, hand tools and first-article checks are more direct. Where tube types are many, changeovers frequent and manual measurement keeps failing, the value appears.

---

## 8. Preparation and cases that cannot be measured

| Case | Preparation / conclusion |
|---|---|
| Strong reflection, uncleaned oil, insufficient speckle or features | Treat the surface first |
| 3D deviation comparison needed | Have the design model or gauge reference |
| Diameter 5–50mm, various lengths | Check range and diameter coverage of the model |
| Ends, diameter changes, composite tubes | Check adapter needs and model support |

Self-calibration, automatic calibration and temperature compensation sit on the equipment side, but cleaning, clamping and the design model version are still basic work on site. Cases that cannot be measured, or where the system is unnecessary: a few simple tubes without need for YBC data or reverse engineering are served by gauges; a part still unstable after surface treatment gives untrustworthy readings; a long tube outside the measuring range without stitch measurement cannot yield whole-tube parameters; springback mechanism and die clearance adjustment fall outside geometric measurement.

---

## 9. Conclusion

Bends under 15° and straights under 10mm magnify unclear measurement down to every bend point: turns are weak, straights short, and consecutive bends stack with ends and diameter changes. Titanium also loses visible angle after small-angle bending, so a gauge judging whether the tube looks right is not enough. The route: complete 3D capture in seconds with a 3D deviation display, accurate location of 1~6° bend points, measurement of a specified segment alone, and reverse engineering that takes 3D data from the part into design and bender programming. An angle range of 1~345°, digital archiving and traceability keep corrections checkable.

</details>

---

*Part of the [Tube-Bending-Measurement-Benchmark](https://github.com/Roger-666666/Tube-Bending-Measurement-Benchmark) project.*
*Keywords: 小角度折弯点, 短直线段, 航空发动机管件, 局部指定折弯段单独测量, 逆向工程, 材料回弹, 3D 偏差显示, Tube Qualify, small-angle bend point, short straight segment, aero-engine tube, local bend segment measurement, reverse engineering, springback, 3D deviation display, Tube Qualify*
