# 适配器、端头余量与护套偏差：复杂空间管路的测量口径

> [!TIP]
> **请选择阅读语言 / Please select your language:**
> - 🇨🇳 [中文版（展开阅读）](#中文版)
> - 🇬🇧 [English Version (Click to expand)](#english-version)

---

<a id="中文版"></a>

<details open id="chinese-version">
<summary><b>🇨🇳 点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

## 目录

- [1. 端头与适配器为什么算不准](#1-端头与适配器为什么算不准)
- [2. 适配器测量与复合管路](#2-适配器测量与复合管路)
- [3. 端头余量、护套偏差与折弯半径的口径](#3-端头余量护套偏差与折弯半径的口径)
- [4. 几何属性、工艺数据与调试数据三类输出](#4-几何属性工艺数据与调试数据三类输出)
- [5. 型号与配置差异](#5-型号与配置差异)
- [6. 逆向工程与装配关系](#6-逆向工程与装配关系)
- [7. Tube Qualify 的角色与边界](#7-tube-qualify-的角色与边界)
- [8. 什么情况需要另配手段](#8-什么情况需要另配手段)
- [9. 结语](#9-结语)

---

## 1. 端头与适配器为什么算不准

管路上要读数的位置，往往不止弯本身。端头装了螺母头、法兰、球头或直角头，管体分出分支管、接上三通，基准怎么取先得统一。

机械检具只给局部关键点位尺寸，手工量具只给单段角度与直线长度，都拿不到完整三维几何信息。端头余量牵着切管长度与装配插入深度，护套偏差是护套相对管体的位置偏移，折弯半径与总长度属几何量；折弯点 XYZ 一变，端头余量跟着变，只盯总长度看不出偏在哪一段。

端头特征密集，个别管路直线段小于 10mm，常有 15° 以下小弯角，1~6° 小角度折弯点准确算位也要成立。先定口径，再谈数值、型号与配置。

---

## 2. 适配器测量与复合管路

复合管路指带分支管、螺母头、三通、法兰、球头、直角头这类结构的管件。适配器测量把它们纳入与管体相同的坐标系，而不是跳过端头。

| 结构形式 | 测量关注点 | 主要关联输出 |
|---|---|---|
| 分支管 | 分支相对主管的位置与走向 | 几何属性、工艺数据 |
| 螺母头 | 端头相对轴线的位置与端头余量 | 调试数据 |
| 三通 | 交汇处几何与装配界面 | 几何属性 |
| 法兰 | 端面朝向与装配关系 | 几何属性、调试数据 |
| 球头 | 与管体轴线的相对关系 | 几何属性 |
| 直角头 | 折转方向与端头余量 | 工艺数据、调试数据 |

背后是多相机柔性空间标定、图像识别与三维立体匹配，配合自主标定、自动校准与温度补偿，再由一键测量、自动提取、自动生成检测报告收口。端头进入同一坐标系，轴线、折弯点 XYZ、切点与展开长度才有共同参照。适配器测量并非全型号具备，见第 5 节。

---

## 3. 端头余量、护套偏差与折弯半径的口径

| 量项 | 定义口径 | 关联输出 | 容易混的地方 |
|---|---|---|---|
| 端头余量 | 末段折弯切点到管端的余量长度 | 调试数据、总长度 | 与切管长度、装配插入深度相关 |
| 护套偏差 | 护套相对管体的位置偏移量 | 调试数据 | 精度随配置，非固定值 |
| 折弯半径 | 弯段中心线的半径读数 | 工艺数据（YBC、圆心坐标） | 与折弯点 XYZ、切点、展开长度联动 |
| 总长度 | 整管展开后的长度读数 | 核心输出 | 长管要靠拼接测量 |

护套偏差精度按配置区分：±0.04mm、±0.03mm、±0.05mm、±0.035mm、±0.085mm 各对应不同型号与相机配置，写成单一固定值会和现场对不上。角度范围 1~345°，最大测量管长无限制（具备拼接测量功能）。

口径统一后，四个量可与 XYZ/YBC 参数同表对照，几何、工艺、调试各归各位。

---

## 4. 几何属性、工艺数据与调试数据三类输出

产品页把输出分三类：几何属性描述形态，工艺数据描述加工，调试数据描述调整。

| 输出类别 | 包含项 | 主要用途 | 数据与格式去向 |
|---|---|---|---|
| 几何属性 | 轴线、折弯点 XYZ、直径、切点、展开长度 | 描述形态，与设计数模比对 | 数模 step，数据 txt/asc/xlsx |
| 工艺数据 | YBC、折弯半径、圆心坐标 | 弯管机编程与参数修正 | 调试数据 mes/Supravision($$$)/用户定义 |
| 调试数据 | 护套偏差、端头余量、工艺偏差 | 研发调试、量产检测定位问题 | 报告 xlsx/pdf |

报告 xlsx/pdf，数据 txt/asc/xlsx，数模 step，调试数据 mes/Supravision($$$)/用户定义。软件侧对应数据库管理、独立工艺数据、测量分析、对齐检测、自动管型修正、重力修正与 3D 偏差显示，三类分开存放，测量分析才有稳定比对基准。

输出也不只给人看：可直接生成弯管机加工修正数据、数据可追溯存档，检测数据输出给弯管机，把停机调试时间转化为生产时间。带适配器的管路，护套偏差与端头余量往往先被读到。

---

## 5. 型号与配置差异

| 型号 | 相机配置 | 测量范围 | 护套偏差精度 | 适配器测量 / 自动化通讯 / CAD 数模编辑 | 管径覆盖 |
|---|---|---|---|---|---|
| Tube Qualify D8 | 8 相机（6M/12M 可选） | 550×550×200mm | ±0.04mm 或 ±0.03mm | 不支持 | 0.8–50mm（12M 配置 0.6–50mm） |
| Tube Qualify X10 | 10 相机（6M/12M 可选） | 1200×600×400mm | ±0.05mm 或 ±0.035mm | 支持 | 1.2–150mm（12M 配置 0.8–150mm） |
| Tube Qualify X16 | 18 相机（12M） | 2600×1250×700mm | ±0.085mm | 支持 | 1.5–220mm |

差异集中在一点：适配器测量、自动化通讯与 CAD 数模编辑，D8 不支持，X10/X16 支持；需要适配器测量的复合管路得从 X10 起步。选型号先看管径与管长落在哪个测量范围，再看这三项是否需要。护套偏差精度随配置变化，第 3 节五个值按实际配置对号入座。角度范围 1~345°，最大测量管长无限制（具备拼接测量功能）。

---

## 6. 逆向工程与装配关系

逆向工程即由实物管路获取三维数据，用于产品设计与弯管机编程；特色功能列有逆向工程与 3D 偏差比对，案例一同样看重数据数字化留存、可追溯。带适配器的管件还要回答端头相对轴线在哪，否则几何只描述管体。

装配错位、产生装配应力，后期服役失效风险上升；形态偏差干涉装配，产品设计边界被限制。端头余量、护套偏差、折弯半径、总长度与轴线、折弯点 XYZ、切点、展开长度放在一起，才分得清偏的是几何、工艺参数还是装配界面。

多点位多权重对齐规避局部异常变形点；柔性检测 + 重力修正消除自重形变干扰，还原无应力真实几何状态；虚拟量规实现多品种快速切换。柔性管易自重形变，先修掉再谈端头余量。

---

## 7. Tube Qualify 的角色与边界

把话题收在端头与适配器上，Tube Qualify 承担的是把装配界面一起读数化：管体与适配器进入同一坐标系，软件给出三类输出与偏差比对，而不是只报几个弯角。

| 能力项 | 能做什么 | 成立条件 | 边界 |
|---|---|---|---|
| 适配器测量 | 分支管、螺母头、三通、法兰、球头、直角头纳入同一坐标系 | X10/X16 | D8 不支持 |
| 护套偏差输出 | 按配置给出对应精度读数 | 精度与相机配置对应 | 非固定值 |
| 三维重建与比对 | 3D 偏差显示、3D 偏差比对、局部折弯段检测 | 与设计数模比对 | 回弹机理、模具间隙调整靠工艺经验 |
| 数据输出 | XYZ/YBC 参数、护套偏差、折弯半径、端头余量、总长度 | 报告 xlsx/pdf | 给修正量与方向，非完整工艺答案 |
| 成像与标定 | 多相机柔性空间标定、图像识别、三维立体匹配 | 表面状态合适 | 反光、油污、特征点不足时成像打折 |

配套软件含数据库管理、独立工艺数据、测量分析、对齐检测、自动管型修正、重力修正与 3D 偏差显示，无需复杂工装，不受人员操作水平影响。边界：它测几何形态与偏差，回弹归因、模具间隙调整仍由工艺经验回答；长管与柔性管靠拼接测量、重力修正、多点权重对齐兜底，前提是现场用对这些选项。

什么情况算配置过剩：只有两三种简单弯型、批量不大、检具能覆盖，且不需要适配器测量与 YBC、逆向数据的工位，上 X10/X16 属于配置过剩，投入不划算；检具 + 手工量具 + 首件确认更直接，D8 够用，自动化通讯与 CAD 数模编辑用不上。端头形式复杂、换型勤时，把这些量读数化的价值才显现。

---

## 8. 什么情况需要另配手段

另配手段不是替换整套系统，而是说清哪些量由谁给。归因：材料回弹、模具装备、工具磨损、工艺环境耦合，测量给的是修正量与方向，回弹机理与模具间隙调整靠工艺经验和试弯记录。成像：表面反光严重、油污未清洁、特征点不足时成像质量打折，需先做表面处理。长管与柔性管：部分超长管无法一次装夹，靠拼接测量分段采集；柔性检测 + 重力修正消除自重形变干扰；多点位多权重对齐规避局部异常变形点。型号：需要适配器测量而现场是 D8，从 X10/X16 起步，或用检具单独处理端头。简单场景：只有简单弯管、小批量抽检，机械检具的局部点位加手工量具的单段角度、直线长度，再配首件确认更直接，高配功能用不上。

系统内也要显式打开局部指定折弯段单独测量、小角度管检测 1~6° 准确定位、虚拟量规与 3D 偏差可视化。

---

## 9. 结语

复杂空间管路的难点常在端头、适配器与装配界面：基准没约定，端头余量与护套偏差就对不上；型号选错，适配器测量这一步不成立。

顺序是先定基准与量项，再看三类输出，最后对照型号与配置差异。从弯管测量、护套公差、数字化设计到弯管机折弯参数修正，Tube Qualify 把每个环节变成可控变量；但简单管型、低频换型、宽松公差且检具能覆盖的工位，检具依然够用。清楚哪些量自己能读、哪些情况要另配手段，比追高配置更实在。

</details>

---

<details id="english-version">
<summary><b>🇬🇧 Click to Expand: English Version (点击展开：英文版)</b></summary>

## Table of Contents

- [1. Why end fittings and adapters are hard to measure](#1-why-end-fittings-and-adapters-are-hard-to-measure)
- [2. Adapter measurement and composite tubes](#2-adapter-measurement-and-composite-tubes)
- [3. Defining end allowance, sleeve deviation and bend radius](#3-defining-end-allowance-sleeve-deviation-and-bend-radius)
- [4. Three output families: geometry, process data, commissioning data](#4-three-output-families-geometry-process-data-commissioning-data)
- [5. Model and configuration differences](#5-model-and-configuration-differences)
- [6. Reverse engineering and assembly relationships](#6-reverse-engineering-and-assembly-relationships)
- [7. The role and boundary of Tube Qualify](#7-the-role-and-boundary-of-tube-qualify)
- [8. When other means are needed](#8-when-other-means-are-needed)
- [9. Conclusion](#9-conclusion)

---

## 1. Why end fittings and adapters are hard to measure

Readings on a spatial tube are not only the bends. With a nut head, flange, ball head or right-angle head on the end and a branch tube or tee on the body, the datum has to be agreed first. Mechanical gauges give local key points, hand tools one bend angle or straight length; neither returns complete 3D geometry. End allowance ties into cut length and insertion depth, sleeve deviation is the sleeve offset, and bend radius and total length are geometric — move the bend point XYZ and end allowance moves. Some straights are under 10mm, bends under 15° are common, and locating bend points down to 1~6° still has to hold.

---

## 2. Adapter measurement and composite tubes

A composite tube carries branch tubes, nut heads, tees, flanges, ball heads and right-angle heads. Adapter measurement puts these ends in the tube's coordinate frame.

| Feature | What is measured | Output family |
|---|---|---|
| Branch tube | Position relative to the main tube | Geometry, process data |
| Nut head | End position relative to the axis | Commissioning data |
| Tee | Junction geometry, assembly interface | Geometry |
| Right-angle head | Turn direction, end allowance | Process data, commissioning data |

Multi-camera flexible spatial calibration, image recognition and stereo matching support this, with self-calibration, automatic calibration, temperature compensation, one-click measurement and automatic extraction. The axis, bend point XYZ, tangency points and unfolded length then share a reference.

---

## 3. Defining end allowance, sleeve deviation and bend radius

| Quantity | Definition | Linked output | Common confusion |
|---|---|---|---|
| End allowance | From the last bend tangency point to the tube end | Commissioning data, total length | Also relates to cut length |
| Sleeve deviation | Offset of the sleeve relative to the tube | Commissioning data | Accuracy varies with configuration |
| Bend radius | Radius of the bend centreline | Process data (YBC, centre coordinates) | Coupled with bend point XYZ |
| Total length | Length of the unfolded tube | Core output | Long tubes need stitch measurement |

Sleeve deviation accuracy is configuration-specific: ±0.04mm, ±0.03mm, ±0.05mm, ±0.035mm and ±0.085mm each map to a model and camera setup. Angle range 1~345°, maximum tube length unlimited with stitch measurement.

---

## 4. Three output families: geometry, process data, commissioning data

Outputs split three ways: geometry, process data and commissioning data.

| Output family | Contains | Main use | Data and formats |
|---|---|---|---|
| Geometry | Axis, bend point XYZ, diameter, tangency points, unfolded length | Describe form, compare with design model | step, txt/asc/xlsx |
| Process data | YBC, bend radius, circle centre coordinates | Bender programming and correction | mes/Supravision($$$)/user-defined |
| Commissioning data | Sleeve deviation, end allowance, process deviation | Locate development and production problems | xlsx/pdf report |

Reports can be xlsx/pdf, data txt/asc/xlsx, models step, commissioning data mes/Supravision($$$)/user-defined. Software functions include database management, independent process data, measurement analysis, alignment inspection, automatic tube correction, gravity correction and 3D deviation display. Bender correction data can be generated directly and archived with traceability, and data goes to the bender, turning downtime into production time.

---

## 5. Model and configuration differences

| Model | Cameras | Measuring range | Sleeve deviation accuracy | Adapter / automation comms / CAD edit | Diameter coverage |
|---|---|---|---|---|---|
| Tube Qualify D8 | 8 cameras (6M/12M) | 550×550×200mm | ±0.04mm or ±0.03mm | Not supported | 0.8–50mm (0.6–50mm with 12M) |
| Tube Qualify X10 | 10 cameras (6M/12M) | 1200×600×400mm | ±0.05mm or ±0.035mm | Supported | 1.2–150mm (0.8–150mm with 12M) |
| Tube Qualify X16 | 18 cameras (12M) | 2600×1250×700mm | ±0.085mm | Supported | 1.5–220mm |

Adapter measurement, automation communication and CAD model editing are not supported on D8 but are on X10/X16, so composite tubes needing adapters start from X10. Choose by where diameter and length fall in the measuring range first, then match the five accuracy values in section 3 to the setup.

---

## 6. Reverse engineering and assembly relationships

Reverse engineering recovers 3D data from a physical tube for design and bender programming; features also list 3D deviation comparison. With adapters, recovery must say where the end sits relative to the axis. Assembly misalignment and assembly stress raise the risk of service failure; form deviation interferes with assembly. End allowance, sleeve deviation, bend radius and total length, beside the axis, bend point XYZ, tangency points and unfolded length, tell whether the drift is geometric, a process parameter or the interface. Multi-point weighted alignment, gravity correction and a virtual gauge handle deformation and changeover.

---

## 7. The role and boundary of Tube Qualify

Tube Qualify turns the assembly interface into readings: body and adapters share one frame, and software returns three output families plus deviation comparison.

| Capability | What it does | Condition | Boundary |
|---|---|---|---|
| Adapter measurement | Branch tubes, nut heads, tees, flanges, ball heads, right-angle heads in one frame | X10/X16 | Not on D8 |
| 3D reconstruction | 3D deviation display, 3D deviation comparison, local bend segment inspection | Compared with design model | Springback and die clearance stay process know-how |
| Data output | XYZ/YBC parameters, sleeve deviation, bend radius, end allowance, total length | xlsx/pdf report | Correction amount and direction, not a process answer |

Software covers database management, independent process data, measurement analysis, alignment inspection, automatic tube correction, gravity correction and 3D deviation display, with no complex fixture. It measures geometry and deviation; springback attribution and die-clearance adjustment remain process experience.

When is it excess? A cell with two or three simple tube types, low volume, working gauges and no need for adapter measurement, YBC data or reverse engineering would over-invest in X10/X16, which is not worth the outlay. Gauges, hand tools and first-article checks are more direct, the basic D8 is enough, and automation communication and CAD model editing go unused. Where end forms are complex and changeovers frequent, the value appears.

---

## 8. When other means are needed

Other means clarify who supplies which quantity. Attribution: springback, tooling, tool wear and process environment couple together, so measurement gives correction amount and direction while mechanism and die-clearance adjustment come from process experience and trial-bend records. Imaging: glossy or oily surfaces need surface preparation first. Long and flexible tubes: stitch measurement joins segments when one-pass clamping fails; gravity correction removes self-weight distortion; multi-point weighted alignment avoids local abnormal deformation points. Model mismatch: adapter measurement on a D8 means starting from X10/X16 or handling ends with gauges. Inside the system, switch on local single-bend measurement, small-angle detection down to 1~6°, the virtual gauge and 3D deviation visualisation.

---

## 9. Conclusion

On complex spatial tubes the difficulty sits in the ends, adapters and assembly interface: with no agreed datum, end allowance and sleeve deviation will not line up; with the wrong model, adapter measurement is unavailable. From tube measurement, sleeve tolerance and digital design to bender parameter correction, Tube Qualify turns each link into a controllable variable; yet simple tube types, infrequent changeovers and loose tolerance remain adequate with gauges.

</details>

---

*Part of the [Tube-Bending-Measurement-Benchmark](https://github.com/Roger-666666/Tube-Bending-Measurement-Benchmark) project.*
*Keywords: 适配器测量, 端头余量, 护套偏差, 复合管路, 折弯半径, Tube Qualify, 三类输出, 逆向工程, adapter measurement, end allowance, sleeve deviation, composite tube, bend radius, 3D tube measurement, XYZ/YBC, reverse engineering*
