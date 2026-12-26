# taplusbridge

传送门 4.1.3 / 40013、5.1.5 / 50015 的 libxposed API 102 模块。本版 **0.16.2 / 114**。

[下载最新版](https://github.com/Xposed-Modules-Repo/io.github.yudigaga.taplusbridge/releases/latest) · [使用指南](https://github.com/yudigaga/TaplusBridge/blob/main/docs/usage.md) · [本次更新](https://github.com/yudigaga/TaplusBridge/blob/main/docs/release-notes-0.16.2-release.md)

0.15.71 和同签名的 0.16.2-test（113）可直接覆盖安装。更新后请重启手机，并在「概览 → 运行与授权」核对系统配置同步状态。从旧签名版本（如 0.15.53）升级前，请先在「规则 → 规则管理 → 导出手动规则」备份自定义规则，并记录需要恢复的其他设置。卸载旧版后安装新版，再重新启用 LSPosed 作用域、完成授权并重启。旧版导出的规则文件只包含手动规则。

## 功能

- 按域名、网址或 magnet / ed2k 协议规则交给目标应用，支持 Root / Shizuku 解冻目标。
- 支持系统分享接收文本链接、追踪参数清理、分应用识别策略及规则和设置的本地管理。
- 长按识别、截图兜底、补充取链与四方向拖动；拖动后的动作复用本轮内容和有效链接。
- 识别结果卡片支持系统小窗打开，可互换单击／长按手势，并设置初始大小和位置。
- Google Lens 同图会话识图、独立浏览器设置、本机翻译应用或 AI 替换翻译。
- 剪贴板链接入口、下载链接多选分组及分享；应用名单与识别通道可单独配置。
- 模块按需运行，支持隐藏桌面图标；隐藏后从 LSPosed 模块设置进入并恢复。

## 安装

1. 安装 Release APK，在 LSPosed 启用模块，勾选「传送门／内容扩展」和「系统框架」。
2. 重启手机，打开模块，确认「系统已确认配置」。
3. 在「应用」页配置生效名单，在「规则」页设置目标应用与链接规则，再按需开启识别通道与拖动操作。

使用来源原生选字工具条的浏览器／APP 翻译接管时，还需在 LSPosed 额外勾选对应来源应用，并结束、重启该应用。它不是所有来源页面的通用接管：APP 翻译目前仅覆盖符合条件的原生 TextView 浮动选区。模块识别与来源菜单协调仍只需前述两个基础作用域。

覆盖安装后也应重启并确认配置。Google Lens 需要可访问 Google 的网络。实际可取内容由来源应用提供，无法保证还原全部隐藏链接；设备上的 Hook、ROM 菜单交接和真实服务仍需验收。

## 本次更新

- 支持通过系统分享接收纯文本，识别网页、磁力和电驴链接；改进正文、评论、卡片及页面结构中的链接识别，并提供可配置的追踪参数清理。
- 规则页的应用卡片可一次删除该目标的全部手动规则，确认前显示条数，在线规则和应用开关保留；导入手动规则可预览新增、重复和冲突项。
- 新增分应用 OCR、补点和两段延迟设置，以及快速、标准和自定义计时。规则管理支持本地备份及恢复，备份不含翻译接口地址与密钥、解冻授权、在线缓存或诊断记录。
- 优化多链接预览和拖动绘制，同一次有效会话内旋转或调整分屏可保留分组和勾选；最近一次识别诊断显示通道、耗时、链接数量和结果，不保存正文、图片、坐标或完整网址。

补点可能在松手后点击原位置，请仅对确定会打开链接的内容使用。

正式版归档包含 2,124 项 Android 本地测试和 73 项 Python 检查通过，Release lint 为 0 错误、33 条警告；两版宿主静态检查、R8、APK v2 签名及 16 KiB 对齐通过。实际宿主、ROM 窗口与触摸交接、Root／Shizuku 和第三方应用接收结果仍待设备验证。[本版更新说明](https://github.com/yudigaga/TaplusBridge/blob/main/docs/release-notes-0.16.2-release.md)

## 项目文档

- [源码与文档索引](https://github.com/yudigaga/TaplusBridge/blob/main/docs/README.md)
- [问题反馈](https://github.com/yudigaga/TaplusBridge/issues)

## 赞助

如果喜欢这个项目，欢迎请我喝杯咖啡 ☕

<a href="https://raw.githubusercontent.com/Xposed-Modules-Repo/io.github.yudigaga.taplusbridge/main/docs/assets/wechat-sponsor.png">
  <img src="https://raw.githubusercontent.com/Xposed-Modules-Repo/io.github.yudigaga.taplusbridge/main/docs/assets/wechat-sponsor.png" alt="微信赞赏码" width="360" />
</a>
