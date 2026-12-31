# 弯管纵缝的周向位置怎么测？从截面基准到角度复核

弯管的中心线和端部位置合格，并不能自动说明纵向焊缝位于图纸要求的周向区域。管子经过弯曲后，轴线方向沿长度变化；只看一张照片上的“上方”或比较两个未经统一基准的角度，容易把摆放差异当成缝位变化。测量前应先明确指定截面、角度零方向、正向和容差，以及焊缝在图纸中的定义。

## 先定义“缝在哪里”

纵缝可能有余高、宽度和不规则边缘。应按图纸或检验方案确定评价对象：是可见焊缝中心、边界，还是规定的标记线；不能随意把最高点当作中心。记录确定中心的方法，必要时与人工标记或其他经验证的方法对照。污物、飞溅、反光、涂层及遮挡都可能使图像或点云中的缝迹不清楚；识别不可靠的区段应标记为未评估，而不是插值后当作实测。

## 在指定截面建立角度基准

按规定的装配基准定位工件，在图纸指定的沿程位置取截面。用周围足够覆盖且避开焊缝的母材数据拟合局部截面和中心，确定该处中心线切向；截面通常取近似垂直于该切向的平面。将图纸规定的参考方向投影到截面，作为零角方向，再由中心指向缝中心的径向方向计算有符号角度。明确观察方向、角度范围和跨越零度时的差值算法，避免把359°与1°误判为相差358°。

若参考方向与局部切向接近平行，投影会很短，角度不稳定，应按方案改用有效基准。多个截面之间的零方向如何延续必须事先约定：例如由图纸定义、基准特征或明确的坐标框架给出。连续弯曲和空间扭转时，不能默认每个截面的“竖直向上”就是同一个周向方向，也不能仅凭角度变化断言材料发生扭转。

## 采集与复核

使用能够同时定位母材与缝迹的三维数据或图像，并保证截面附近足够覆盖；多视角拼接应检查重叠和错位。固定截面位置、拟合范围和识别参数，复测相同工件；改变摆放后按同一基准重新对齐，再比较角度。对模糊区、椭圆化明显或靠近弯曲过渡的区域检查拟合残差，并用独立方法在代表性位置复核。参考方向、中心拟合、缝中心识别和截面定位都会贡献角度不确定度；接近公差边界时，结合设备验证和不确定度按项目判定规则处理，不以显示位数替代准确度。

报告应保存原始数据、工件状态、基准和坐标方向、截面位置、缝中心定义、覆盖缺失、拟合范围、角度结果、容差及判定规则。周向位置测量只回答缝迹的位置是否符合要求，不能替代焊缝内部缺陷、强度或密封性检验；这些项目应按适用规范采用独立检验方法。

---

# Measuring the Clock Position of a Bent Tube's Longitudinal Seam

A longitudinal seam's position around a tube is not defined by a picture alone. Bending can change the section and the apparent seam direction. A useful result needs a specified inspection station, a local section frame, a seam definition and a signed angle convention. Agree on these with the drawing and acceptance specification before measuring.

## Define the seam and the station

Decide whether the feature is the seam centre, a visible edge or another specified line. A wide, ground or poorly visible seam can yield different answers for each choice. Identify stations by an agreed datum and distance, and record how the seam centre is located. Avoid treating glare, scale, coating boundaries or a scratch as a seam. If visibility is insufficient, improve the view or mark the result as indeterminate rather than guessing.
## Build a local section reference
Locate the local tube centreline from suitable sections away from the seam and damaged areas. At each station use the local tangent to define a normal section plane. Project the drawing's datum or fixture reference into that plane as zero, and define the viewing direction and rotation sense. If the projection is unstable, agree on another reference. Do not compare angles measured from different datums or opposite viewing directions without conversion.
## Angle and verification
In the section, measure the signed angle from zero to the vector from the fitted centre to the defined seam point, about the local tangent. Use a consistent signed or 0–360 degree convention. Document the centre-fitting method and excluded areas for an oval or deformed section. Across bends, transfer the reference consistently under the drawing or an agreed frame-transport rule and check its direction at each station.
## Acquire, repeat and report
Capture seam and datum with sufficient coverage and resolution; record blind areas, reflections and point-selection rules. Repeat after repositioning and compare with an independent method or reference part where practicable. Check sensitivity to section location, centre fit and seam selection. Use the drawing's tolerance and the validated uncertainty of the actual setup, not a universal limit. Report the part and revision, station, datum, seam definition, sign convention, angle, method, repeatability or uncertainty and exclusions. If identification or the datum is unreliable, report the limitation rather than a confident pass/fail.
