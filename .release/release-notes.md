## 本次升级（v0.6.5 → v0.6.10）

包含 5 个版本的改动；每项附对应 Git 提交。源码链接需要源码仓库访问权限。

[完整代码差异](https://github.com/blingbling2333/TabExtend/compare/2d727e25503df8894049dd471565b92cf2d24414...bcb57f77987032bf23000d932bfed1609937a114)

### v0.6.6

将底部「Open Browser Tabs」拉手栏的 3 枚站点图标改为波浪跃动气泡错落样式，并在悬停时轻柔展开。

- 为拉手栏站点图标卡片采用 9px 柔和圆角、与底栏同色的细描边切割以及上—下—上交替高低错落与轻微倾角，同时为内层方形网站图标补充圆角避免露角。
- 兼容仅打开 1 个或 2 个站点时的回退排布（单个图标保持端正不倾斜），并在鼠标悬停底栏时提供弹性微展开动效（遵循系统减少动态偏好）。

[Git 4bed238](https://github.com/blingbling2333/TabExtend/commit/4bed2389adc0377f5a7f407315ded63c8949cbb4)

![底部 Open Browser Tabs 拉手栏波浪跃动气泡样式站点图标效果](https://github.com/blingbling2333/Open-TabExtend/releases/download/v0.6.10/v0.6.6-drawer-wave-site-icons.webp)

### v0.6.7

打开「打开的标签页」整理抽屉后，在顶部保留当前所属分类的底部指示条与轻高亮状态，明确当前所在的底层分类与保存目标。

- 展开标签页整理器时不再完全隐藏分类指示块，改为保留柔和底色（14% 透明度）、清晰文字与底部 2px 主题色指示条，清晰标识当前所在分类。
- 保留该分类按钮在整理态下的悬停反馈，方便一键点回原分类看板。

[Git e90f22e](https://github.com/blingbling2333/TabExtend/commit/e90f22e54a453a819905c9d409c1c01f58c646b9)

![打开标签页整理器后顶部当前分类仍保留底部指示条与柔和选中的效果](https://github.com/blingbling2333/Open-TabExtend/releases/download/v0.6.10/v0.6.7-organizer-active-category.webp)

### v0.6.8

优化底部「打开的标签页」抽屉靠近上浮规则：悬停条目、打开三点菜单或条目聚焦时不再误触遮挡，失焦移开后自动恢复并扩大底部感应区域。

- 悬停在链接/笔记/待办条目、添加区、分组头部按钮或底部条目聚焦期间阻止抽屉靠近上浮（已上浮时平滑收回），避免遮挡底部链接与三点菜单操作。
- 点击链接或分组的三点菜单、选中/编辑文字条目或重命名分组时立即禁用抽屉上浮，关闭菜单并失去焦点后恢复上浮。
- 将底部上浮感应区域从 132px 扩大至 200px，自动展开停留带从 18px 扩大至 28px，在空白区域或直接触碰底栏边缘时更易触发。

[Git ecc68d0](https://github.com/blingbling2333/TabExtend/commit/ecc68d07b8457711099d7edfdb16361234df5b05)

### v0.6.9

将底部「打开的标签页」抽屉的上浮与收回改为临界阻尼弹簧缓动，并增加离开条目的防抖缓冲，避免悬停/移开时突兀跳动。

- 用帧率无关的解析式临界阻尼弹簧替换固定每帧比例插值（兼容 60Hz/120Hz 高刷屏），起始零突变加速、收尾柔和减速，并优化内容淡入曲线。
- 从链接条目移出到空白区时增加 85ms 防抖缓冲，在条目或分组缝隙间滑过不再抖动误浮；打开三点菜单时也由硬切隐藏改为平滑收回。

[Git c664e45](https://github.com/blingbling2333/TabExtend/commit/c664e45914124de77aac1014babc39a28061bdf9)

### v0.6.10

设置中新增底部抽屉浮动感知区域滑动条，拖动时实时以蓝色区域高亮提示触发范围。

- 在「设置 → 通用」中新增「底部抽屉感知区域」滑动条（40px–360px，默认 200px），配置会持久保存并跨标签页同步生效。
- 拖动或通过键盘调节滑动条期间，页面底部会实时浮现半透明蓝色感知区域及当前像素提示，直观标注鼠标进入后将触发底部抽屉上浮的范围，松开后平滑淡出。

[Git bcb57f7](https://github.com/blingbling2333/TabExtend/commit/bcb57f77987032bf23000d932bfed1609937a114)

![拖动底部抽屉感知区域滑动条时实时展示的蓝色触发范围提示](https://github.com/blingbling2333/Open-TabExtend/releases/download/v0.6.10/v0.6.10-drawer-proximity-slider.webp)
