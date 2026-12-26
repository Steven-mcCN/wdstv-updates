# wdstv-updates

Wdstv Software 的**更新清单**工作副本（不含 APK、不含密钥、不含网站代码）。

- 规范全文：`C:\Users\herob\WorkBuddy\Wdstv软件-版本号与联网更新规范.md`
- 校验脚本：`C:\Users\herob\WorkBuddy\2026-12-19-17-50-24\tools\validate_manifest.py`
- 应用登记表：`C:\Users\herob\WorkBuddy\2026-12-19-17-50-24\tools\registry.json`

## 目录

```text
wdstv-updates/
  README.md
  updates/
    qing-toolbox.json
    duanwang-buquan.json
    watch-assistant-phone.json
    watch-assistant.json
    watch-games.json
    watch-adb-settings.json
    watch-settings-launcher.json
```

每个 `appId` 一份清单；`watch-games-watchadb.apk` 是 `watch-games` 的短文件名兼容包，没有独立清单。

## 为什么不在 wdstv.wuaze.com

实测（2026-12-26）InfinityFree 对非浏览器请求的 JSON / APK / HTML / PHP 返回 `/aes.js` 挑战页，App 无法直接读取；因此清单托管到独立静态源（推荐 GitHub 公开仓库 + jsDelivr 主 / raw 备），APK 下载仍交给系统浏览器访问 `https://wdstv.wuaze.com/downloads/...`。

## 首次启用（待用户确认 GitHub 账号/仓库名后执行）

```bash
cd C:\Users\herob\WorkBuddy\wdstv-updates
git init -b main
git add .
git commit -m "init update manifests"
git remote add origin https://github.com/<owner>/wdstv-updates.git
git push -u origin main
```

App 端固定使用两个地址（按顺序回退）：

- `https://cdn.jsdelivr.net/gh/<owner>/wdstv-updates@main/updates/<appId>.json`
- `https://raw.githubusercontent.com/<owner>/wdstv-updates/main/updates/<appId>.json`

若改用对象存储，只需覆盖上传 `updates/` 下的同名 JSON，并把对应 HTTPS 地址填入各 App 的 `UPDATE_ENDPOINTS`。

## 每次发版

1. 先完成用户调试验收与 APK 上传（网站上传流程见 `C:\Users\herob\WorkBuddy\Wdstv官网-更新与上传说明.md`）。
2. 只修改自己的 `updates/<appId>.json`（字段说明见规范 §4.3），并同步网站工作区的 `tools/registry.json`。
3. 校验：

   ```powershell
   python C:\Users\herob\WorkBuddy\2026-12-19-17-50-24\tools\validate_manifest.py `
     C:\Users\herob\WorkBuddy\wdstv-updates\updates\watch-games.json `
     --apk C:\Users\herob\WorkBuddy\2026-12-19-17-50-24\site\downloads\watch-games.apk
   ```

4. 提交并推送；使用 jsDelivr 时刷新缓存：

   ```bash
   git add updates/<appId>.json
   git commit -m "release <appId> <versionName>"
   git push
   ```

   推送后浏览器访问 `https://purge.jsdelivr.net/gh/<owner>/wdstv-updates@main/updates/<appId>.json` 触发刷新。

5. 浏览器打开主/备两个清单 URL，确认内容已是新版本；再打开 `https://wdstv.wuaze.com/` 确认页面正常（无需测试下载）。
