# e3d · 汕头大学东海岸校区 3D 校园与 E 栋导航

在线访问：**https://luhuhu-lubaozi23.github.io/e3d/**

这是汕头大学东海岸校区 3D 校园总览与 E 栋教学楼 2.5D 室内导航的整合版本。

## 功能

- 浅蓝色 3D 封面：提供「进入 3D 总览」和「直达 E 栋教学楼导航」两个入口。
- 3D 校园总览：光照时段切换、地点搜索、全部地点列表、建筑信息面板、视角控制。
- E 栋 1F–8F 室内导航：教室/卫生间/电梯/楼梯/开水房搜索、起终点选择、跨楼层路线规划、路线演示、中英文切换。
- 首屏与导航双重优化：E 栋导航的 WebGL 资源走 jsDelivr（Gcore / TestingCF）CDN，失败时自动回退 GitHub Pages；从封面显示阶段就在屏幕外预热并完成首次地图渲染，点击进入可直接看到导航。
- 离线单文件版：`offline.html` 已内嵌全部导航资源，下载后双击即可离线运行。
- 响应式布局：适配桌面浏览器与手机竖屏。

## 使用

1. 打开在线地址，可点击封面按钮进入 3D 总览，或直接点击 **「直达 E 栋教学楼导航」**。
2. 点击信息卡中的 **「打开 E 栋教室导航」**。
3. 在导航中搜索教室或点击地图设置起点和终点。
4. 顶部「← 返回」或按 Esc 返回 3D 校园。

## 文件

- `index.html`：在线版首页，按需加载 `e-navi/` 中的导航资源。
- `offline.html`：完全离线的单文件版本，内嵌 3D 校园与全部 E 栋导航资源。
- `e-navi/`：Navi E 的 WebGL 构建资源。
- `Navi-E-LICENSE.txt`：Navi E 项目的 MIT 许可证。

## 来源与致谢

- Navi E 室内导航：[zxtbjp258/STU-Building-E-Navigation](https://github.com/zxtbjp258/STU-Building-E-Navigation)
- 3D 校园总览：基于用户提供的《汕头大学东海岸校区 3D 校园》HTML 修改整合。

Navi E 使用 MIT License，许可证已随仓库附带。




