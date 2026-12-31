# 管端内径数值合格，塞规却进不去？先对齐测量定义再查原因

管端测得的内径落在图纸范围内，通端塞规却不能按规定进入：先别急着认定测量设备或量规有错。两者可能并没有检查同一个量。一个数值可能来自某一截面、某一方向或拟合圆；塞规则与实际内表面的接触、插入深度和姿态有关。先核对图纸、检验规范和量规操作要求，再追查差异。

## 先把两个问题写清楚

确认被测特征是管端内孔、扩口还是接头内孔，图纸要求的是哪一段、哪种尺寸定义、基准及验收规则。记录通端或止端、量规标识、有效尺寸与校准状态、规定插入深度和操作方式。不要把“进了一点”记成通过，也不要用强力或敲击让量规进入；是否允许转动、施力以及判定方法以适用规范为准。

数值测量同样要写明：截面位置与范围、采样覆盖、测头或光学方法、拟合或评定算法、单位和不确定度。最小二乘拟合圆直径是对采样点的整体描述，不自动等于可通过实体圆柱的最大尺寸。只看平均值、单方向读数或彩色偏差图，都可能掩盖局部收缩和形状误差。

## 一个示意：平均直径不是通行证

假设某截面的两个正交方向分别约为 20.02 mm 和 19.98 mm，简单平均为 20.00 mm。若规定的检查涉及一支约 20.00 mm 的圆柱通端，较窄方向可能限制进入，即使平均数看起来理想。这只是帮助理解的示意，不是实际判定：真实孔形、其他方向、深度、量规尺寸及不确定度都会影响结果，两个方向也不能定义完整孔形。

即便每个截面单独看似足够大，沿深度的中心偏移、锥度、弯曲或局部凸起也可能阻碍规定长度的量规。相反，有限采样可能漏掉狭窄区域；部分孔壁不可见时，扫描结果不能证明整段通畅。虚拟量规分析只有在几何覆盖、算法、姿态和实体量规对应关系都经过验证后，才可作为补充证据。

## 按同一位置逐项排查

1. 核对图纸版本与验收条件，确认量规类型、尺寸、磨损与校准有效期，查清“不能进入”的实际深度和接触位置。
2. 在不改变验收表面的前提下检查毛刺、异物、涂层及损伤。是否清洁或去除毛刺必须遵循工艺文件；处理前后分别记录，不能把改变后的状态当成原始状态。
3. 复测同一管端：沿规定深度设置多个截面，增加周向覆盖，保留原始点和剖面图。对内孔形状、局部最小间隙、轴线变化和数据缺失区分别报告，不只输出一个拟合直径。
4. 在允许的操作条件下重复实体检查，并用适合内孔及量程的独立方法复核关键区域。复测时记录人员、量规、姿态、温度和重复结果；接触式测头的力也可能改变薄壁件。
5. 比较时把评定范围、表面状态和不确定度放在一起。靠近限值或两种结果仍冲突时，隔离待判件，交由质量与设计人员依据约定的判定规则处理，不以某一种方法的单次读数擅自放行。

## 报告应能让别人复现

建议记录零件与图纸版本、管端编号、被测深度、表面状态、量规编号及校准、操作与通止结果；附数值测量的采样覆盖、算法、关键剖面、缺失区、复测结果和不确定度。明确哪些是已验证事实，哪些只是原因假设。

塞规回答的是在规定条件下的功能性检查，数值测量帮助定位和解释几何差异。两者不是简单的替代关系：先让它们检查同一范围、同一状态，再依据适用要求作结论。

# A tube-end bore passes by the numbers but the plug gauge will not enter

A reported bore diameter can be within a drawing range while a GO plug cannot enter as specified. Neither result alone proves the equipment wrong: a point-to-point value or fitted circle may describe a different measurand from a physical gauge contacting the bore over a prescribed depth. Start with the drawing, inspection procedure and gauge instructions.

## Define both checks

Identify the feature and the length under inspection, size definition, datum and acceptance rule. Record GO or NO-GO, gauge identity, effective dimension, calibration status, required depth and handling procedure. Partial insertion is not automatically a pass. Do not force or hammer the gauge; permitted rotation and force must follow the applicable procedure.

## Investigate the disagreement

Check burrs, contamination, coating, dents and local deformation without changing the specified surface. Inspect entry and the full required depth. Compare point-to-point sizes in multiple directions and axial sections; a fitted circle can hide ovality or a local constriction. Verify the measured area, sampling density and fitting limits. If accessible, map the surface with another suitable method and repeat the gauge check using a verified gauge under the same procedure.

For illustration, two orthogonal diameters of 20.02 and 19.98 mm average 20.00 mm, yet a 20.00 mm plug may be blocked by the smaller direction. This simplified example is not an acceptance decision: actual surface, other directions, depth, gauge tolerance and measurement uncertainty must be considered under the applicable drawing and procedure.

## Record and decide

Record the part and drawing revision, stopping location and depth, surface condition, gauge identity and status, measured sections, sampling and fitting method, repeatability and uncertainty. Investigate bias before concluding; do not clean or rework merely to obtain a pass without an approved process. Isolate unresolved discrepancies for the quality and design team to decide under the specified acceptance rule, rather than declaring either method wrong from one reading.
