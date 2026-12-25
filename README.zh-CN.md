# VoxelMo · 用照片做一个 3D 模型

[English](README.md) · **简体中文**

[VoxelMo](https://voxelmo.com/zh/?utm_source=github.com&utm_medium=referral&utm_campaign=voxelmo_guide) 是一款在浏览器里使用的 3D 工作台。你可以用一句话描述物件，上传照片，也可以打开从 Claude 3D Builds 导出的 STL，旋转查看模型、核对尺寸、修补缝隙，再导出给切片软件或 3D 查看器。

| 火箭正视图 | 用照片重新设计配色 | 保留原形调整高度 |
|:---:|:---:|:---:|
| ![橙色尾翼的 Orbit](https://voxelmo.com/examples/orbit-front.png) | ![粉色主体和绿色尾翼](https://voxelmo.com/examples/orbit-color.png) | ![四英寸高的灰色火箭](https://voxelmo.com/examples/orbit-4in.png) |
| [原始 STL](https://voxelmo.com/examples/orbit.stl) | [彩色 GLB](examples/orbit-color.glb) | [四英寸 GLB](https://voxelmo.com/examples/orbit-4in.glb) |

## 你想怎么改这枚火箭？

**只想改尺寸。** 选择「导入并编辑 STL」，打开原文件，输入 `高度改为 4 英寸`，点击「应用」。火箭从 100 毫米长高到 101.6 毫米，肉眼几乎看不出区别。导出后放进切片软件，就能核对这 1.6 毫米的变化。

**想试试新造型。** 保存[正视图](https://voxelmo.com/examples/orbit-front.png)，进入图片生成模式，选择单图，试试这句话。

> 把火箭主体改成粉色，尾翼改成绿色，加一扇蓝色圆舷窗。

对比一下火箭尖端和尾翼上方的圆环。配色变了，轮廓也跟着变了。如果要装回原来的底座，最好保留原始网格来调整尺寸。

**手头只有照片。** 多拍一张侧面照，模型就会更像实物吗？[对比两份模型的深度和轮廓](examples/README.zh-CN.md)。

## 从一句话开始

> 做一个放在窗下的矮木书架，有两层搁板，宽 48 英寸，高 28 英寸。

打开[书架模型](examples/bookcase.glb)，你会发现这句话漏了一个尺寸。示例里书架深 12 英寸。如果要放进自家窗下，先量量能留出多少空间，再把深度写进去。

## 导出前看两处

- **准备打印** — Orbit 有 13 个封闭网壳。在切片预览里看看尾翼和主体相接的位置。把所有部分合并，可能会封住想保留的开口。[打印指南](https://voxelmo.com/zh/claude-3d-builds-3d-printing/)
- **分享彩色模型** — 选 GLB 可以保留颜色和纹理。STL 只记录形状，直接转成 GLB 也找不回原来的颜色。[文件格式指南](https://voxelmo.com/zh/claude-3d-builds-file-formats/)

[打开 VoxelMo](https://voxelmo.com/zh/?utm_source=github.com&utm_medium=referral&utm_campaign=voxelmo_guide) · [模型实测](https://voxelmo.com/zh/3d-model-benchmarks/) · [示例署名](examples/README.zh-CN.md)
