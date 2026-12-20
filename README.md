# NX2apple 纯小白安装指南

![Platform](https://img.shields.io/badge/系统-Windows%2011%20%7C%20iPad-0078D6)
![Level](https://img.shields.io/badge/难度-零基础-brightgreen)
![Docs](https://img.shields.io/badge/类型-图文教程-blueviolet)
![Use](https://img.shields.io/badge/用途-个人学习-orange)

> 用一台 Windows 电脑，把 iPad 变成能跑 PC 游戏（本文以《星露谷物语》为例）的掌机。全程按顺序做，不需要任何编程基础。

> [!IMPORTANT]
> 这是一个**纯文档仓库**，不放任何安装包、游戏文件或密钥。工具本体请去原作者仓库下载，本文只负责“怎么一步步做通”。

---

## ⚠️ 免责与合规声明

- 本文只讲**工具链和操作流程**，不提供、不引导获取任何游戏本体、密钥文件（prod.keys）或破解补丁。
- 游戏请通过 Steam / GOG 等正规渠道购买；运行所需的密钥请从你自己合法拥有的设备中导出。
- 工具版权归原作者所有，本文不转载、不镜像、不二次分发任何安装包，全部给官方或原作者链接。
- 整个过程仅限个人学习与研究，**禁止商用**，也请不要把本文当作售卖教程。
- 操作有风险（重签、掉签、数据丢失），后果自负。

---

## 🙏 致谢

全文感谢 GitHub 作者 **LNPANDY**（小红书账号 **@蓝_**）免费开源 **NX2apple**。
签名工具 Impactor、以及 Metal Toolchain 的官方渠道来自 Apple 开发者体系。

如果你觉得这套流程省了事，请去原作者仓库点个 Star，这是最实在的支持。

---

## ✅ 适用环境 / 需要准备

| 项目 | 要求 |
| --- | --- |
| 电脑 | Windows 11（本文全程在这上面操作） |
| 平板 | iPad mini 7 / 8（系统尽量新） |
| 数据线 | 能传输数据的 Type-C 线（只能充电的线不行） |
| 邮箱 | 一个能收信的邮箱（建议新注册一个，别用主力 Apple ID） |
| 网络 | 能打开 GitHub；打不开先挂 Watt Toolkit |

---

## 🗺️ 全流程速览

| 步骤 | 干什么 | 做完之后 |
| --- | --- | --- |
| 1 | 安装 NX2apple | 拿到免安装程序 |
| 2 | 环境配置 | 依赖装好，Metal Toolchain 单独处理 |
| 3 | 准备游戏文件 | 游戏包存进电脑 |
| 4 | 准备密钥（prod.keys） | 密钥到手（自备合法来源） |
| 5 | 准备签名工具 Impactor | 登录成功 |
| 6 | 构建并导入 | iPad 桌面出现图标 |
| 7 | 配置 NX2apple App | App 能正常打开 |
| 8 | 导入游戏文件夹 | 游戏就位 |
| 9 | 启动游戏 | 开玩 |

---

## 目录

- [1. 安装 NX2apple](#1-安装-nx2apple)
- [2. 环境配置](#2-环境配置)
- [3. 准备游戏文件](#3-准备游戏文件)
- [4. 准备密钥](#4-准备密钥)
- [5. 准备签名工具 Impactor](#5-准备签名工具-impactor)
- [6. 构建并导入](#6-构建并导入)
- [7. 配置 NX2apple App](#7-配置-nx2apple-app)
- [8. 导入游戏文件夹](#8-导入游戏文件夹)
- [9. 启动游戏](#9-启动游戏)
- [常见坑速查](#常见坑速查)
- [FAQ / 排错](#faq--排错)
- [更新日志](#更新日志)

---

## 1. 安装 NX2apple

1. 打开原作者仓库，在 Releases 里下载 Windows 版压缩包 `NX2Apple-windows-x64.zip`（约 219 MB）。
2. 解压到你喜欢的目录，比如 `E:\NX2Apple`。
3. 双击运行，看到主界面就算装好了。

![NX2Apple 官网下载入口：选 Windows (x64)](https://aka.doubaocdn.com/s/H4USeBdVkM)
![下载得到的压缩包](https://aka.doubaocdn.com/s/8ww1qQqrCp)

> [!TIP]
> GitHub 打不开是常事，先挂 Watt Toolkit 再试；浏览器缓存也清一下。

---

## 2. 环境配置

第一次打开 NX2apple，它会自动检查并安装依赖。

- 大部分依赖会自动装好，**只有 Metal Toolchain 报错是正常的**，属于预期现象。
- 报 `metal.exe / metallib.exe not found` 不用慌，按下面的子节单独处理。

![Metal Toolchain 报错与「选择 zip / 文件夹」界面](https://aka.doubaocdn.com/s/qTY1rQQp3q)

### Metal Toolchain 配置

1. 换一个新邮箱注册一个 Apple 账号（不建议用主力 ID）。
2. 用这个账号登录 Apple 开发者相关页面，下载 **Metal Developer Tools for Windows**（Apple 官方渠道）。
3. 装完后回到 NX2apple，把工具目录指过去，报错消失即完成。

> [!NOTE]
> 不想折腾新账号的话，也可以直接从 Apple 官方开发者下载页拿安装包，本文不转载、不提供任何安装包文件。

---

## 3. 准备游戏文件

- 用你自己**合法购买/拥有**的游戏文件，放进电脑上一个固定文件夹，记住路径。
- 本文以《星露谷物语》为例，游戏文件夹里应该能看到游戏本体文件。
- 本文不提供任何游戏下载地址。

---

## 4. 准备密钥

- 运行模拟层需要 `prod.keys`，请从**你自己合法拥有的设备**导出。
- 把 `prod.keys` 放在渲染/构建时会被读取的目录（通常和游戏数据放在一起）。
- 本文不提供、不引导获取任何密钥文件。

> [!WARNING]
> 任何“打包好的密钥压缩包”都不要拿来路不明的，既不合规也不安全。

---

## 5. 准备签名工具 Impactor

AltStore、SideStore 也能用，本文统一用 **Impactor**，界面更简单。

1. 下载 Impactor 并安装/解压。
2. 打开后先设成中文（可选）。
3. 点“添加账号”，用第 2 步注册的 Apple 账号登录。
4. 登录成功后会看到团队/证书信息，说明签名通道打通了。

![Impactor 主界面：语言设置与添加账号入口](https://aka.doubaocdn.com/s/RkshRRf0eW)
![Impactor 登录后的团队/证书信息](https://aka.doubaocdn.com/s/OYIDWSe1l3)

### 连接设备并登录

1. 用数据线把 iPad 连到电脑。
2. iPad 上点“信任此电脑”，输入锁屏密码。
3. Impactor 里刷新设备，能看到设备名称即连接成功。
4. 正式登录 Apple 账号，等待证书下发。

> [!NOTE]
> iOS 16 以上需要在 iPad 的「设置 → 隐私与安全性 → 开发者模式」里打开开发者模式并重启。

---

## 6. 构建并导入

1. 回到 NX2apple，进入构建页，点「导出 IPA」。
2. 等待构建完成，得到 `NX2Apple.app`。
3. 把 `.app` 拖进 Impactor 的安装区域。
4. 等进度条走完，iPad 桌面上就会出现 NX2apple 图标。

![NX2Apple 构建页「导出 IPA」区域](https://aka.doubaocdn.com/s/PU4eMSH6C3)
![导出的 NX2Apple.app 文件](https://aka.doubaocdn.com/s/T9TtUf9O8s)
![把 app 拖进 Impactor 安装区](https://aka.doubaocdn.com/s/vpXS2Otcs0)

> [!WARNING]
> 免费 Apple 账号签的 App **7 天到期**。到期打不开就回到第 5 步重新登录、重新签一次，游戏数据不会丢。

---

## 7. 配置 NX2apple App

第一次打开会提示“未受信任的开发者”，按顺序放行：

1. 「设置 → 通用 → VPN 与设备管理」→ 信任你的开发者证书。
2. 「设置 → 隐私与安全性 → 开发者模式」→ 打开并重启 iPad。
3. 再打开 NX2apple，首次启动会要求在「文件」App 里指定工作目录。
4. 打开「文件」App，能看到 NX2apple 多出来的目录就配置成功了。

---

## 8. 导入游戏文件夹

1. iPad 打开「文件」App → 进入 NX2apple 目录 → 找到 `games` / `Documents` 文件夹。
2. 用无线传输（或数据线）把电脑上的游戏文件夹整体拷进去，保持文件夹结构不变。

![构建页「发送游戏数据」与无线传输说明](https://aka.doubaocdn.com/s/jGr1V5LG0m)

> [!TIP]
> 拷贝大文件建议用局域网无线传输，比数据线稳；传完先在「文件」App 里核对文件数量。

---

## 9. 启动游戏

1. 打开 NX2apple。
2. 在列表里选中刚导入的游戏。
3. 点启动，等加载完成即可进游戏。

![iPad 实机：星露谷在 NX2apple 中正常启动](https://aka.doubaocdn.com/s/CzFI2UXfJ9)

---

## 常见坑速查

| 现象 | 原因 | 怎么解决 |
| --- | --- | --- |
| Metal 安装失败 / `metal.exe not found` | 没装 Metal Toolchain | 换新邮箱注册 Apple 账号走官方下载，或直接跳过等它能跑 |
| 账号提示无开发者权限 | 用的是普通 Apple ID 且未激活开发者能力 | 换新邮箱重新注册，或在 Xcode/开发者页面激活一次 |
| Impactor 报 `Anisette error` | 本机证书库缺 Apple 根证书 / 网络被拦 | 见 [FAQ 排错](docs/faq.md)，重点是补装 Apple Root CA、换网络 |
| App 打开闪退 / 桌面图标消失 | 免费证书 7 天到期 | 回第 5 步重新登录重新签 |
| iPad 里找不到游戏 | 文件夹层级传错 | 保持游戏文件夹整体结构，别只拷散文件 |

---

## FAQ / 排错

更细的排错（Anisette 报错、HTTP 503、LZO 报错、证书链问题）整理在 **[docs/faq.md](docs/faq.md)**。

---

## 更新日志

见 **[CHANGELOG.md](CHANGELOG.md)**。

---

**最后更新：2026-12-19**
（注：部分内容由豆包工作 AI 协助整理）
