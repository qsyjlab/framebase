# @framebase/element-plus-pro-components

## 1.2.0

### Minor Changes

- f66a9dc: 新增 `useCrudTable` 业务编排 hook：把查询条件（`params`）、行选中（`selectedKeys` / `selectedRows`）、列定义与增删改查动作收拢到一处，泛型沿 `TRecord` / `TQuery` / `TFormModel` 贯通。内置二次确认、成功提示、并发保护、删除末行自动回上一页、批量删除后清空选中；`tableProps` 可直接 `v-bind` 到 `<ProTable>`，业务侧无需再自行声明 `params` 与选中态。
- 098b5a1: 新增后台布局组件 `ProLayout`：内置 `side` / `top` / `topMix` / `sideMix` 四种导航模式，菜单、面包屑、标签栏、页脚、通知/全屏/主题/用户菜单与布局设置抽屉；布局状态由独立的 `ProLayoutStore` 管理（支持 `store` prop 在多个实例间共享，不使用库级全局单例），同时支持 `v-model:*` 受控用法。提供 `bindTheme` 主题变量绑定、`activeKey`/`activeTabKey` 等受控协议，以及 `logo`/`header`/`tabs`/`tabs-prefix`/`tabs-extra`/`menu-title`/`menu-extra`/`aside-menu`/`mobile-menu`/`footer`/`settings` 等细粒度插槽；布局用 flexbox 实现并明确内容区滚动归属。
- 9270714: 新增 `ProPageContainer` 页面容器；扩展 `useProForm` 的查询参数管理能力；为 `useProTable` 增加可直接消费的响应式状态，并保留 1.1.x getter 作为兼容 API；修复 `ProTable` 在 KeepAlive 页面重新激活后自适应高度无法恢复的问题；`ProTable` 勾选列与序号列默认 `fixed: 'left'`（可通过 `rowSelection.fixed` / `indexBorder.fixed` 显式覆盖）。

### Patch Changes

- 72af7be: 构建产物不再注入 Element Plus 的按需样式（`import 'element-plus/es/components/<name>/style/css'`）。此前 47 个产物文件带这类 CSS 副作用导入，会让 SSR 环境（Node 直接加载 ESM）抛 `ERR_UNKNOWN_FILE_EXTENSION: .css`，同时强制使用方接受 Element Plus 的组件样式、破坏自定义主题。升级后请自行引入 `element-plus/theme-chalk/index.css` 或按需样式。
- fba0c2a: 修复 `ProEmpty` 作为 `ProTable` / `ProList` 空状态时操作按钮被撑成瘦高方块的问题：`#empty` 的内容会被包进 `.el-table__empty-text`（`line-height: 60px`），按钮继承后高度异常。现给 `__action` 显式 `line-height: 1` 并改为 `inline-flex` 居中，`__extra` 增加 `align-items: center`。

## 1.1.3

### Patch Changes

- Bug 修复
  - **ProTable `checkable` 失效**：`rowSelection` prop 类型含 `Boolean` 且未写 `default`，未传时被 Vue 的 Boolean 转换规则解析为 `false` 而非 `undefined`，导致内部 `enabled` 判断中 `rowSelection !== false` 短路，仅传 `checkable` 时选中列永远不渲染。现通过 `withDefaults` 显式声明 `rowSelection: undefined` 修复（与 1.1.1 的 `loading` 修复同源）
- API 优化
  - **行选择入口统一**：`rowSelection` 类型由 `false | ProTableRowSelection` 拓宽为 `boolean | ProTableRowSelection`，`true` 即开启默认勾选列，对齐 `pagination` 的统一模式；优先级为 `rowSelection: false`（显式关闭）> `rowSelection: true / {...}` > `checkable`
  - `checkable` 标记 `@deprecated`（仍可用，下个大版本移除）
  - ProEditableTable 的 `tableProps` 透传补齐 `rowSelection`

## 1.1.2

### Patch Changes

- Bug 修复
  - **ProTable / ProList 省略号与展开行布局**：`.pro-table-cell` 由块级 div 改为 `inline-flex`，修复展开行按钮与单元格内容被迫分行、以及 ProField 包装后 `showOverflowTooltip` 不显示省略号的问题（新增 ellipsis 透传链并对编辑态切换回 block 占满列宽）
  - **ProTable 列设置拖拽指示线偏移**：列设置面板的 `<el-tree draggable>` 默认 `--el-tree-node-content-height: 26px`，但覆盖的 `__content height` 是 24px，导致拖拽线向上偏移「跑到上一行中间」。现把变量与内容高度统一为 24px
  - **ProCard 标题对齐 Ant Design 风格**：`headerBordered` 默认改为 `true`；`__header` 最小高度 52→56px、padding 10px 20px→0 24px；`__title` 字号 medium(14px)→16px、加 `line-height:1.4`；subtitle 字号 12px→14px、margin-top 3→4px；分隔线颜色 `lighter`→`light`；body padding 默认 20→24px；heading 改为 flex column 保证主副标题独立行
  - **ProForm 脏表单关闭确认替换原生 confirm**：`use-pro-form-container` 与 `use-pro-form-dirty-guard` 的脏表单关闭二次确认 fallback 由浏览器原生 `window.confirm` 改为 `ElMessageBox.confirm`，统一 Element Plus 视觉风格；新增 `src/shared/ep-confirm.ts` 用 dynamic import + 可替换 impl 避免 vitest 环境 element-plus CSS sideEffects 报错
  - **ProTableColumns / ProTableInstance 泛型默认值**：`ProTableColumns<TRecord = Record<string, unknown>>` / `ProTableInstance<TRecord = Record<string, unknown>>` 补齐默认泛型参数，直接声明类型不传泛型不再报错

## 1.1.1

### Patch Changes

- Bug 修复
  - 修复 ProTable / ProList 未传 `loading` 时内部请求 loading 失效的问题：Boolean prop 未传时被 Vue 解析为 `false`，导致 `props.loading ?? requestState.loading` 永远取到 `false`，请求期间不显示 `.el-loading-mask`。现通过 `withDefaults` 显式声明 `loading: undefined`（等价于 `loading: { type: Boolean, default: undefined }`），未传时内部请求 loading 正常生效，显式传入时仍可外部接管

## 1.1.0

### Minor Changes

- ProTable 移除内置 search 与 fullscreen，升级依赖与构建修复

  ### ProTable
  - 移除内置关键词搜索（`options.search`）与全屏（`options.fullscreen`）工具栏按钮
  - 移除 `ProTableKeywordSearch` 类型
  - `ProTableExpose` 移除 `fullScreen`、`setKeyword`、`getKeyword` 方法
  - `keyword-change` 事件移除
  - 工具栏现在只保留：刷新、密度、列设置
  - 如需搜索能力，可通过 `toolbar` 插槽自定义或使用 `ProLightFilter`

  ### 依赖升级
  - `element-plus` 升级至 2.14.4
  - `@element-plus/icons-vue` 升级至 2.3.2

  ### Bug 修复
  - 修复 Vite 8 下 `@vitejs/plugin-vue` 构建泛型组件 `defineProps<T>()` 时无法解析导入类型的问题
  - 修复 `useFormState` 的 `isDirty` 在字段值变更后不更新的问题（`toRaw` 绕过响应式追踪）

### Patch Changes

- Updated dependencies
  - @framebase/vue@0.2.1

## 1.0.0

### Minor Changes

- ## ProLightFilter（新增）

  新增轻量筛选组件 `ProLightFilter`：紧凑内联筛选条，字段类型复用 ProField valueType，支持四种边框风格（outlined/borderless/filled/underlined）与三档尺寸。

  - 即时型字段（select/cascader/date 等）选中即提交并自动关闭 popover，无 footer
  - 延迟型字段（text/number 等）维护临时值，popover 底部显示「清除/确认」footer，点确认才提交
  - `field.instant` 可显式覆盖默认提交行为
  - `#field` / `#field-{valueType}` / `#footer` 插槽支持自定义控件与底部按钮
  - `field.popoverWidth` 自定义 popover 宽度，默认按 valueType 推断
  - `collapsedCount` 控制默认显示字段数，超出收进「更多筛选」
  - `borderStyle` / `size` 控制视觉风格

  ## ProTable 工具栏图标
  - 刷新/密度/列设置三个工具栏按钮图标由 Element Plus 图标改为内联 SVG（照抄 Ant Design Icons），不再依赖 @element-plus/icons-vue
  - 列设置面板：拖拽柄 + 固定列首/列尾按钮同步改为内联 SVG
  - 行拖拽柄图标同步替换
  - 列头 tip 图标 cursor 由 `help` 改为 `pointer`

  ## 主题包（element-plus-theme）
  - 新增 `drawer.scss`：`--el-drawer-padding-primary` 默认对齐 dialog（`var(--el-dialog-padding-primary, 0px)`）
  - `select.scss`：`.el-select` 默认 `width: 100%`（分页器内 select 排除，保持 `width: auto`）
  - `table.scss`：表格外 border 圆角改为 `0`（直角）

  ## 工程化
  - 各包新增 `dev` watch 脚本（core/vue/pro-components 用 `vite build --watch`，theme 用 `sass --watch`），根 `dev` 脚本用 concurrently 并行启动 watch + playground
  - 修复 `tsconfig.json` 中 `ignoreDeprecations: "6.0"` 在 TS 5.x 下非法的问题

- 9bcd0bb: 新增 ProException（403/404/500 状态页）与 ProErrorBoundary（运行时错误边界，基于 onErrorCaptured，支持 fallback/resetKeys）。
  ProForm 增加 field 级 effects/watch DSL 与全局字典注册；ProConfigProvider 支持全局分页默认值；ProTable 修复 selection-change 重复触发与编辑态 cacheSelectedData 更新问题。
  路径工具与 composables 上提至 @framebase/core 与 @framebase/vue，Pro 组件改为 peer 依赖。
- 9bcd0bb: 新增 ProAsyncButton、ProConfirmButton、ProStatus 和 ProBadge，并让 ProField 的 status 类型复用统一状态渲染。

### Patch Changes

- Updated dependencies [dced245]
  - @framebase/vue@0.2.0

## 0.2.0

### Minor Changes

- 5c133b2: 补齐组件构建产物所需的 Element Plus 样式，并确保自动解析的组件统一使用同一个 Element Plus 运行时入口。

  修复表单容器组件中的模板 ref 绑定冲突和模型递归更新问题。

  仅当表单字段本身超过配置的折叠行数时显示展开和收起操作。

  确保 Element Plus 组件样式异步加载后不会覆盖 Framebase 主题令牌。

  新增偏 Ant Design 风格的 Element Plus 表格主题，支持亮色、暗色语义令牌和多档密度间距。

  调整 Playground，使其直接消费组件包和主题包的构建产物，无需全局安装 Element Plus 或引入完整样式。

  新增 `ProFormSchema` 数组类型；表单展开操作默认仅在 inline 模式下显示并支持独立控制；统一提交区域的按钮间距。

  移除重复的 `ProTableSearch`、`ProTableWithSearch` 和 `ProQueryFilter` 公共 API，统一使用 `ProForm` 与 `ProTable` 直接组合。

  支持使用完整的 Element Plus 主色色阶覆盖主题，并恢复表格表头的原始样式。

## 0.1.1

### Patch Changes

- 5d1cea8: Import Element Plus components and their styles during the package build so consumers do not need to register Element Plus globally.
