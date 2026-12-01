---
'@framebase/element-plus-pro-components': minor
---

新增后台布局组件 `ProLayout`：内置 `side` / `top` / `topMix` / `sideMix` 四种导航模式，菜单、面包屑、标签栏、页脚、通知/全屏/主题/用户菜单与布局设置抽屉；布局状态由独立的 `ProLayoutStore` 管理（支持 `store` prop 在多个实例间共享，不使用库级全局单例），同时支持 `v-model:*` 受控用法。提供 `bindTheme` 主题变量绑定、`activeKey`/`activeTabKey` 等受控协议，以及 `logo`/`header`/`tabs`/`tabs-prefix`/`tabs-extra`/`menu-title`/`menu-extra`/`aside-menu`/`mobile-menu`/`footer`/`settings` 等细粒度插槽；布局用 flexbox 实现并明确内容区滚动归属。
