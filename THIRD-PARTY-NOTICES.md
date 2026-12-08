# Third-Party Notices

Package: `@melt-js/plugin-coolma-hel-vue3-view-goview`
License: `MIT`
Copyright: Copyright (c) 2026 Melt JS contributors

This file records source provenance and upstream copyright notices. It does
not grant any license beyond the license declared by this package and the
upstream licenses listed below.

## Upstream

### 1. dromara/go-view

- Repository: https://github.com/dromara/go-view
- License: MIT
- Copyright: Copyright (c) 2021-present GoView
- Use: 数据可视化大屏模板与组件

## License Scope

本包的 GoView 代码及本地集成声明为 MIT；依赖、图标和其他素材各自保留原许可、版权与商标，不因打包而改成 MIT。

2026-12-08 已核对 GoView 上游提交 `7d88704d9c18fa8c11459fbf7a8b2fca5c4baea8` 的 LICENSE，与本包保留的 MIT 原文一致。这是当前上游许可校验点，不表示已逐字核验本地标称 1.3.2 的全部素材来源。原文和来源索引保存在 `licenses/`。

## 实际构建依赖

`prepare:pages` 使用 Rollup 输出的有效模块清单生成 `licenses/bundled-dependencies.json`，仅列浏览器 IIFE 实际包含的包；构建工具、未打入的原生模块和由宿主提供的 Vue 不算插件内置依赖。

每项记录明确区分 npm 包内原文（npm-package）、上游补充原文（upstream-supplement）和仅包元数据声明（metadata-declaration-only）。没有独立 LICENSE 的 npm 包保留名称、版本、原始 author/repository/license 声明及标准许可条款，不编造上游版权年份，也不把这类记录说成已取得原文。未知或未经审核的许可会阻止准备公开目录。

GSAP 3.13.0 的专用许可有可视化动画工具使用限制。本插件原来只用其完成地球缩放入场，现已用渲染循环插值替代，公开 bundle 不再包含 GSAP。

## 图标与素材

- Unicons Monochrome：Iconscout，改用 Apache-2.0 的 v4.0.0 快照（提交 `433d5b7139517ca22f80890133c2166c03a3138f`）。SVG 转换和逐文件 SHA 保存在 `licenses/unicons-provenance.json`。Iconify 的 uim v4.2.0 元数据标为 Apache，但上游该标签实际为 IconScout Simple License；因此不分发这份许可不一致的数据。
- Material Line Icons（line-md）：Vjacheslav Trushkin，MIT，保留上游许可。
- Weather Icons（wi）：Erik Flowers；原始设计 Lukas Bischoff，SIL OFL 1.1。
- Carbon 图标：IBM / Carbon contributors，Apache-2.0；Ionicons：Ionic，MIT。Vue 包装层另保留各 npm 包声明。
- 本地图片、纹理、GeoJSON 和示例截图随 GoView 上游源码迁入，未声称另有独立授权。地图、标识及人物形象等权利不会被代码 MIT 声明扩大；地图显示保留服务商的标志和版权。
- 轮播示例引用 Naive UI 的远程示例照片，mock 图片引用 RoboHash，提示代码示例引用上游头像。它们不作为本包自有素材重新授权，外部资源的可用性及条款由各来源决定。

## 公开产物范围

GitHub Pages 独立库只收录 HEL 的 JS、CSS、view.json、hel-meta.json、README、许可证和 `.nojekyll`。不包含私人主仓历史、源码目录、测试、环境文件、source map 或带本机路径的内部模块清单。内置示例登录与 mock 数据不构成真正鉴权；真实服务凭据和私有数据不得写入静态产物。

这些说明记录可核查的来源及工程审计边界，不承诺所有第三方素材已经获得完整的独立权属证明。
