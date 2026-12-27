# Game On Rebuild · 北京时间赛程

网球、F1、电竞、足球的赛程，手机一屏看完。部署在 GitHub Pages：https://zxy8125ss.github.io/game-on-rebuild/

## 与原版的关系

- 原版 [Game-On](https://github.com/zxy8125ss/Game-On) 负责数据：结构化接口 + Gemini 整理 + Claude 复核双轨更新。
- 本站只做展示层，每天两次（北京时间 07:28 / 16:28）同步原版的 `data/schedule.json`，同步前校验条数与更新时间，异常拒绝覆盖。不重复抓取、不需要任何密钥。

## 本站做的事

- 下一场焦点战 + 开赛倒计时，今晚/明天/本周按日分组，全部北京时间。
- 按项目筛选（足球/网球/F1/电竞），进行中状态、赛果、直播渠道一并显示。
- 每场可「加到日历」下载 .ics；可回看更早赛果。
- PWA：可添加到主屏幕，Service Worker 预缓存外壳、赛程数据离线可看（stale-while-revalidate），旧缓存自动清理。
- 数据更新时间常驻页眉，超过 30 小时未更新会变色提醒。

## 目录

| 路径 | 作用 |
|---|---|
| `index.html` | 整个网页（样式与逻辑内联，无构建） |
| `data/schedule.json` | 同步自原版的赛程数据 |
| `sw.js` | 离线缓存 |
| `manifest.webmanifest` / `icon.svg` | PWA 安装信息 |
| `.github/workflows/sync-data.yml` | 每日同步任务 |

## 日常使用

- 网页上的「刷新」重新读取最新数据；想立刻同步，到 Actions → 同步赛程数据 → Run workflow。
- iPhone：Safari 打开网址 → 分享 → 添加到主屏幕。
