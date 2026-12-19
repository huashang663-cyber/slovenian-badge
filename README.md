# Slovenian Badge 托管仓库

斯洛文尼亚语 A1 圆屏学习机（Waveshare ESP32-S3-Touch-AMOLED-1.75C）的云端托管：
发音音频 + OTA 固件更新清单，通过 GitHub Pages 免费托管。

## 目录

```
assets/audio/m1.mp3 … m6.mp3   # 6 个模块的音频 sprite（400 词 + 800 例句 = 1200 条 clip）
manifest.json                  # OTA 更新清单（固件检查更新时拉取）
index.html                     # 占位首页（Pages 根路径不 404）
.nojekyll                      # 让 Pages 原样提供文件，不走 Jekyll 处理
```

音频格式：MP3、64 kbps CBR、24 kHz、单声道。每条 clip 在 sprite 里的字节偏移
烧在固件里，设备用 HTTP Range 只拉单条 clip 的字节（约 13.6 KB/条），
拉到后缓存到本地，重复播放走本地。

**Range 是硬依赖**：托管必须对 `Range: bytes=a-b` 返回 `206 Partial Content`。
GitHub Pages 实测支持；Cloudflare Pages 不支持（返回整文件 200），不要迁过去。
固件对 200 也有兜底（跳过偏移读），但每次要下整个 2.4–3.3 MB 模块文件，很慢。

## 设备上要填的音频地址前缀

配网页面（板子热点 `SlovenianBadge-XXXX` 的 captive portal）里
「音频地址前缀」一栏填：

```
https://<GitHub用户名>.github.io/<仓库名>/assets/audio/
```

注意：

- **必须以 `/` 结尾**。固件拼接方式是「前缀 + 文件名」直拼
  （`snprintf("%s%s", prefix, "m1.mp3")`），不自动补斜杠；
  少了尾斜杠会拼成 `.../audiom1.mp3`，全部 404 没声音。
- 用户名、仓库名大小写照 GitHub 上的写。
- 填好保存后前缀存在板子 NVS 里，换托管地址重新配网填一次即可，不用刷固件。
- 验证方法：浏览器打开
  `https://<用户名>.github.io/<仓库名>/assets/audio/m1.mp3`
  能下载/播放即通；或 `curl -I -r 0-1023 <该地址>` 看到 `206` 即 Range 正常。

## OTA 更新清单 manifest.json

字段（固件 `ota_update.c` 按此解析）：

| 字段 | 说明 |
|---|---|
| `version` | 固件版本号，如 `"1.0.1"`；设备只在清单版本高于当前版本时提示更新 |
| `url` | 固件 app bin 的下载地址（放 GitHub Releases 附件，不要放进 repo） |
| `sha256` | app bin 的 SHA-256（hex 小写），设备下载后校验，不一致拒绝切换 |
| `size` | app bin 字节数 |
| `notes` | 中文更新说明，显示在设备屏幕上 |
| `content_version` | 内容（词库/音频）版本，独立于固件版本 |

当前清单对齐固件 v1.0.1，`url` 里的 `USERNAME/REPO` 是占位，
建好仓库后替换成真实用户名/仓库名，并把 app bin 作为 Release `v1.0.1` 的附件上传
（附件名与 url 末尾一致：`slovenian-badge-1.0.1.bin`）。

注意：OTA 清单地址在固件里是编译期配置（`CONFIG_BADGE_OTA_MANIFEST_URL`），
配网页改不了。仓库建好后需把该配置改成
`https://<用户名>.github.io/<仓库名>/manifest.json` 并刷一版固件，之后 OTA 才通。
音频前缀不受此限制，配网页填了立刻能用。

## 如何更新

**更新音频**（改发音/加词）：把新的 `m1.mp3`…`m6.mp3` 覆盖 `assets/audio/`，
commit + push，URL 不变，设备下次拉取即新版。注意 clip 字节偏移烧在固件里：
如果 sprite 内部 clip 顺序/时长变了，必须同步更新固件的偏移表并刷机，
只换文件会播错位。已缓存到设备的旧 clip 不会自动失效，必要时在设备上清缓存。

**发布新固件**：
1. 编译出 app bin（不是 merged 整包；OTA 只下 app 分区镜像）。
2. 在 GitHub 建 Release（tag 如 `v1.0.2`），上传 app bin 附件。
3. 改 `manifest.json` 的 `version`/`url`/`sha256`/`size`/`notes`，commit + push。
4. 设备联网检查更新 → 屏幕提示 → 用户确认 → 下载到备用分区 →
   sha256 校验 → 重启切换；新固件启动失败自动回滚旧版。

## 首次发布步骤（仓库建好后）

1. GitHub 新建**公开**仓库（免费版 Pages 要求公开），不要勾选初始化 README。
2. 本地推送：
   ```
   git remote add origin https://github.com/<用户名>/<仓库名>.git
   git push -u origin main
   ```
3. 仓库 Settings → Pages → Source 选 `Deploy from a branch`，
   Branch 选 `main` / `(root)`，保存。等一两分钟站点生效。
4. 按上面验证方法测音频地址与 Range。
5. 板子重新配网（长按 BOOT 3 秒），填音频地址前缀，点单词听发音确认。

公开仓库意味着音频任何人可下载；这是免费托管的代价。
日后商用前需换自有照片并重新授权/生成音频（见工程 audio-hosting.md）。
