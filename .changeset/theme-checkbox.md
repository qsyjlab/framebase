---
'@framebase/element-plus-theme': patch
---

修正勾选框「趋近正圆」的视觉问题：`.el-checkbox` 的尺寸与圆角改为独立覆盖（18px + 3px 圆角），并使用 `html` 前缀提升特异性，避免被按需注入的 Element Plus 样式覆盖；勾选符号只调整宽高，保留 Element Plus 的居中定位。
