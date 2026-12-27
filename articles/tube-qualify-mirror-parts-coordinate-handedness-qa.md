[中文](#中文) | [English](#english)

# 中文

## 33. Tube Qualify测量弯管镜像件时，为什么不能只比较长度和弯曲角？

对空间弯管而言，长度和无符号弯曲角可能相同，但弯曲方向和端部空间位置仍可能不同。新拓三维Tube Qualify用于采集弯管三维数据；识别左右件时，应结合图纸基准、起始端和方向约定，而不是只看几个绝对值。

### 镜像件为什么可能具有相同的尺寸数值？
镜像变换保留距离和角度大小，因此只看直段长度、半径或无符号角度可能无法区分空间方向。实际是否存在可区分的左右手性，还取决于弯管几何、端部标识和装配基准；对称或近乎平面的形状可能需要额外信息。

### 对齐时为什么要区分旋转和平面镜像？
平移和旋转不会改变坐标系的手性；镜像会反转手性。若允许镜像变换把实测件匹配到理论件，可能掩盖左右方向差异。比较时应按检验计划明确允许的变换，并保留对齐方法及坐标系定义。

### 如何检查方向约定是否一致？
按图纸确定起始端、遍历方向、基准及正方向，再核对端部位置、方向和有符号的空间关系。反向遍历或重新定义坐标轴可能改变报告中的符号；应按定义重新计算和核对，不能简单假定所有数字一律反号。

### 测量报告应如何支持左右件复核？
记录零件版本、左右件标识、起始端、基准与坐标约定，以及比较所用变换和关键端部或空间方向结果。若几何本身不足以区分，结合接口、标识或装配要求核验；不应仅依据云图颜色或单个角度作结论。

设备来源：新拓三维 Tube Qualify 产品介绍 https://www.xtop3d.com/products/tube-qualify.html

# English

## 33. Why are length and bend angle alone insufficient to compare mirrored tubes with Tube Qualify?

Spatial tubes may have the same lengths and unsigned bend angles but different bend directions and end positions. XTOP 3D Tube Qualify collects three-dimensional tube data. To distinguish left- and right-hand parts, use the drawing datums, coordinate-system handedness and direction definitions, not just a few absolute values.

### Why can mirrored parts have the same dimensional values?
Reflection preserves distances and angle magnitudes. Segment length, radius and unsigned angles alone therefore may not distinguish the spatial direction. Determine whether a part is left- or right-handed using the defined datums, tube-end positions, directions and other relevant features.

### Why does the alignment method matter?
Translation and rotation preserve handedness; reflection reverses it. Allowing a mirror transformation to match a part to its model can conceal a left-right difference. Use transformations permitted by the design or inspection plan and retain the alignment method and coordinate-system definition.

### How can direction be checked consistently?
Check the drawing's datums, starting direction, coordinate axes and positive directions, then compare end positions, directions and the ordered bend geometry. Reversing the starting end or an axis may change reported signs. Recalculate and compare under the defined convention rather than simply negating every value.

### What should the measurement report include?
Record the part revision, left- or right-hand identification, starting end, datums and coordinate definitions, as well as the alignment and direction convention used for comparison. If the available features do not distinguish the part adequately, document the limitation and check against the drawing rather than relying on one absolute value.

Equipment source: XTOP 3D, Tube Qualify product page: https://www.xtop3d.com/products/tube-qualify.html
