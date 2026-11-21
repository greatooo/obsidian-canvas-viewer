# Canvas Viewer 1.0.35（greatooo fork 首个 Release）

发布日期：2026-11-21

## 本次变更

- 从 `3mptywhite/obsidian-canvas-viewer` fork 出 `greatooo/obsidian-canvas-viewer`。
- 把本机已部署的 1.0.34 构建产物（`main.js` 89,604 B、`styles.css` 12,518 B）作为发布文件，加入仓库根目录。
- `manifest.json` 版本由 `1.0.34` 提升为 `1.0.35`，`authorUrl` 指向 fork 仓库。
- 新增根目录 `versions.json`（`1.0.35 -> 1.5.8`）、`sha256.txt` 与本 changelog。
- **无新增代码改动**：版本号提升用于与上游 `1.0.2` Release 区分。

## 继承的改造

| 版本 | 改造点 | 产物特征码 |
|---|---|---|
| 1.0.31 | `window` 捕获阶段快捷键桥 | 历史记录 |
| 1.0.32 | `handlePreviewLinkClick` 先于 `enterEdit`，内链 `newLeaf=true` | `handlePreviewLinkClick` ×3 |
| 1.0.33 | `isEditableNode` 可编辑节点判定 | `isEditableNode` ×4 |
| 1.0.34 | `buildPlainSourceMap` + `_caretScan` 源码行映射/光标扫描 | `buildPlainSourceMap` ×2、`_caretScan` ×2 |

## 静态核验（发布前）

- `node --check main.js` 通过；`manifest.json` / `versions.json` JSON 解析通过。
- `main.js` 含上述 1.0.32–1.0.34 特征码；无 `1.0.30` 回退产物混入。
- 三资产 sha256 见根目录 `sha256.txt`，Release 上传后按 `browser_download_url` 逐字节复算。

## 升级/回退

- 升级：BRAT 添加 `greatooo/obsidian-canvas-viewer`，安装 `1.0.35`。
- 回退：BRAT 切回上游 `3mptywhite/obsidian-canvas-viewer` 的 `1.0.2`，或移除本插件。
