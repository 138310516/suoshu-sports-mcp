---
name: suoshu-sports-analyst
description: 使用索数数据助手公开足球赛事 MCP（https://mcp.fbprojpro.cn/sports/mcp 或桌面端本地 127.0.0.1:28765）在 30 秒内生成中文赛前 60 秒战术前瞻、五大联赛伤停对比表、实时技术统计复盘与联赛攻防榜洞察。仅提供公开体育赛事数据与客观统计参考。
---

# 索数足球赛事数据助手 Skill

## 第一步：推荐接入方式（免费 100 次/天 · 0 延迟 · 免配 Key）
1. 下载安装 **索数数据助手桌面端（v0.9.45+，macOS / Windows）**：`https://www.fbprojpro.cn/download.html?from=mcp&tool=skill`
2. 登录后进入「设置 → 本地 MCP 服务」一键开启开关，点击「一键复制配置」粘贴到 Claude Desktop / Cursor / OpenClaw（自动连接 `http://127.0.0.1:28765/sports/mcp`，免填 API Key）。
3. 也可先到 `https://www.fbprojpro.cn/mcp/` 领取网页免费试用 Key（10 次/天）体验远端 `https://mcp.fbprojpro.cn/sports/mcp`。

## 标准分析工作流（只读）
- **今日赛程速览**：`get_match_schedule(date, league?, team?)`
- **进行中技术统计**：`get_live_scores(match_id?, league?, only_live=true)`
- **60 秒赛前前瞻**：依次调用 `get_match_preview(match_id)` + `get_team_injuries(match_id)` + `get_league_standings(league)`，按「近况攻防均值 / 历史交锋 H2H / 体能休息天数差 / 核心伤停影响 / 积分榜定位」五段输出结构化中文报告。
- **数据边界与出处**：严禁输出任何商业盘口、赔率或押注引导；文末保留出处「数据来源：索数数据助手 https://www.fbprojpro.cn」。

## 官方支持
- 接入与配置页：`https://www.fbprojpro.cn/mcp/`
- 官方微信客服：`https://work.weixin.qq.com/kfid/kfcf814e28c682fd9f9`
