## 本次升级（v0.6.10 → v0.6.15）

包含 5 个版本的改动；每项附对应 Git 提交。源码链接需要源码仓库访问权限。

[完整代码差异](https://github.com/blingbling2333/TabExtend/compare/bcb57f77987032bf23000d932bfed1609937a114...1b1236a7d42e34b83b8a2a26d7296702dcaa4fdb)

### v0.6.11

为已在浏览器中打开的书签条目增加极细左侧竖条标识，点击可直接切回对应标签页，按住 Cmd/Ctrl 点击则新开相同标签。

- 在看板分组、侧边栏常用链接、收起侧栏快捷图标、智能分组与全局搜索结果中，用适配所有 8 套配色皮肤与明/暗模式的 2.5px 左侧极细竖条克制标出已打开条目，并在悬停提示气泡中附轻量快捷说明。
- 单击已打开条目直接激活目标标签页并聚焦所在窗口（优先当前窗口与固定标签页）；按住 ⌘（macOS）或 Ctrl（Windows/Linux）点击则强制新开一个相同标签页。

[Git 4d01d10](https://github.com/blingbling2333/TabExtend/commit/4d01d10f72c65554315669e65eaffaf2c949d283)

![已打开书签条目的主题自适应左侧极细竖条标识与悬停切换提示](https://github.com/blingbling2333/Open-TabExtend/releases/download/v0.6.15/v0.6.11-open-item-indicator.webp)

### v0.6.12

精简已打开书签条目的悬停提示文案，去掉冗余的「点击切换」字样。

- 将已打开书签条目的悬停提示缩短为「已打开 · ⌘+点击新开」（英文：Open · ⌘+Click for new tab），多开时显示「已打开 N 个 · ⌘+点击新开」，更简洁清爽。

[Git 442414c](https://github.com/blingbling2333/TabExtend/commit/442414c89b08a414c33a48cfb4f125ad2662f649)

### v0.6.13

扩展工具栏弹窗保存网页时支持行内编辑标题，无需保存后再进入看板修改。

- 在扩展弹窗顶部网页信息区支持点击标题行内编辑（带轻提示编辑图标），支持 Enter 确认、Esc 取消、留空自动回退原网页标题。
- 编辑标题后可直接点击目标分组或「新建分组」立即按修改后的标题保存，不触发顶部高度跳动。

[Git ec73a38](https://github.com/blingbling2333/TabExtend/commit/ec73a38dd6667667f23ddd6b8853c56722f6994c)

![扩展弹窗保存网页时支持行内编辑页面标题的界面](https://github.com/blingbling2333/Open-TabExtend/releases/download/v0.6.15/v0.6.13-popup-editable-title.webp)

### v0.6.14

工具栏入口支持快捷切入「打开的标签页」，并可在设置中切换工具栏图标左键直达整理页。

- 在扩展保存弹窗右上角新增紧凑的「打开的标签页」快捷胶囊按钮（同步展示当前网页标签数量及与图标角标一致的状态色点），即使在不可保存的系统页也可一键直达。
- 在「设置 → 通用」新增「工具栏图标点击」配置（保存当前网页 / 打开的标签页），切到后者后单击工具栏图标即可直达整理界面；同时在扩展图标右键菜单保留「打开的标签页」与「保存到 TabExtend」双向入口。
- 直达「打开的标签页」时会智能复用现有页面：若已有 TabExtend 标签页停留在整理态则直接切换聚焦，若停留在看板则就地展开整理抽屉，无现成页时才新建标签页。

[Git 29a53f7](https://github.com/blingbling2333/TabExtend/commit/29a53f73976f7a38063353a01e7b5dd5b516ae5c)

![扩展弹窗右上角新增的打开标签页快捷胶囊按钮，展示当前打开标签数量与状态色点](https://github.com/blingbling2333/Open-TabExtend/releases/download/v0.6.15/v0.6.14-toolbar-open-tabs-entry.webp)

### v0.6.15

工具栏图标默认左键直达「打开的标签页」，右键「保存到 TabExtend」改为直接弹出原生扩展下拉弹窗，并加固右键菜单与标签页复用逻辑。

- 将「工具栏图标点击」默认动作调整为「打开的标签页」并移除 manifest 固定 default_popup，开箱即可左键一键切换或展开打开的标签页（仍可在设置中切回弹出保存弹窗）。
- 工具栏图标右键菜单将与左键互补的入口置顶（默认首位为「保存到 TabExtend」），点击后优先通过 chrome.action.openPopup 直接拉起原生扩展下拉弹窗并在弹出后立即恢复左键直达模式，旧版环境自动回退到紧凑小窗。
- 串行化右键菜单重建并捕获 lastError，避免扩展重载时菜单并发竞态；同时为 chrome://newtab/ 覆盖页补充按 tabId 定向的 runtime 消息探测，避免误重载已打开的 TabExtend 标签页。

[Git 1b1236a](https://github.com/blingbling2333/TabExtend/commit/1b1236a7d42e34b83b8a2a26d7296702dcaa4fdb)
