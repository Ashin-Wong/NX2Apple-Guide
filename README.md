# NX2apple 纯小白安装指南

![Platform](https://img.shields.io/badge/系统-Windows%2011%20%7C%20iPad-0078D6)
![Level](https://img.shields.io/badge/难度-零基础-brightgreen)
![Type](https://img.shields.io/badge/类型-图文教程-blueviolet)
![Stars](https://img.shields.io/github/stars/LNPANDY/NX2Apple?label=原作者仓库)

> 用一台 Windows 电脑把 iPad 变成能跑 PC 游戏的掌机。本文以《星露谷物语》为例，从下载到开玩完整走一遍，不需要任何编程基础。

> 全文感谢 GitHub 作者 **LNPANDY**（小红书账号 **@蓝_**）免费开源 **NX2apple**。
> 仅供个人学习交流，喜欢游戏请支持正版。

---

## 适用环境 / 需要准备

**适用环境**：电脑 Windows 11；平板 iPad mini 7 / 8

**需要准备**：数据线（能传数据的）/ 一个邮箱 / 能打开 GitHub（打不开挂 Watt Toolkit）

| 项目 | 说明 |
| --- | --- |
| 电脑 | Windows 11 |
| 平板 | iPad mini 7 / 8，系统尽量新 |
| 数据线 | Type-C，能传数据（只能充电的线识别不到设备） |
| 邮箱 | 建议新注册一个，专门用来签 App |
| 网络 | 需要联网签名；GitHub 打不开先用 Watt Toolkit |

---

## 全流程速览

| 步骤 | 干什么 | 做完之后 |
| --- | --- | --- |
| 1 | 安装 NX2apple | 拿到免安装程序 |
| 2 | 环境配置 | 依赖装好，Metal Toolchain 单独处理 |
| 3 | 下载游戏 | 游戏包存进电脑 |
| 4 | 准备密钥 .prod | 密钥到手 |
| 5 | 准备签名工具 | Impactor 登录成功 |
| 6 | 构建并导入 | iPad 桌面出现图标 |
| 7 | 配置 NX2apple App | 能正常打开 |
| 8 | 导入游戏文件夹 | 游戏就位 |
| 9 | 星露谷启动 | 开玩 |

---

## 目录

- [1. 安装 NX2apple](#1-安装-nx2apple)
- [2. 环境配置](#2-环境配置)
- [3. 下载游戏](#3-下载游戏)
- [4. 准备密钥](#4-准备密钥)
- [5. 准备签名工具](#5-准备签名工具)
- [6. 构建并导入](#6-构建并导入)
- [7. 配置 NX2apple App](#7-配置-nx2apple-app)
- [8. 导入游戏文件夹](#8-导入游戏文件夹)
- [9. 启动游戏](#9-启动游戏)
- [常见坑速查](#常见坑速查)
- [附录 A：全部链接汇总](#附录-a全部链接汇总)
- [附录 B：需要自备的文件清单](#附录-b需要自备的文件清单)
- [排错手册](docs/faq.md)
- [更新日志](CHANGELOG.md)

---

## 1. 安装 NX2apple

1. 打开原作者仓库 **https://github.com/LNPANDY/NX2Apple**，在 Releases 里下载 `NX2Apple-windows-x64.zip`（约 219.33 MB）。
2. 官网在这：**https://lnpandy.github.io/NX2Apple/**，页面上的 **Windows (x64)** 就是下载入口。
3. 解压到固定目录，比如 `E:\NX2Apple`（路径别带中文和空格，省事）。
4. 双击运行，能看到主界面就算装好了。

![NX2Apple 官网首页：红框处选 Windows (x64)](https://aka.doubaocdn.com/s/H4USeBdVkM)
![下载得到的压缩包](https://aka.doubaocdn.com/s/8ww1qQqrCp)

> **提示**：GitHub 进不去是常事，先挂 Watt Toolkit（https://steampp.net）再试，顺手清一下浏览器缓存。

---

## 2. 环境配置

第一次打开 NX2apple，它会自动检查并安装依赖。

- 大部分依赖会自动装好，**只有 Metal Toolchain 报错是正常的**，属于预期现象。
- 报 `metal.exe / metallib.exe not found` 不用慌，按下面的子节单独处理。

![Metal Toolchain 报错与「选择 zip / 文件夹」界面](https://aka.doubaocdn.com/s/qTY1rQQp3q)

### Metal Toolchain 配置

1. 换一个新邮箱注册一个 Apple 账号（别用主力 ID，后面 7 天要重签一次）。
2. 用这个账号登录 **https://developer.apple.com/download/all/**，搜 **Metal Developer Tools for Windows** 下载安装包。
3. 装完后回到 NX2apple，点「选择 zip / 文件夹」把工具目录指过去，报错消失即完成。

> **提示**：网上流传的 `Metal_Developer_Tools6.2Windows.exe` 就是上面这个包的转载版。转载包体积大、来源杂，建议直接走 Apple 官方页面下载，版本还更新。

---

## 3. 下载游戏

- 游戏包需要你自己准备：把合法的游戏文件放进电脑上一个固定文件夹，记住路径，后面第 8 步要整个传进 iPad。
- 本文以《星露谷物语》为例，正版购买：**https://store.steampowered.com/app/413150/**
- 游戏文件夹里应该能看到游戏本体文件和资源目录，不要只挑一个 exe 出来。

> 本文不提供、也不指向任何游戏下载站或网盘链接，游戏文件请自行解决。

---

## 4. 准备密钥

- 运行需要 `prod.keys` 这个密钥文件，命名必须是 `prod.keys`。
- 放置位置：和游戏数据一起，或 NX2apple 构建时提示的目录。
- 密钥请从你自己合法拥有的设备中导出。

> 网上流传的 `23.5.0.zip`（约 12 KB）就是社区打包的密钥合集。这类压缩包来源不明、版本混装，既不合规也有安全风险，本文不提供下载。

---

## 5. 准备签名工具

AltStore（https://altstore.io）、SideStore（https://sidestore.io）也能用，本文统一用 **Impactor**（https://github.com/khcrysalis/Impactor），界面最简单。

1. 打开 Impactor 仓库 Releases，下载 Windows 版，解压运行。
2. 界面里先把语言设成中文（可选）。
3. 点「添加账号」，用第 2 步注册的 Apple 账号登录。
4. 登录成功会显示团队 / 证书信息，说明签名通道已经打通。

![Impactor 主界面：语言设置与添加账号入口](https://aka.doubaocdn.com/s/RkshRRf0eW)
![Impactor 登录后的团队 / 证书信息](https://aka.doubaocdn.com/s/OYIDWSe1l3)

### 连接设备并登录

1. 用数据线把 iPad 连到电脑，iPad 上点「信任此电脑」，输入锁屏密码。
2. Impactor 里刷新设备，看到设备名称即连接成功。
3. 回到账号区正式登录 Apple 账号，等证书下发。
4. 如果卡在登录报错，先看 [docs/faq.md](docs/faq.md) 的 Anisette / 503 一节——90% 是本机证书库问题。

> **注意**：iOS 16 以上要在 iPad 的「设置 → 隐私与安全性 → 开发者模式」打开开发者模式并重启，否则装上也打不开。

---

## 6. 构建并导入

1. 回到 NX2apple，进入构建页，点「导出 IPA」。
2. 等构建完成，得到 `NX2Apple.app`。
3. 把 `.app` 拖进 Impactor 的安装区域。
4. 进度条走完，iPad 桌面就会出现 NX2apple 图标。

![NX2apple 构建页「导出 IPA」区域](https://aka.doubaocdn.com/s/PU4eMSH6C3)
![导出的 NX2Apple.app 文件](https://aka.doubaocdn.com/s/T9TtUf9O8s)
![把 app 拖进 Impactor 安装区](https://aka.doubaocdn.com/s/vpXS2Otcs0)

> **重要**：免费 Apple 账号签的 App **7 天到期**。到期打不开就回第 5 步重新登录、重新签一次，游戏存档不会丢。

---

## 7. 配置 NX2apple App

第一次打开会提示「未受信任的开发者」，按顺序放行：

1. 「设置 → 通用 → VPN 与设备管理」→ 信任你的开发者证书。
2. 「设置 → 隐私与安全性 → 开发者模式」→ 打开并重启 iPad。
3. 再打开 NX2apple，首次启动会要求在「文件」App 里指定工作目录。
4. 打开「文件」App，能看到 NX2apple 多出来的目录就配置成功了。

---

## 8. 导入游戏文件夹

1. iPad 打开「文件」App → 进入 NX2apple 目录 → 找到 `games` / `Documents` 文件夹。
2. 用构建页的「发送游戏数据」走局域网无线传输（比数据线稳），把整个游戏文件夹拷进去，保持目录结构不变。

![构建页「发送游戏数据」与无线传输说明](https://aka.doubaocdn.com/s/jGr1V5LG0m)

> **提示**：传输大文件前先关掉 iPad 的省电模式；传完在「文件」App 里核对文件数量是否对得上。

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
| `metal.exe / metallib.exe not found` | 没装 Metal Toolchain | 换新邮箱注册 Apple 账号，走官方下载安装；装完指目录 |
| 账号无开发者权限 / 登录报 1100 | 账号没激活开发者能力 | 换新邮箱重新注册；或在 Apple 开发者页面激活一次 |
| `Anisette error` / `HTTP 503` | 本机证书库缺 Apple 根证书 | 装 `Apple Root CA`（指纹 611E5B66…DF6C60），详见 FAQ |
| 构建报 `LZO1X decoding needs liblzo2` | 缺 `lzo2.dll` | 放一个 64 位 `lzo2.dll` 到程序目录，详见 FAQ |
| App 打不开 / 图标消失 | 免费证书 7 天到期 | 回第 5 步重新签 |
| iPad 里找不到游戏 | 文件夹层级传错 | 保持游戏文件夹整体结构 |

---

## 附录 A：全部链接汇总

| 用途 | 链接 |
| --- | --- |
| NX2apple 原作者仓库 | https://github.com/LNPANDY/NX2Apple |
| NX2apple 官网 | https://lnpandy.github.io/NX2Apple/ |
| 原作者小红书 | 小红书搜 **@蓝_** |
| Impactor（签名工具） | https://github.com/khcrysalis/Impactor |
| AltStore（备选签名） | https://altstore.io |
| SideStore（备选签名） | https://sidestore.io |
| Watt Toolkit（GitHub 加速） | https://steampp.net |
| Metal Developer Tools（Apple 官方） | https://developer.apple.com/download/all/ |
| Apple Root CA 根证书 | https://images.apple.com/appleca/AppleIncRootCertificate.cer |
| 星露谷物语（Steam 正版） | https://store.steampowered.com/app/413150/ |

---

## 附录 B：需要自备的文件清单

| 文件 | 大小 | 从哪来 |
| --- | --- | --- |
| `NX2Apple-windows-x64.zip` | 219.33 MB | 原作者仓库 Releases |
| `Metal_Developer_Tools*Windows.exe` | 323.82 MB | Apple 开发者下载页 |
| Impactor 安装包 | 视版本 | Impactor 仓库 Releases |
| `prod.keys` | 几 KB | 自备（合法来源导出） |
| `lzo2.dll`（可选，报 LZO 错才要） | 111 KB | conda-forge lzo 2.10 x64 |
| 游戏本体文件夹 | 视游戏 | 自备正版文件 |

---

**最后更新：2026-12-19**
（注：部分内容由豆包工作 AI 协助整理）
