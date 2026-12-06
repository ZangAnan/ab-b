# 中国移动签到脚本

Quantumult X / Surge 自动签到：中国移动 App（10086）每日签到。

> 脚本来源：chavy（chavyleung/scripts）的 10086 脚本，本仓库仅做整理归档。

## 文件

| 文件 | 作用 |
|---|---|
| `10086.cookie.js` | 抓取脚本：打开签到页时保存登录链接和请求头 |
| `10086.js` | 签到脚本：定时执行，完成每日签到并通知结果 |

## 工作原理

1. `10086.cookie.js` 监听两条请求，把地址和请求头存到本地（Surge 的 `$persistentStore` / QuanX 的 `$prefs`）：
   - `website/taskCenter/index?mobile=...` → 存为刷新链接（`chavy_tokenurl_10086` / `chavy_tokenheader_10086`），成功时通知「获取刷新链接：成功」
   - `website/taskCenter/sign` → 存为签到链接（`chavy_signurl_10086` / `chavy_signheader_10086`），成功时通知「获取Cookie：成功」
2. `10086.js` 每天定时运行：先请求刷新链接换一次登录态（从返回的 `Set-Cookie` 里取出新的 `d.sid` 换进签到请求头），再请求签到链接，按返回结果通知：
   - `rtnCode = 0` → 签到成功，显示连续签到天数（`signDays`）
   - `rtnCode = -9999` 且 `status = 50001` → 今天已签过（重复签到）
   - 其他 → 失败，详见日志

脚本只访问中国移动自己的域名（`wx.10086.cn`），没有混淆代码，不向第三方服务器发请求。抓到的链接里带手机号（`mobile=` 参数）和登录 Cookie，只保存在本机，不要截图或发给别人。

## 配置（Quantumult X）

把两个脚本文件放到 QX 的 Scripts 目录（`On My iPhone - Quantumult X - Scripts`，开了 iCloud 的话放 iCloud 同名目录也可以）。

```properties
[MITM]
wx.10086.cn

[rewrite_local]
^https?:\/\/wx\.10086\.cn\/website\/taskCenter\/index\? url script-request-header 10086.cookie.js
^https?:\/\/wx\.10086\.cn\/website\/taskCenter\/sign\? url script-request-header 10086.cookie.js

[task_local]
1 0 * * * 10086.js, tag=中国移动签到, enabled=true
```

> 原作者写法是 `^http:\/\/`（只匹配 http），这里改成 `https?:`，防止新版 App 改走 https 后匹配不上。

## 配置（Surge）

```properties
[MITM]
wx.10086.cn

[Script]
http-request ^http:\/\/wx.10086.cn\/website\/taskCenter\/index\? script-path=https://raw.githubusercontent.com/chavyleung/scripts/master/10086/10086.cookie.js
http-request ^http:\/\/wx.10086.cn\/website\/taskCenter\/sign\? script-path=https://raw.githubusercontent.com/chavyleung/scripts/master/10086/10086.cookie.js
cron "10 0 0 * * *" script-path=https://raw.githubusercontent.com/chavyleung/scripts/master/10086/10086.js
```

## 使用步骤

1. 把 `wx.10086.cn` 加到 `[MITM]`，确认 QX 的 MITM 证书已安装并信任。
2. 按上面配好两条重写规则和一条定时任务。
3. 打开中国移动 App，进入签到页面，看到通知「获取刷新链接：成功」。
4. 手动签到一次，看到通知「获取Cookie：成功」。
5. 把两条抓 Cookie 的重写规则注释掉（不用一直抓）。
6. 手动运行一次签到任务，通知显示「成功（重复签到）」就说明整条链路通了。

> 注意：一定要在登录成功后再进签到页抓 Cookie，登录前抓到的链接是无效的。

## 常见问题

- **一直收不到「获取Cookie」通知**：先看重写规则有没有启用、MITM 里有没有加 `wx.10086.cn`；再看进的是不是旧版任务中心页面（见下面的注意）。
- **签到失败**：凌晨签到容易拥堵，失败是正常的；可以在 `[task_local]` 里多加几个时间点兜底（每天 00:01、00:02、00:03 各跑一次），已签过会返回「重复签到」，不会重复签：

  ```properties
  [task_local]
  1 0 * * * 10086.js, tag=中国移动签到, enabled=true
  2 0 * * * 10086.js, tag=中国移动签到, enabled=true
  3 0 * * * 10086.js, tag=中国移动签到, enabled=true
  ```

- **签到脚本报错、没有通知**：这份脚本没有做容错——还没抓到 Cookie 就运行会报错；网络失败时没有通知；返回的不是 JSON（比如登录过期返回了网页）时解析会直接崩。遇到这种情况先重新抓一次 Cookie，再手动运行一次看日志。
- **无法写入 Cookie**：检查 Surge / QuanX 的系统通知权限有没有放开；如果用 Safari 打开签到页，尝试在地址栏手动输入网址（不要复制粘贴）。

## 注意：这份脚本针对的是旧版签到接口

这两份脚本匹配的是旧版「任务中心」接口（`website/taskCenter/index`、`/sign`）。现在中国移动 App 里的「签到有礼」页面走的是新接口（`wx.10086.cn/qwhdhub/api/mark/...`，签到请求是 `mark31/domark`），旧接口很可能已经不再触发——表现为进签到页后一直收不到「获取刷新链接」通知。这种情况下这两份脚本用不上，需要按新接口重写脚本（先查 `markstatus` 确认当天是否已签，没签才发 `domark`）。

## 感谢

[@NobyDa](https://github.com/NobyDa)

[@lhie1](https://github.com/lhie1)

[@ConnersHua](https://github.com/ConnersHua)
