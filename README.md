# GoView HEL 远程视图

这是由 GoView 开源版适配的第三方 HEL 插件产物，不是 GoView 官方发布。源码在私人主仓维护，本仓库只托管可公开的构建产物与许可说明。

- 插件清单：https://melt-js.github.io/plugin-coolma-hel-vue3-view-goview/hel-meta.json
- 视图清单：https://melt-js.github.io/plugin-coolma-hel-vue3-view-goview/view.json
- 在 Coolma 中导入：设置 → 外观 → 远程视图 → 从 URL 导入，粘贴插件清单地址。
- 一键预填导入：`coolma://remote-view/import?metaUrl=https%3A%2F%2Fmelt-js.github.io%2Fplugin-coolma-hel-vue3-view-goview%2Fhel-meta.json`

本产物由宿主提供 Vue 3，不提供独立网页入口。根地址没有演示页面是预期行为；验收依据是插件清单及其 JS、CSS、view.json 能正确获取与挂载。

示例数据使用内置 mock；画布配置存当前浏览器本地，演示登录不构成服务端鉴权。没有内置后端账号、云服务密钥或真实业务数据。用户自行配置的接口、地图 key 与导入数据由用户管理，静态托管不会为它们提供访问控制。

上游：https://github.com/dromara/go-view ，MIT。保留 GoView、依赖包及素材作者的权利与署名。修改包括 HEL 容器/路由适配、静态 mock、保留地图版权标志、以本地插值替代 GSAP，并使用保留 Apache-2.0 许可的 Unicons v4.0.0 图标快照。

许可边界、素材来源与外部示例资源见 `THIRD-PARTY-NOTICES.md`；实际打包依赖及每项许可证据见 `licenses/bundled-dependencies.json`。MIT 声明只覆盖对应代码，不会把其他许可证或商标改成 MIT；许可索引是工程核对记录，不是所有素材权属的法律保证。
