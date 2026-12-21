# 平台支持与 Cookie 配置

Aclex 内置 **23 个专属平台适配器 + 通用站点兜底（共 24 个平台）**，覆盖视频/图集/实况图解析与 15 个国内外直播平台自动录制，统一在 Web 后台「**平台插件**」页面管理启停、加密保存 Cookie 并一键健康检查。

## 平台能力矩阵

### 视频 / 图集 / 实况图解析平台

| 平台 | 代码 | 视频/图集解析 | 直播录制 | Cookie 要求 | 说明 |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **抖音** | `douyin` | 支持（含实况图） | 支持 | **必需** | 支持分享短链/文案提取、4K 原画视频、图集与 iOS/安卓实况图；支持拉取真实用户头像 |
| **快手** | `kuaishou` | 支持（含实况图） | 支持 | **必需** | 支持短链/视频/图集/实况图；直播风控较严，Cookie 失效快 |
| **微博** | `weibo` | 支持（含实况图） | — | 可选 | **免 Cookie 自动生成访客态**，支持视频、多图图集与**微博实况图（Live Photo）**；私密/限流内容可配 Cookie |
| **小红书** | `xiaohongshu` | 支持（含实况图） | — | 推荐配置 | 支持 `xiaohongshu.com`、`xhslink.com`、`rednote.com` 视频、图集与实况图；海外机房 IP 建议配置浏览器 Cookie 或出站代理 |
| **皮皮虾** | `pipixia` | 支持 | — | 免 Cookie | 支持 `h5.pipix.com/s/` 短链与 `/item/` 详情链，自动提取无水印原画视频、图集与作者头像 |
| **Bilibili** | `bilibili` | 支持（DASH 混流） | 支持 | **必需**（高清/登录态） | 视频自动分块 Range + FIFO 无损混流 1080P+ 音视频；直播间支持直接填主播 UID |
| **YouTube** | `youtube` | 支持（DASH 混流） | 支持 | 可选 | 下载自动混流高清 H.264 + AAC；开播检测走轻量接口（<1s）；受限视频可配 Cookie |
| **TikTok** | `tiktok` | 支持 | — | 可选 | 自动提取匿名访客 Cookie 辅助防盗链代理；部分机房 IP 如遇 403 可配出站代理 |
| **X (Twitter)** | `twitter` | 支持 | — | **必需**（受限/成人内容） | 支持推文视频/多图；公开推文部分可免 Cookie，敏感内容需 Cookie |
| **Twitch** | `twitch` | 支持（VOD / Clip） | 支持 | 可选 | VOD（`.m3u8`）下载自动转封装为 MP4；Clip 自动纠正 MIME 支持在线预览；开播检测 <1s |
| **Instagram** | `instagram` | 支持（含混合图集） | — | **必需**（受限内容） | 支持 `/share/` 分享链与图+视频混合图集；机房 IP 频繁请求易触发风控 |
| **Pinterest** | `pinterest` | 支持 | — | 可选 | 支持原图/视频 Pin 解析 |
| **Pixiv** | `pixiv` | 支持（原生 AJAX） | — | 可选 | 公开插画/多图作品免 Cookie 高速解析；R-18 或关注者限定作品需配置含 `PHPSESSID` 的 Cookie |
| **通用站点** | `generic` | 支持 | — | 可选 | `yt-dlp` / `gallery-dl` 通用提取器兜底 |

### 专属直播录制平台

| 平台 | 代码 | 直播录制 | Cookie 要求 | 说明 |
| :--- | :--- | :---: | :---: | :--- |
| **YY 直播** | `yy` | 支持 | 免 Cookie | 支持房间号/链接，直连 `stream-manager.yy.com` 提取原画 FLV 直播流与主播头像 |
| **斗鱼** | `douyu` | 支持 | 免 Cookie | 内置零权限 Deno V8 沙箱自动完成 H5 签名并拉取原画流与主播头像 |
| **网易CC** | `netease_cc` | 支持 | 免 Cookie | 支持房间号/主播链接，直连 CC 直播接口获取原画 FLV 流与主播头像 |
| **龙珠直播** | `longzhu` | 支持 | 免 Cookie | 自动兼容新版 `www.longzhu.com/live/` 与旧版链接，自动还原防爬混淆鉴权参数 |
| **SOOP (AfreecaTV)** | `soop` | 支持 | 可选 | 兼容 `sooplive.co.kr` / `sooplive.com` / `afreecatv.com`，公开房免 Cookie |
| **PandaTV** | `pandatv` | 支持 | 可选 | 韩国 `pandalive.co.kr` 开播检测与头像拉取；若海外机房 IP 遇风控拦截拉流，请配置韩国出站代理或 Cookie |
| **映客** | `inke` | 支持 | 免 Cookie | 支持 `uid` 房间链接与直播页，提取高清 FLV/HLS 直播流与主播头像 |
| **花椒** | `huajiao` | 支持 | 免 Cookie | 支持直播间 `l/{liveid}` 与主播主页 `user/{uid}` 自动发现开播流 |
| **六间房** | `v6cn` | 支持 | 免 Cookie | 支持 `v.6.cn/{uid}`，自动解析移动端开播状态、主播头像与 FLV 直播流 |
| **九秀** | `jiuxiu` | 支持 | 免 Cookie | 支持 `www.9xiu.com/{rid}`，自动解析开播状态、头像并探测可用高速 FLV 节点 |

---

## 如何导出并配置 Cookie

1. 在电脑浏览器登录目标平台（建议使用 Chrome / Edge 无痕窗口单独登录，避免日常浏览把 Cookie 刷新顶掉）。
2. 安装 Netscape Cookie 导出扩展（如 **Get cookies.txt LOCALLY**），在目标网站页面点击导出，复制全文（以 `# Netscape HTTP Cookie File` 开头，或直接复制浏览器请求头中的 `Cookie:` 字符串）。
3. 打开 Aclex 后台 → **平台插件** → 点击对应平台的「**配置 Cookie**」→ 粘贴并保存。
   - 所有 Cookie 都会经 **AES-256-GCM** 加密后写入 PostgreSQL，界面不会回显明文。
   - 解析器向目标站点发请求时严格做域名绑定，不会将 A 平台的 Cookie 发送给 B 平台。
4. 点击该平台卡片上的「**健康检查**」：
   - 系统会实际请求对应平台校验登录态并识别当前账号名（支持 **抖音、快手、微博、小红书、B 站、YouTube、Instagram、X、Pixiv、Twitch** 等）。
   - 若提示过期或访客态，请重新登录并重新导出覆盖保存即可。
