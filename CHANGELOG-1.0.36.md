# Canvas Viewer 1.0.36（greatooo fork）

发布日期：2026-12-29

## 本次变更：一边编辑一边保存 + Esc 仅退出编辑模式

侧边栏选中白板节点进入编辑状态后，输入内容会边编辑边保存；按 Esc 仅退出编辑模式，**不清空、不回滚**刚刚输入的内容。

### 根因
- 文本节点 `displayTextNode` 的 `keyHandler` 中 Esc 走 `exitEdit(false)`：不调用 `syncToCanvas`，且用旧 `node.text` 重渲染预览，导致刚输入的内容被清空；文档节点 `renderFileContent` 的 `exitFileEdit(false)` 同类。
- 编辑中 `input` 事件原本只做高度自适应，无实时保存。

### 补丁明细（10 处精确补丁，manifest 版本号同步升至 1.0.36）
1. 文本节点 `displayTextNode`：
   - `syncToCanvas(text, pushExternal = true)`：实时保存只写 Canvas 节点，不额外频繁写外部编辑文件；退出编辑时照常推外部文件。
   - 新增 `inlineSaveTimer`：`input` 120ms 防抖调用 `syncToCanvas(editorEl.value, false)`，`compositionend` 立即保存（IME 友好）。
   - `exitEdit` 先清理 `inlineSaveTimer`，避免退出后残余计时器写旧内容。
   - `keyHandler` 的 `Escape`：`exitEdit(false)` → `exitEdit(true)`，并补 `stopPropagation()`；Esc 仅退出编辑模式、立即保存并以新内容重渲染预览。
2. 文档节点 `renderFileContent`：
   - 新增 `fileInlineSaveTimer`：`input` 120ms 防抖写 `vault.modify`（带「已退出编辑则不写」守卫，杜绝与 `exitFileEdit` 的异步竞态），`compositionend` 立即保存。
   - `exitFileEdit` 先清理计时器；`Escape`：`exitFileEdit(false)` → `exitFileEdit(true)` + `stopPropagation()`。

## 验证
- `node --check main.js` 通过；`manifest.json` / `versions.json` JSON 解析通过。
- 回归 harness `test_cv_esc_save.cjs`：17/17 断言全过（覆盖文本/文档两类节点实时保存、Esc 立即保存并仅退出编辑、预览保留新内容）；用 1.0.35 旧版 `main.js` 跑同一 harness 在「实时保存」即失败，确认能捕获原 bug。
- `main.js` 91,791 B，sha256 `1caa0303d992b9a34490b161a387a693fa75293d7cc9b13bc691e0479470ba1a`；三资产 sha256 见 `sha256.txt`，Release 上传后按 `browser_download_url` 逐字节复算。

## 继承的改造（1.0.31–1.0.35）

| 版本 | 改造点 |
|---|---|
| 1.0.31 | `window` 捕获阶段快捷键桥 |
| 1.0.32 | `handlePreviewLinkClick` 先于 `enterEdit`，内链 `newLeaf=true` |
| 1.0.33 | `isEditableNode` 可编辑节点判定 |
| 1.0.34 | `buildPlainSourceMap` + `_caretScan` 源码行映射与光标扫描 |
| 1.0.35 | fork 首个 Release（`453556811`），把 1.0.34 产物仓库化发布 |

## 升级/回退
- 升级：BRAT 添加 `greatooo/obsidian-canvas-viewer`，安装 `1.0.36`。
- 回退：BRAT 切回 `1.0.35` Release（无本补丁），或移除本插件。
