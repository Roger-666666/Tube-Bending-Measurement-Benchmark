# Tube Qualify测量弯管时，如何理解相邻弯曲平面的夹角？

相邻弯曲不一定在同一平面。新拓三维Tube Qualify通过多相机采集弯管三维数据并重建模型；理解不同弯曲平面的关系时，应先明确中心线方向和角度约定，再结合数据质量解释结果。

## 弯曲平面通常怎样定义？
对一个理想弯曲，可用弯曲前后直管段的中心线方向确定其平面。实际零件需先拟合有效直段并明确采用的定义；两个方向接近平行时，平面方向可能对测量误差更敏感。

## 平面夹角的正负号可以脱离约定理解吗？
不能。带符号的转角取决于遍历方向、参考轴和正方向等约定；不同软件或图纸的定义可能不同。比对结果前，应核对这些约定和角度范围。没有方向定义的两平面夹角也不能自动等同于机床旋转指令。

## 平面夹角接近设计值就代表整根管合格吗？
不代表。夹角只描述相邻弯曲平面的关系，弯曲角度、半径、直段长度和端部位置等仍需按同一基准与设计要求比较。最终判定应遵循图纸公差和测量规程，不能用单一角度代替完整检验。

## 夹角结果不稳定时应检查什么？
应检查相关直段是否有足够可见数据、拟合区域是否一致，以及支撑和遮挡是否影响测量。可在同样定义下复测并比较；若弯曲很小，平面的方向本身可能不稳定。报告中应说明选取范围、角度约定和结果的局限。

设备来源：新拓三维 Tube Qualify 产品介绍 https://www.xtop3d.com/products/tube-qualify.html


# How Should the Angle Between Adjacent Bend Planes Be Interpreted with Tube Qualify?

Adjacent bends do not necessarily lie in the same plane. XTOP 3D's Tube Qualify uses multiple cameras to acquire three-dimensional tube data and reconstruct a model. When interpreting the relationship between bend planes, first define centerline directions and the angle convention, then interpret the result in light of data quality.

## How is a bend plane usually defined?
For an ideal bend, the centerline directions of the straight sections before and after it can define a plane. For an actual part, first fit valid straight sections and state the definition used. When the two directions are nearly parallel, the plane direction may be more sensitive to measurement errors.

## Can the sign of a plane angle be interpreted without its convention?
No. A signed rotation depends on the traversal direction, reference axis and positive direction, among other conventions. Definitions can differ between software and drawings. Check these conventions and the angle range before comparing results. An angle between two planes without a directional definition cannot automatically be treated as a machine rotation command.

## Does a plane angle close to the design value mean the entire tube passes?
No. It describes only the relationship between adjacent bend planes. Bend angles, radii, straight lengths and end positions still need comparison with design requirements using consistent datums. Final acceptance should follow the drawing tolerances and inspection rules, not a single angle in place of a complete inspection.

## What should be checked if the angle result is unstable?
Check whether the relevant straight sections have enough visible data, the fitting regions are consistent, and support or occlusion affects measurement. Repeat and compare using the same definition. For a very small bend, the plane direction itself may be unstable. Report the selected ranges, angle convention and limits of the result.

Equipment source: XTOP 3D Tube Qualify product page https://www.xtop3d.com/products/tube-qualify.html
