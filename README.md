# wdstv-updates

Wdstv Software 的**更新清单**仓库（只含 JSON 清单；不含 APK、不含密钥、不含网站代码）。

- 线上仓库：https://github.com/Steven-mcCN/wdstv-updates （公开，默认分支 `main`）
- 规范全文：`C:\Users\herob\WorkBuddy\Wdstv软件-版本号与联网更新规范.md`
- 本地清单校验：`C:\Users\herob\WorkBuddy\2026-12-19-17-50-24\tools\validate_manifest.py`
- 线上源检查：`C:\Users\herob\WorkBuddy\2026-12-19-17-50-24\tools\check_update_source.py`
- 应用登记表：`C:\Users\herob\WorkBuddy\2026-12-19-17-50-24\tools\registry.json`（`updateSource` 保存 owner/repo/端点模板）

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

实测（2026-12-26）InfinityFree 对非浏览器请求的 JSON / APK / HTML / PHP 返回 `/aes.js` 挑战页，App 无法直接读取；因此清单托管到独立静态源（GitHub 公开仓库 + jsDelivr 主 / raw 备），APK 下载仍交给系统浏览器访问 `https://wdstv.wuaze.com/downloads/...`。

## 首次启用

本地目录已 `git init -b main` 并完成首次提交（`init: 7 baseline update manifests (schema v1)`），`.git` 为本地仓库，尚未推送。

1. 用户在已打开的 Edge 登录 GitHub（账号 `Steven-mcCN`）。
2. 在该账号下创建公开仓库 `wdstv-updates`：不勾选 Add a README / .gitignore / license（保持空仓库，避免首次 push 冲突）。
3. 推送本目录（需要本机完成 GitHub 身份验证；也可由官网 Agent 用已登录浏览器上传 `README.md` 与 `updates/*.json`）：

   ```bash
   cd C:\Users\herob\WorkBuddy\wdstv-updates
   git remote add origin https://github.com/Steven-mcCN/wdstv-updates.git   # 已存在 origin 则跳过
   git push -u origin main
   ```

4. 检查线上两个端点（7 个 appId × 2 = 14 个端点）是否全部可直连、可解析、校验通过且与本地一致：

   ```powershell
   python C:\Users\herob\WorkBuddy\2026-12-19-17-50-24\tools\check_update_source.py
   python C:\Users\herob\WorkBuddy\2026-12-19-17-50-24\tools\check_update_source.py --purge   # 先触发 jsDelivr 刷新再查
   ```

   全部 PASS 才算更新源就绪。`--purge` 通过 `https://purge.jsdelivr.net/gh/Steven-mcCN/wdstv-updates@main/updates/<appId>.json` 刷新缓存。

App 端固定两个地址（写在各 App 唯一的 `UPDATE_ENDPOINTS` 常量里，按顺序回退）：

- 主：`https://cdn.jsdelivr.net/gh/Steven-mcCN/wdstv-updates@main/updates/<appId>.json`
- 备：`https://raw.githubusercontent.com/Steven-mcCN/wdstv-updates/main/updates/<appId>.json`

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

   推送后浏览器访问 `https://purge.jsdelivr.net/gh/Steven-mcCN/wdstv-updates@main/updates/<appId>.json` 触发刷新（或直接跑 `check_update_source.py --purge`）。

5. 跑 `check_update_source.py` 确认全部 PASS；再打开 `https://wdstv.wuaze.com/` 确认页面正常（无需测试下载）。
