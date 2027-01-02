# Claude 网络门控 · Claude Network Guard

**给 Claude 单独锁定公网出口，保留你在 Mac 上的原生使用和开发体验。**

- **原生 Computer Use，直接操作这台 Mac。** 在 Claude Desktop 的 Cowork 或 Claude Code 中启用 [Computer Use](https://support.claude.com/en/articles/14128542-let-claude-use-your-computer-in-cowork) 后，Claude 可以在你授权的应用里切换窗口、点击、输入，直接操作你正在用的软件。无需为门控另装虚拟机或 Docker。
- **打开原项目，沿用原工具。** 继续使用 Mac 上的文件、开发工具和启动命令。门控自动识别受管项目启动的可信服务，预览、接口调试和热更新都用原来的 `localhost` 地址。
- **换前置，保留固定出口。** 单节点可以直接锁定出口。链式代理可以固定最终出口 B，给不同的前置 A 测速，换掉不稳定的前半段。新线路通过出口核验后再投入使用。
- **公网暂停，本地继续。** 出口变化或无法核实时，门控暂停受影响的公网连接，阻止回退直连。仍可信的本地服务保持可用，线路恢复、原出口重新核验通过后再恢复公网访问。

## 下载 macOS 版

**[1.4.0 · build 91](https://github.com/DYJJ-studio/claude-network-guard-releases/releases/tag/v1.4.0-build91)**　适用于 macOS 13 及以上版本

[下载 Apple 芯片版（M 系列）](https://github.com/DYJJ-studio/claude-network-guard-releases/releases/download/v1.4.0-build91/ClaudeNetworkGuard-1.4.0-build91-AppleSilicon.dmg)　·　[下载 Intel 版](https://github.com/DYJJ-studio/claude-network-guard-releases/releases/download/v1.4.0-build91/ClaudeNetworkGuard-1.4.0-build91-Intel.dmg)　·　[更新简要](https://github.com/DYJJ-studio/claude-network-guard-releases/releases/tag/v1.4.0-build91#更新简要)　·　[SHA-256 校验表](https://github.com/DYJJ-studio/claude-network-guard-releases/releases/download/v1.4.0-build91/SHA256SUMS.txt)

[使用提示与实测范围](https://github.com/DYJJ-studio/claude-network-guard-releases/releases/tag/v1.4.0-build91#使用提示)

## 从改代码到操作界面，在同一台 Mac 上完成

假设你正在改一个网页的登录流程。用 Claude Code 在原项目里改代码，照常启动开发服务，打开 `http://localhost:5173`。接着让 Computer Use 在你允许的窗口里点开登录表单，检查输入框、按钮和报错提示。回到编辑器保存修改，就能在原页面看到热更新的结果。

门控负责 Claude Desktop、受管子进程和专用 Chrome 的网络。专用 Chrome 使用独立的浏览器资料。日常浏览器和其他应用继续沿用各自的网络设置。菜单栏可以看实时网速和正在运行、等待处理的会话，点选会话即可切回去。

## Claude 网络门控、Claude-Cage 和 GoldCage 怎么选

| 你关心的事 | Claude 网络门控 | [Claude-Cage](https://github.com/Lee-xeo/Claude-Cage) | [GoldCage（金丝笼）](https://github.com/jidouqie/goldcage) |
| --- | --- | --- | --- |
| 日常在哪工作 | Mac 上原有的 Claude Desktop 和本机应用 | 统一工作台里的 [Debian 13 虚拟机](https://github.com/Lee-xeo/Claude-Cage/blob/main/docs/guide/guest-systems.md) | 在浏览器里打开 Docker 中的 Linux 图形桌面 |
| 如何使用电脑上的应用 | 通过官方 Computer Use 操作已授权的 Mac 应用 | 在隔离环境中工作，按需通过 MCP 插件调用主机桌面和工具 | 在容器桌面中操作应用，可通过 [hostrun](https://github.com/jidouqie/goldcage/blob/main/docs/architecture.md) 把编译等任务交给主机 |
| 如何接入现有项目 | 沿用本机目录、开发命令和可信本地端口 | 将选定的项目目录共享给虚拟机 | 将工作目录映射进容器，可为不同环境保留独立数据卷 |
| 网络保护范围 | 按受管应用核验固定出口，支持单节点、A → B 和本机代理作为 A | 为虚拟机独立[管理节点、代理链和出口核验](https://github.com/Lee-xeo/Claude-Cage/blob/main/docs/guide/network.md) | 由[容器网关](https://github.com/jidouqie/goldcage/blob/main/docs/architecture.md)统一转发桌面流量，可为各实例选择上游 |
| 适合的工作方式 | 继续使用现在这台 Mac 的原生应用、工具链和项目 | 在 macOS、Windows 和 Linux 上使用一致的开发环境 | 并排维护多套可以独立启停的容器桌面 |

## 第一次使用

1. 在苹果菜单的「关于本机」查看芯片，下载对应的 DMG 并核对 SHA-256。打开镜像，将左边的「Claude网络门控」拖到右边的「应用程序」。推出镜像，打开刚安装的应用。
2. 将官方 Claude Desktop 放在「应用程序」里。打开门控，按设置向导导入订阅或配置文件。只有一个节点时直接选它，需要中转时先选出口 B，再选前置 A。
3. 点「验证并应用」，确认主页显示的实际出口 IP。从门控启动 Claude Desktop。需要独立浏览器时，点「专用 Chrome」。
4. 在 Claude 中开启 Computer Use，按需授权应用。需要接入额外的本地端口或 SSH 服务器时，在门控的「设置 → 开发设置」里按项目添加规则。

### 首次打开时的系统提示

门控使用项目自己的长期签名，没有 Apple 开发者签名或公证。若 macOS 提示无法验证开发者，先确认下载来源和文件摘要。你确认信任后，可以按 [Apple 的说明](https://support.apple.com/zh-cn/102445)在「系统设置 → 隐私与安全性」中单独确认打开此应用。如果提示文件损坏、包含恶意软件或受组织限制，请停止安装。

完全磁盘访问和辅助功能是分开的系统授权。只有在使用对应功能、了解权限用途时才开启。首次迁移后请核对这两项的实际状态。

### 已有代理客户端，怎样用它接入固定出口

如果本机客户端提供 SOCKS5 或 HTTP CONNECT 端口，可以把这个本机端口选作前置 A，再导入固定出口 B。保留原客户端的订阅和系统代理设置即可。

`Claude Desktop / 专用 Chrome → 门控 → 前置 A → 固定出口 B → 目标网站`

在「管理节点」先筛选节点。「本机连接 A」测接入延迟，「经 B 测整链」比较实际使用路径。选中一行不会缩小本轮测速范围，结果逐条显示，点击「排序」才改变顺序。

### 升级

- **从 1.3.0 或更早版本升级**　保存当前工作，正常退出门控并保留旧应用。旧版本无法读取新版更新清单，请从上方链接下载对应的 DMG，手动升级一次。若你此前用自己的长期证书构建，请继续沿用该证书。
- **从 1.4.0 起**　在应用菜单里选「检查门控更新…」。有新版时可点「立刻更新」，也可以勾选自动下载，让门控在工作结束、正常退出后安装。无需自己解压 ZIP。关闭主窗口不会退出门控。主页上的「检查 Desktop 更新」只用于 Claude Desktop。
- **使用专用浏览器**　可以继续使用 Chrome 稳定版的独立资料。若想把日常和专用浏览器的 Dock 图标分开，可在门控里选择官方 Chrome Beta。它需要另行下载安装。

此仓库提供 Claude Network Guard 的正式安装包和平台更新清单。macOS 客户端通过 `macos-stable` 检查更新。

© 2026–2027 DYJJ Studio
