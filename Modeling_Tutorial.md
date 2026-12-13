# 我的大脑｜从 FreeSurfer 到 Blender 的建模教程

**2026-12-08 · 本人的重建结果 · 毫米尺度**

> [!TIP]
> [打开 Blender 工程](Personal_Brain.blend)或[交互式网页](static_site/index.html)。Blender 的解剖结构、打印母版、分体装配分别储存在独立集合中，组内坐标保持原位。

## 1. 选用真实解剖表面

使用现成 FreeSurfer subject 的 `surf/lh.pial`、`surf/rh.pial`、`mri/aseg.mgz` 与 `mri/orig.mgz`。原始 MRI 体素先前已经完成了重建。pial 表面追随皮层灰质与脑脊液之间的边界，保留了左右各自的脑沟和脑回，因此直接作为两侧皮层的建模来源。BEM 是用于边界元电磁计算的边界层，平滑脑壳形状适合其求解目的。此工程使用 pial 构造皮层细节。

对小脑使用 aseg 标签 7、8、46、47，合并左右小脑灰白质并提取外包络。脑干使用标签 16。打印和网页保留了这两组的个体轮廓，小脑薄小叶和脑干内部结构超出了这套自动分割所描述的精度。没有用标准大脑模板替换任何区域。

## 2. 将不同类型的坐标放到一起

三角网格顶点已经在 FreeSurfer Surface RAS 坐标下。aseg 中每个标签记录的是体素数组索引，需要用头文件的 `vox2ras-tkr` 变换到同一毫米坐标系。本项目核对了 aseg 和 orig 的尺寸、仿射及 `vox2ras-tkr`。源网格为 403 × 403 × 403，体素间距约 0.635 mm。统一坐标后，左右 R、前后 A、上下 S 各自有固定含义，避免左右翻转或小脑错位。

## 3. 从解剖轮廓得到闭合实体

```mermaid
flowchart LR
  L[左右 pial 裁定皮层轮廓] --> U[0.42 mm 统一栅格]
  A[aseg 标签提取小脑及脑干] --> B[坐标变换及重采样]
  B --> U
  U --> M[合并区域并提取闭合等值面]
  M --> D[保拓扑减面及误差统计]
  D --> P[轴向切分及双销盲孔]
  D --> W[整脑母版]
```

1. 用 VTK 逐体素填充左右 pial 闭合表面的内部。把小脑和脑干的分割标签变换到同一个 0.42 mm 栅格，将它们并入整体。此步主要解决不同表面贴合处的重叠和缝隙。`0.42 mm` 表示网格建模间隔，源 MRI 的信息量仍由原始采集和分割决定。
2. 对合并掩模做弱高斯平滑，取 0.5 等值面。Marching Cubes 在邻近体素之间推断边界位置，得到连续三角曲面。保留主体，丢弃与主体分离的小闭合面，几何验收记录可读到各分量体积。
3. 用 Manifold 的容差减面减少冗余三角面，设置 0.075 mm 简化容差，并校验整体体积变化小于 0.1%。对每个半球采样 18,000 个原始顶点，计算到打印模型最近三角面的距离。几何报告包含中位数、第 95 百分位和最大值。交界区域及被并入打印体的内侧表面允许出现局部较大差异，因此报告衡量的是几何处理偏移。

## 4. 设计分体和定位销

在轴向截面中考察候选切面，要求切分后上下各为单一实体。对切面上下取约 9 mm 厚度的共同内部区域，以欧氏距离变换找远离边界的区域，再寻找第二个相距至少 55 mm 的位置。沿轴向在两个位置同时加工 Ø5.5 mm 圆孔，上下深各 7.5 mm。每个独立定位销 Ø5 mm、长 12 mm，首尾有短倒角。通过实体交集验证两半互不穿插、销体可放入两孔。

分体装配保留统一坐标。导出打印版时，翻转下半部，把两者的切面分别放到 Z=0；这一步只做刚体旋转和平移，尺度保持 100%。网页里的分离动作只改变显示位置，滑块回零即可恢复装配位置。

## 5. 在 Blender 里观察和修改

1. 在右上角「大纲视图」展开四个集合。默认显示「打印母版」。切换到「解剖结构」可单独检查左右半球和小脑、脑干。切换到「分体装配」可检查两个定位销和盲孔。每次保留一套集合可避免重叠遮挡。
2. 视图选择物体后按小键盘小数点聚焦。按住中键旋转，用滚轮缩放。场景采用毫米尺度，每个 Blender 单位等于 1 mm。打印请使用已摆正的 STL，修改打印几何后按毫米重新导出。
3. 若要更改孔径或销的位置，在生成脚本里修改两处圆柱工具参数并重新生成，同时复查定位销直径和部件交集。保留原始解剖结构集合供比较。
4. 若要检查 MRI 边缘，打开 Freeview，同时载入该 subject 的 `mri/orig.mgz` 及双侧 pial 表面，在轴位、冠状位、矢状位逐层比较。自动分割的解剖异质性和测量用途需另行质控。本项目工程验收采用尺寸、拓扑及距离统计。

## 6. 复现

在项目根目录打开 PowerShell。使用 [依赖列表](scripts/requirements.txt) 与 [几何生成脚本](scripts/build_model.py) 重新计算，再用 Blender 的后台接口生成工作文件。

```powershell
python3 -m pip install -r scripts/requirements.txt
python3 scripts/build_model.py "D:\MRI_data\subjects\lizhen-high"
& "E:\blender\blender.exe" --background --factory-startup --python scripts/build_blender.py
npm --prefix scripts ci
node scripts/build_site.mjs
```

完整验证见 [geometry.json](validation/geometry.json)。网页为了浏览器流畅使用了独立缩减后的预览网格，实际打印使用 `mesh` 文件夹中的 STL。

这份整脑打印母版的外廓为 152.46 × 164.22 × 148.68 mm，轴向切分位于 Surface RAS 的 Z=39.617 mm。左、右 pial 到打印表面的距离中位数分别为 0.079、0.085 mm，第 95 百分位分别为 1.685、2.175 mm。数值表征整个样本的几何变化，包含打印体合并后的接触区和半球内侧。

FreeSurfer 的皮层质控与坐标变换定义见 [Freeview 重建质控](https://freesurfer.net/fswiki/FsTutorial/OutputData_freeview) 和 [FreeSurfer 坐标系统](https://www.freesurfer.net/fswiki/CoordinateSystems)。
