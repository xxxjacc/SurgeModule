# SurgeModule

自用 Surge 模块集合。

## 模块列表

| 模块 | 说明 | 一键安装 |
| --- | --- | --- |
| `MeiTu-AdBlock.sgmodule` | 美图秀秀去广告（抓包实证版）。只封 `meiba.com` 广告域，不碰 `meitu.com`，与会员解锁脚本零冲突 | [安装](https://raw.githubusercontent.com/xxxjacc/SurgeModule/main/MeiTu-AdBlock.sgmodule) |
| `XWebAds.sgmodule` | X（Twitter）Web 去广告 | [安装](https://raw.githubusercontent.com/xxxjacc/SurgeModule/main/XWebAds.sgmodule) |
| `ForwardWidgetFilter.sgmodule` | 转发小组件过滤 | [安装](https://raw.githubusercontent.com/xxxjacc/SurgeModule/main/ForwardWidgetFilter.sgmodule) |

## MeiTu-AdBlock 说明

依据 2026-12-10 Surge 抓包（72 条请求）分析：

- 72 条请求中 60 条（83%）命中 `meiba.com`，是美图自建的 AdUI SDK 8.9.10
  - `adui.meiba.com/lua/advertv4/{getsetting,sync_load,async_load}.json` — 拉广告，单次响应可达 383KB
  - `adui.meiba.com/lua/report/report.json` — 曝光上报，请求体含 `gdt / baidu / toutiao / pangle / topon / max / admob / xiaomi / sealadx / liftoff`
  - `rb-tg.meiba.com/plain`、`drb.meiba.com/plain` — 加密点击/曝光上报
- 规则策略
  - `adui.meiba.com` → `REJECT`，广告直接无法下发，第三方联盟素材请求自然不再发出
  - `*.meiba.com` → `REJECT-TINYGIF`，上报静默吞掉，避免 SDK 反复重试耗电
  - 附带拦截神马广告素材域与携程落地页监测
- **安全边界**：绝不添加 `DOMAIN-SUFFIX,meitu.com`。会员解锁脚本 MITM 的 `api.xiuxiu.meitu.com`、`h5.xiuxiu.meitu.com`、`api.posters.meitu.com`、`api-sub.meitu.com` 都在主域下，整域 REJECT 会因规则优先级高于 MITM 而导致脚本失效、App 白屏。`api.account.meitu.com`（账号白名单）同样不可拦截。

## 用法

Surge → 模块 → 右上角 `+` → 粘贴上面的「安装」链接。
