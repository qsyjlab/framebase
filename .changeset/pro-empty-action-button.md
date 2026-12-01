---
'@framebase/element-plus-pro-components': patch
---

修复 `ProEmpty` 作为 `ProTable` / `ProList` 空状态时操作按钮被撑成瘦高方块的问题：`#empty` 的内容会被包进 `.el-table__empty-text`（`line-height: 60px`），按钮继承后高度异常。现给 `__action` 显式 `line-height: 1` 并改为 `inline-flex` 居中，`__extra` 增加 `align-items: center`。
