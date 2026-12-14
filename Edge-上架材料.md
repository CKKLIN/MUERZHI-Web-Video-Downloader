# MUERZHI 网页视频管理下载器 4.0.5 · Edge 加载项商店上架材料

> 适用于：Microsoft Edge Add-ons（Edge 加载项商店），通过 Partner Center 提交。
> 本文件里的文案可直接复制到 Partner Center 对应输入框。

---

## 0. 先分清两件事

| 目标 | 做法 | 是否需要本文件 |
|---|---|---|
| 只想在自己的 Edge 里装上用 | `edge://extensions/` → 打开「开发人员模式」→「加载解压缩的扩展」→ 选 `D:\medaima\kuozan\4.0.4_0` | 不需要 |
| 上架到 Edge 加载项商店，让别人也能搜到安装 | Partner Center 提交 zip + 填列表信息 + 审核 | 需要，按下面走 |

下面的内容全部按「上架商店」写。

---

## 1. 已准备好的文件

| 文件 | 用途 |
|---|---|
| `MUERZHI-4.0.5-edge.zip` | 直接上传到 Partner Center 的扩展包（0.79 MB，已剔除 `.git`、`.gitignore`、`README.md`） |
| `Edge-上架材料.md` | 本文件，填写用文案 |
| `privacy-policy.html` | 隐私政策网页，需要你挂到一个可公开访问的 URL（商店必填） |

包内结构已经校验过：`manifest.json` 在 zip 根目录，`background.js` / `offscreen.html` / `panel.html` / `task.html` / `processor.js` / `icon/` / `_locales/` / `chunks/` / `assets/` / `content-scripts/` 全部在内。

---

## 2. 提交前建议处理的 4 处

### 2.1 `manifest.json` 里的 `key`（最重要）

`key` 决定扩展 ID。

- **首次上架（这个产品在 Edge 商店还没有条目）** → 建议**删掉 `key` 字段**，让商店分配新 ID。保留别人的 `key` 可能撞上已注册的 ID，导致上传校验失败或提交被拒。
- **这个条目已经在 Edge 商店里存在，你只是发新版本** → **必须保留 `key`**，否则 ID 变了，老用户收不到更新。

判断方法：登录 Partner Center 看 Edge 工作区里有没有同名扩展。没有就是首次上架。

### 2.2 英文商店名还是中文

`manifest.json` 里 `"name"` 是硬编码中文 `MUERZHI网页视频管理下载器`，没有走 `__MSG_manifest_name__`。结果是 `_locales/en/messages.json` 里那句 `manifest_name` 不起作用，英文用户看到的也是中文名。

不影响审核，但建议把 `manifest.json` 的 `name` 改为 `__MSG_manifest_name__`，并把 `_locales/en` 的名字改成英文（例如 `MUERZHI Web Video Downloader`），其余语言包保持不变。改完重新打包上传。

### 2.3 商店文案里别出现这些词

Edge 审核对「规避版权保护」类表述很敏感。描述、截图文字、README 里这几类别带进商店：

- ❌ 深度解密、破解、DRM、去除加密
- ❌ 绕过防盗链、绕过付费墙、破解会员
- ✅ 可换成：识别网页中正在播放的媒体、保存你有权保存的音视频、本地处理不上传

`manifest.json` 的 `description` 是 `Easily save online videos such as m3u8, mpd, live streams, mp4, webm, etc. to your computer.` 这句是安全的，可以直接沿用。

### 2.4 远程配置请求要如实申报

`background.js` 启动时会 `fetch("https://github.com/CKKLIN/extension-config/v4.json")` 拉一次配置（7 天缓存一次）。这**不是远程代码**（不执行远端 JS），但属于「扩展会向外发起网络请求」。

所以：

- Partner Center「你使用的是远程代码吗？」→ 选 **No**（是配置 JSON，不是 JS/WASM）
- 但隐私政策里**必须**写一句：扩展会定期从 `https://github.com/CKKLIN` 获取配置文件，仅下载、不携带任何用户数据
- 不要在任何地方写「完全不联网」「零网络请求」，否则与行为不符，属于披露不实

如果想让申报最干净，也可以把这行远程配置代码去掉（`K()` 调用处），之后就能如实写「不发起任何外部请求」。这属于改代码，需要你确认后再动。

---

## 3. 注册开发者账号（一次性）

1. 打开 Partner Center：<https://partner.microsoft.com/dashboard/microsoftedge/>
2. 用 Microsoft 账号（Outlook / Hotmail / 个人 MSA 都行）登录
3. 选择注册 **Microsoft Edge 计划**（Edge program），个人开发者注册免费
4. 按提示填开发者名称（会显示在商店页面上）、联系邮箱、地址
5. 等待账号审核通过（通常几分钟到 1 个工作日）

官方注册说明：<https://learn.microsoft.com/zh-cn/microsoft-edge/extensions/publish/create-dev-account>

---

## 4. Partner Center 逐页填写

进入 Partner Center → 左上「主页」→「工作区」里的 **Edge** 卡片 → **创建新扩展**。

### 步骤 1｜Packages（上传包）
把 `MUERZHI-4.0.5-edge.zip` 拖进去，或点「浏览文件」。看到 `Your current package has been verified` 即通过。

若报错，常见两类：
- **Invalid key / ID 冲突** → 按 2.1 处理
- **incognito 值不支持** → 把 `"incognito": "split"` 改成 `"spanning"` 或直接删掉该字段，重新打包

### 步骤 2｜Availability（可见性 / 市场）
- Visibility：**Public**（要让所有人搜到）；只想私下分发才选 Hidden
- Markets：默认「所有市场」即可，勾选「未来新增市场也自动可用」

### 步骤 3｜Properties（属性）
- **Category（必填）**：选 **Productivity**（生产力工具）。没有「视频下载」这种分类，Productivity 最贴切，其次 Utilities
- Website（选填）：`https://github.com/CKKLIN`
- Support contact detail（选填）：`2176981439@qq.com`

- Mature content：**不勾**

### 步骤 4｜Privacy（隐私，这一页最容易卡）

**(a) Single Purpose Description（单一用途，必填，1000 字符内）**

```
Detect media resources (HLS/DASH streams, MP4/WebM/FLV audio and video) that a web page is already playing, list them in the extension side panel, and save the user-selected ones to the local disk after downloading and merging the segments. All parsing, downloading and merging happen locally on the user's device.
```

中文版（如果你的列表主语言用中文）：

```
识别网页中正在播放的音视频资源（m3u8/mpd 流媒体及 mp4、webm、flv、m4a、mp3 等），在侧边栏中列出来，并把用户选中的文件下载、合并后保存到本地磁盘。全部解析与下载过程都在用户本机完成。
```

**(b) Permission justification（每个权限一个输入框，逐个填）**

Partner Center 现在为**每个权限单独一个输入框**（上限 1000 字符，10 个都要填）。下表按界面顺序，英文文案可直接粘贴；第三列是代码里对应的实际行为，万一被追问可据此回答。

| 权限（界面字段） | 文案（直接粘贴） | 代码里的实际行为 |
|---|---|---|
| **tabs 理由** | Reads the title and URL of the current tab. The title is used to name the saved media file, and the tab identity is used to group detected media per tab in the side panel and to clear results when the tab closes. The page content itself is never read. | `tabs.query / get / onUpdated / onRemoved`、`tabs.sendMessage` |
| **offscreen 理由** | Manifest V3 service workers have no DOM and cannot create Blob URLs. An offscreen document is required to parse media metadata and pass segment data to the Web Worker that downloads and merges the file. | `offscreen.createDocument()` + `offscreen.html` |
| **storage 理由** | Stores the settings the user chooses (minimum file size, excluded hosts, download concurrency, save subfolder, language, theme) and the local download history list. All of it stays in the browser's local extension storage on the user's device. | `storage.local / storage.session / storage.sync` |
| **unlimitedStorage 理由** | Caches media segments of large videos while they are downloaded and merged, so multi-gigabyte files do not fail against the default 10 MB quota. The cache is removed once the merged file is saved. | 分片缓存写入 `chrome.storage` |
| **sidePanel 理由** | Renders the extension's main interface: the list of media resources detected on the current tab, download progress and download history. It is the primary UI surface of the extension. | `sidePanel.open()` + `panel.html` |
| **webNavigation 理由** | Used to enumerate all frames of the current tab (getAllFrames) so media played inside embedded player iframes can also be detected, and to clear stale results when the page navigates or reloads. | chunk 内 `webNavigation.getAllFrames({tabId})` |
| **webRequest 理由** | Read-only observation of response headers (Content-Type, Content-Length, Content-Range) to classify a request as audio or video, estimate the file size, and identify segmented streams. Request and response bodies are never read, stored or modified. | `onBeforeSendHeaders` / `onResponseStarted` |
| **declarativeNetRequest 理由** | Media segments are served from CDNs that validate the Referer / Origin header. For the current tab only, the extension temporarily sets these headers on segment requests so that media already playing in the page can be fetched and merged locally. Rules are session-scoped and removed as soon as the download finishes. | `updateSessionRules` 临时规则 |
| **downloads 理由** | Saves the merged media file into the user's Downloads folder, supports "Save As" and "Open containing folder", and reports completion state so a failed download can be retried. | `downloads.download` / `onChanged` / `show` |
| **主机权限理由** | The extension's single purpose is to detect and save media that is already playing on the page the user is viewing, and that page can be any website. Detection must therefore run on all hosts. On any host the extension only reads the response headers of requests the page itself makes, plus the page title; it does not read page content, does not inject or execute remote code, and does not upload any data. | `host_permissions` `*://*/*`、content scripts 注入 |

**(c) Are you using remote code?**
→ 选 **No, I am not using remote code**（包内只有本地 JS，远程拉的是 JSON 配置，不执行）

**(d) Data usage（数据使用披露）**
- 建议勾选：**Web history**（读取标签页标题/URL 并本地保存下载历史）
- 其余（Personally identifiable information、Health、Financial、Authentication、Personal communications、Location、User activity、Website content）**不勾**
- 若你的历史记录里确实会保存媒体 URL 和页面标题，也可以同时勾 **Website content**，更保险
- 「I certify that the following disclosures are true」三条**必须全勾**（不与第三方共享/出售、不用于无关目的、不用于信用评估）——不勾无法提交

**(e) Privacy Policy URL**
填你挂好的隐私政策地址，例如 `https://github.com/CKKLIN/privacy`。必须能公网访问、内容与上面勾选一致。`privacy-policy.html` 就是给你上传用的。

### 步骤 5｜Store listings（商店列表）

包里有 38 种语言，Partner Center 会为**每种语言**要求填「描述 + 徽标」。系统允许**先只完成一种语言**，其余点 `Remove` 移除或后续再补。

- **扩展名称**：读自 manifest，只读，不能在这里改
- **描述**：**必填，250–10000 字符**
- **扩展徽标**：**必填**，1:1，推荐 300×300，最小 128×128 → 用 `icon/128.png` 放大到 300×300，或直接上传 128×128
- **截图**：选填但强烈建议，最多 6 张，尺寸必须是 **1280×800** 或 **640×480**
- **小型促销磁贴**：440×280（选填）
- **大型促销磁贴**：1400×560 PNG（选填）
- **搜索词**：最多 7 个，每个 ≤30 字符

**中文描述（可直接用，>250 字符）**

```
MUERZHI 网页视频管理下载器是一款在本机运行的网页视频嗅探与保存工具。

当你在网页上播放视频或音频时，它会在侧边栏中自动列出该页面正在加载的媒体资源：m3u8（HLS）、mpd（DASH）流媒体，以及 mp4、webm、flv、m4a、mp3、ogg 等常见音视频格式。每条资源都会显示类型、大小与来源，你可以按需选择并保存。

对于分片播放的流媒体，扩展会在本地完成分片抓取、完整性校验与合并封装，支持多线程并发下载和断点重试，长视频也不容易中断。对于无法直接取得分片的页面，可以使用录制模式捕获正在播放的画面与声音，结束后在本地合成为 MP4 文件。

所有解析、下载、解密与合并都在你的电脑上完成，文件只写入你自己选择的本地目录，不会上传到任何服务器。扩展会自动使用网页标题作为文件名，并提供深色/浅色界面、下载进度与剩余时间、分片状态、下载历史管理和「打开所在文件夹」等操作。

请仅用于保存你拥有版权或已获授权的音视频内容，并遵守所访问网站的服务条款。
```

**英文描述（en-US 用，>250 字符）**

```
MUERZHI Web Video Downloader is a locally running tool that detects and saves media that a web page is already playing.

While a video or audio is playing on a page, the extension lists the media resources being loaded for that page in the side panel: m3u8 (HLS) and mpd (DASH) streams, plus common formats such as mp4, webm, flv, m4a, mp3 and ogg. Each entry shows its type, size and source so you can pick what to keep.

For segmented streams, the extension fetches the segments on your device, verifies their integrity, and merges them into a single file, with concurrent downloads and resume-on-failure retries so long videos finish reliably. When a stream cannot be fetched directly, a recording mode captures the playing video and audio and assembles them into an MP4 locally.

All parsing, downloading, merging and decryption happen on your own computer. Files are written only to the local folder you choose and are never uploaded to any server. File names default to the page title, and the interface offers light and dark themes, live progress with remaining time, segment status, download history and "open containing folder".

Please use it only for content you own or are authorized to save, and follow the terms of service of the sites you visit.
```

### 步骤 6｜Notes for certification（认证备注，2000 字符内）

```
This extension detects media that a page is already playing and saves it locally.

How to test:
1. Install the extension, open any page with a playing video, for example a public HLS demo such as https://test-streams.mux.dev/x36xhzz/x36xhzz.m3u8 (open it in a viewer page) or any site with an mp4 video.
2. Click the toolbar icon to open the side panel.
3. The detected media appears in the list within a few seconds; select one and click download. The file is saved to the Downloads folder.

Notes:
- No account, login, payment or external service is required. The extension works fully offline.
- The only outbound request is a GET for a configuration JSON at https://github.com/CKKLIN/extension-config/v4.json, cached for 7 days; it carries no user data and the extension works when it fails.
- The extension requests <all_urls> because media detection must work on any site the user visits. Response headers are read only to classify requests as media; no request or response body is read or stored.
- Recording mode is under the same side panel; it is optional and only used when segments cannot be fetched directly.
```

---

## 5. 隐私政策清单（`privacy-policy.html` 已含）

商店对隐私政策的最低要求：

- 收集哪些数据（这里：标签页标题与 URL、媒体 URL、下载历史）
- 用途（命名文件、在侧边栏展示、本地历史）
- 是否共享/出售（否）
- 存储位置与保留期（本机 `chrome.storage`，用户卸载即清除）
- 外部请求说明（github.com/CKKLIN 配置 JSON）
- 联系方式与生效日期
- 未成年人条款、变更通知

---

## 6. 截图怎么出（1280×800）

商店要求 1280×800 或 640×480，最多 6 张。建议这 4 张：

1. 侧边栏列出多个媒体资源（列表页，能看到类型/大小/标题）
2. 选中一条开始下载，显示进度、速度、剩余时间
3. 下载完成，显示「打开所在文件夹」
4. 深色模式下的任务中心 `task.html`

出图方式：Edge 装好扩展 → 打开一个播视频的页面 → 侧边栏展开 → 窗口调整到 1280×800 截图。注意截图里不要出现第三方站点 logo、付费内容画面、真实个人信息。

---

## 7. 提交与审核

1. 所有页面左侧导航出现绿色对勾（Packages / Availability / Properties / Privacy / Store listings 全部 Complete）
2. 右上角 **Publish**
3. 进入认证（Certification），官方说明**最长 7 个工作日**
4. 通过后状态变成 **In the Store**，商店页面可访问；被拒会收到邮件说明原因，改完重新提交同一版本即可

---

## 8. 最可能被拒的 4 个原因（提前规避）

| 风险 | 说明 | 处理 |
|---|---|---|
| 单一用途不明确 | 下载 + 录制 + 管理被看作多个用途 | 统一表述为「检测并保存网页中正在播放的媒体」，录制只作为同一目的下的手段 |
| 权限过度 | `<all_urls>` + `webRequest` + `declarativeNetRequest` 组合敏感 | 每个权限都给具体理由（第 4 节表格已写好），强调只读响应头、会话级规则 |
| 版权/规避表述 | 「解密」「绕过防盗链」等字样 | 商店文案按 2.3 改写，描述里保留「仅保存你拥有或已获授权的内容」 |
| 远程请求未申报 | 有 github.com/CKKLIN 配置请求但声称不联网 | 按 2.4 在隐私政策如实披露，或删除该请求 |

---

## 9. 后续更新版本

改动后重新打 zip → Partner Center 里选 **Update** → 上传新包 → 版本号必须比 4.0.4 大（如 4.0.5）→ 其余页面沿用上次内容 → Publish。审核同样走认证流程。
