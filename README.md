# taplusbridge

传送门 4.1.3 / 40013、5.1.5 / 50015 的 libxposed API 102 模块。本版 **0.18.0 / 117**。

[下载最新版](https://github.com/Xposed-Modules-Repo/io.github.yudigaga.taplusbridge/releases/latest) · [使用指南](https://github.com/yudigaga/TaplusBridge/blob/main/docs/usage.md) · [本次更新](https://github.com/yudigaga/TaplusBridge/blob/main/docs/release-notes-0.18.0-release.md)

同签名的 0.16.2（114）、0.17.0-test（115）及 0.18.0-test（116）可直接覆盖安装。更新后请重启手机，并在「概览 → 运行与授权」核对系统配置同步状态。从旧签名版本（如 0.15.53）升级前，请先在「规则 → 规则管理 → 导出手动规则」备份自定义规则，并记录需要恢复的其他设置。卸载旧版后安装新版，再重新启用 LSPosed 作用域、完成授权并重启。旧版导出的规则文件只包含手动规则。

## 功能

- 按域名、网址或 magnet / ed2k 协议规则交给目标应用，支持 Root / Shizuku 解冻目标。
- 支持系统分享接收文本或单张图片，提供图片框选、本地文字与图码识别、链接清理、分应用策略及本地设置管理。
- 长按识别、截图兜底、补充取链与四方向拖动；拖动后的动作复用本轮内容和有效链接。
- 识别结果卡片支持系统小窗打开，可互换单击／长按手势，并设置初始大小和位置。
- Google Lens 同图会话识图、独立浏览器设置、本机翻译应用或 AI 替换翻译。
- 剪贴板链接入口、下载链接多选分组及分享；应用名单与识别通道可单独配置。
- 模块按需运行，支持隐藏桌面图标；隐藏后从 LSPosed 模块设置进入并恢复。

## 安装

1. 安装 Release APK，在 LSPosed 启用模块，勾选「传送门／内容扩展」和「系统框架」。
2. 重启手机，打开模块，确认「系统已确认配置」。
3. 在「应用」页配置生效名单，在「规则」页设置目标应用与链接规则，再按需开启识别通道与拖动操作。

普通宿主识别、截图、补点、方向拖动及来源菜单协调使用前述两个基础作用域。精确触点、来源原生选字菜单或标准 WebView 命中增强，还需在 LSPosed 勾选对应来源应用，在模块中允许该来源，并结束后重新启动应用。文字菜单适用于非编辑、非密码、非安全窗口的标准 TextView 浮动工具条；页面脚本、自绘界面及自定义选区可能无法覆盖，来源翻译替换仅支持本机翻译应用模式。

覆盖安装后也应重启并确认配置。Google Lens 需要可访问 Google 的网络。实际可取内容由来源应用提供，无法保证还原全部隐藏链接；设备上的 Hook、ROM 菜单交接和真实服务仍需验收。

## 本次更新

- 多链接文字优先采用实际按到的地址，分别检查信息流、楼中楼、引用、滚动与浮层的命中区域；支持标准 WebView 链接和图片操作，以及原生文字菜单的「识别选区」。
- 从「规则 → 内容与链接测试台 → 框选图片」选图，或分享单张图片到「图片识别」，可框选、平移、缩放、复制和分享选区。本地识别文字、二维码和条形码，内置中英文模型；翻译或上传选区图片到 Google Lens 前会请求确认。
- 识别常见网盘分享格式，并按相邻内容关联提取码、解压密码及文件信息；内容工具支持电话、邮箱、日程等常见内容，以及 Markdown 和明确的 Base64 网址。
- 相同地址合并显示来源，对符合格式的断行网址、磁力和电驴链接提供需核对的恢复候选。可对照原文与清理结果、分享纯净链接、设置域名例外和导入导出清理规则；联网解析短链接需主动确认。
- 多链接最多纳入 256 条，115 按条数和文本大小分批，每批由用户确认。分应用策略可单独指定方向动作，测试台提供 240 组本地文字场景样例。

补点可能在松手后点击原位置，请仅对确定会打开链接的内容使用。页面没有提供地址时，仅凭标题无法恢复目标链接。

正式版归档包含 2,230 项 Android 本地测试和 73 项 Python 检查通过，Release lint 为 0 错误、33 条警告。两版宿主静态检查、R8、APK v2 签名及 16 KiB ZIP 对齐通过。真实宿主、来源应用、ROM 回调、触摸交接及设备端 OCR 运行效果仍待验证。[本版更新说明](https://github.com/yudigaga/TaplusBridge/blob/main/docs/release-notes-0.18.0-release.md)

## 项目文档

- [源码与文档索引](https://github.com/yudigaga/TaplusBridge/blob/main/docs/README.md)
- [问题反馈](https://github.com/yudigaga/TaplusBridge/issues)

## 赞助

如果喜欢这个项目，欢迎请我喝杯咖啡 ☕

<a href="https://raw.githubusercontent.com/Xposed-Modules-Repo/io.github.yudigaga.taplusbridge/main/docs/assets/wechat-sponsor.png">
  <img src="https://raw.githubusercontent.com/Xposed-Modules-Repo/io.github.yudigaga.taplusbridge/main/docs/assets/wechat-sponsor.png" alt="微信赞赏码" width="360" />
</a>
