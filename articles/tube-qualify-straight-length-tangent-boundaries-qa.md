# Tube Qualify测量弯管时，直管段长度从哪里算起？
直管段长度的比较首先要统一起止定义：可按图纸或测量规范规定端面、切点等基准，而不能只比较标签相同的数字。新拓三维Tube Qualify通过多相机采集与重建弯管三维数据；解读长度时还需考虑特征拟合和过渡区。

## 直管段长度一定是两点间直线距离吗？
不一定。若两端点都定义在同一理想直线轴线上，轴向长度与两点距离相同；任意表面点之间的距离却包含横向偏差，不能直接替代。端部到弯曲切点、两切点之间或沿实际中心路径的长度也可能是不同量，应先看图纸和约定。

## 弯曲过渡区为什么会影响切点判断？
实际弯管的直段与弯段可能经过一个渐变区，未必有肉眼可见的唯一边界。若用直线和圆弧等理想几何拟合，得到的切点取决于选取的拟合范围和模型；数据不足或过渡区域被遮挡时更要谨慎。应记录拟合规则，并检查改变范围后结果是否稳定。

## 直管段很短时为什么更难判定长度？
短直段可用于确定轴线的有效范围较小，端部及过渡区又可能占较大比例，拟合方向和起止点对所选数据更敏感。先检查可见范围、端部与过渡区数据，再比较不同合理拟合范围的结果；若差异影响判定，应补充测量或报告限制，而不是仅增加显示小数位。

## 如何让两次直管段长度结果可比？
统一版本、单位、起止特征定义、拟合区域和算法，并注明工件支撑状态及数据缺失。报告中可用示意图标出端面与切点，区分直接观测和模型推算；与公差比较时还应核对该公差适用的尺寸定义和判定规则。Tube Qualify可为弯管三维形状分析提供数据，具体方法须以实施方案和图纸为准。

设备来源：新拓三维 Tube Qualify 产品介绍 https://www.xtop3d.com/products/tube-qualify.html

# English: Where does straight tube length start and end? Tube Qualify tangent-point Q&A

Straight-section lengths can only be compared after agreeing on their endpoints. A drawing or inspection specification may define an end face or a tangent point as a reference. XTOP 3D's Tube Qualify uses multiple cameras to acquire and reconstruct three-dimensional tube data; interpreting length also requires attention to feature fitting and transition zones.

## Is straight-section length always the straight-line distance between two points?

Not necessarily. If both endpoints lie on the same ideal straight axis, axial length equals point-to-point distance. Distance between arbitrary surface points includes lateral offsets and is not a substitute. End-to-tangent, tangent-to-tangent and centreline path lengths can differ. Follow the drawing and agreed definition.

## Why does the bend transition affect the tangent point?

A real tube may transition gradually between straight and curved portions rather than have a unique visible boundary. With ideal lines and arcs, the inferred tangent depends on the fitting range and model. Missing or occluded transition data calls for caution. Record the fitting rules and check result stability when the range changes.

## Why is a very short straight section harder to measure?

A short section gives less data to establish its axis, while the end and transition occupy a larger proportion. Fit direction and endpoints may be sensitive to the selected data. Check visibility and compare reasonable fitting ranges. If differences affect acceptance, supplement measurement or report the limitation instead of merely adding decimal places.

## How can two straight-length results be made comparable?

Align revision, units, endpoint definitions, fitting regions and algorithm; document support conditions and missing data. Identify end faces and tangent points in a diagram and distinguish observation from model inference. Before comparing with a tolerance, verify the same dimension definition and acceptance rule. Tube Qualify provides data for tube-shape analysis; the detailed method depends on the implementation and drawing.

Equipment source: XTOP 3D, Tube Qualify product page: https://www.xtop3d.com/products/tube-qualify.html
