# FAQ / 排错手册

按报错原文查表。所有结论都来自实际踩过的坑，不是猜的。

---

## 1. `Anisette error: Request Error error decoding response body`

**下一步常见连锁反应**：`Developer API error 1100 session expired` → 最后变成 `HTTP 503` 访问 `gsa.apple.com`。

**根因**：签名过程要走 Apple 的 `gsa.apple.com`，而这个域名用的是 Apple 自签根证书。如果 Windows 证书库里**没有 Apple 根证书**，TLS 建链会失败（`PartialChain` / `SEC_E_UNTRUSTED_ROOT`），程序把这种失败统一抛成 503，看起来像 Apple 挂了，实际是本机证书问题。

**怎么确认**

1. 打开 `certmgr.msc`，看「受信任的根证书颁发机构 → 证书」里有没有 `Apple Root CA`。
2. 没有就是它的问题。
3. 命令行也可以直接看连接结果：

```powershell
curl.exe -v https://gsa.apple.com
```

如果报证书链错误，基本可以确定。

**修复**

1. 从 Apple 官方地址下载根证书（`AppleIncRootCertificate.cer`），指纹应为：
   `611E5B662C593A08FF58D14AE22452D198DF6C60`
2. 双击安装到「当前用户 → 受信任的根证书颁发机构」。
3. 中间证书从一次正常的 TLS 握手链里导出，装到「中间证书颁发机构」。
4. 重开 Impactor 重新登录。修好后 `gsa.apple.com` 会正常返回 401（未带凭证），这是正常状态。

**还原**：不想留这张证书，回到 `certmgr.msc` 删除即可。

> [!NOTE]
> 网上流传的“certutil 批量同步根证书”“用 Mozilla 证书包”都救不了这个问题——那两个来源里本身就没有 Apple 的根证书，装几百张也没用。

---

## 2. `[RED] boot.hvp: ValueError: LZO1X decoding needs liblzo2`

**根因**：NX2apple 内部通过 `ctypes.util.find_library('lzo2')` 找 `lzo2` 动态库，Windows 上默认找不到。

**修复**

1. 准备一个 64 位 `lzo2.dll`（conda-forge 的 lzo 2.10 版本，约 111 KB）。
2. 放到两个位置，二选一不行就都放：
   - NX2apple 程序根目录（和主程序同级）
   - `C:\Users\<用户名>\AppData\Local\Microsoft\WindowsApps\`
3. 重新跑构建。

放对之后，构建不再报 LZO 错误。

---

## 3. App 装上了但打不开 / 图标突然消失

免费 Apple 账号的证书只有 **7 天**有效期。

- 回第 5 步重新登录 Impactor，重新签一次即可，游戏数据不会丢。
- 想省事可以用付费开发者账号，或者用 AltStore / SideStore 的自动重签。

---

## 4. iPad 上找不到 NX2apple 的目录

- 必须在「文件」App 里能看到 NX2apple 的容器目录，说明 App 至少成功启动过一次。
- 只拷游戏文件、不拷外层文件夹，会导致 App 认不出游戏，保持原来的目录结构。

---

## 5. GitHub 打不开 / 下载压缩包失败

- 先挂 Watt Toolkit 再访问。
- 还不行就换网络（手机热点）、清浏览器缓存，或用 `git clone` 拉仓库。

---

## 6. 全程需要联网吗

需要。**签名和首次安装必须联网**，因为要向 Apple 申请证书、校验账号。装完之后离线运行游戏没问题。

装没装 iTunes 不影响，`Apple Mobile Device Service` 在跑就能识别设备。

---

## 7. 一定要用新邮箱吗

强烈建议。免费证书 7 天要重签一次，用主力 Apple ID 反复登录容易触发风控；单独一个小号最省心。

---

**还有别的问题？** 提 Issue 时请附上：报错原文截图、所在步骤编号、Windows 版本、iPad 型号与系统版本。
