# 索数足球公开赛事数据 MCP（Suoshu Sports MCP）

> 面向 Claude Desktop / Cursor / OpenClaw / 阿里云百炼 / 扣子（Coze）/ Dify 的中文公开足球赛事数据只读 MCP 服务（Streamable HTTP），由海南索数科技有限公司（[索数数据助手](https://www.fbprojpro.cn)）官方提供。

- **足球公开赛事数据端点（主推）**：`https://mcp.fbprojpro.cn/sports/mcp`（5 个只读 Tool）
- **中国官方公开开奖数据端点（独立隔离）**：`https://mcp.fbprojpro.cn/lottery/mcp`（2 个只读 Tool，仅供公开历史信息查询与客观描述性统计）
- **官方接入与试用领 Key 页**：`https://www.fbprojpro.cn/mcp/`
- **官方微信客服 / AI 工具内测群**：`https://work.weixin.qq.com/kfid/kfcf814e28c682fd9f9`

---

## 两种免费接入方式

| 维度 | 网页免费试用 Key | 索数数据助手桌面端（推荐 · v0.9.45+） |
|---|---|---|
| 配置方式 | 网页领 Key 后手动填入 Header | **设置页一键开启本地 MCP，免配 Key 一键复制 JSON** |
| 每日免费额度 | 10 次 / 天 | **100 次 / 天（免费升级 10 倍）** |
| 进行中比分实时性 | 2 分钟缓存延迟 | **0 延迟实时技术统计** |
| 伤停与统计深度 | 每队前 3 条 / 近 30 期 | **完整伤停列表 / 近 200 期历史分布** |
| 桌面端专属能力 | 纯文本 | **置顶悬浮比分小窗 + 交互式走势图 + 协议一键唤起** |

### 方式一：安装客户端免密钥一键直连（推荐，100 次/天 · 0 延迟）
1. 下载安装 **索数数据助手桌面端（macOS / Windows）**：`https://www.fbprojpro.cn/download.html?from=mcp&tool=github`
2. 登录后进入「设置 → 本地 MCP 服务」开启开关（仅绑定本机回环 `127.0.0.1:28765`，密钥绝不写入配置文件）。
3. 将以下配置粘贴至 Claude Desktop / Cursor / OpenClaw：

```json
{
  "mcpServers": {
    "suoshu-sports": {
      "url": "http://127.0.0.1:28765/sports/mcp"
    }
  }
}
```

### 方式二：网页免费试用 Key 远端直连（10 次/天）
前往 `https://www.fbprojpro.cn/mcp/` 免费生成试用 Key（`ss_web_...`）：

```json
{
  "mcpServers": {
    "suoshu-sports": {
      "transport": "streamable_http",
      "url": "https://mcp.fbprojpro.cn/sports/mcp",
      "headers": {
        "Authorization": "Bearer <你的试用 Key>"
      }
    }
  }
}
```

---

## 全部只读 Tool 列表（`readOnlyHint: true`）

### 足球公开赛事模块（`/sports/mcp`）
1. `get_match_schedule`：按日期、中文联赛名、球队查全球足球赛程与状态
2. `get_live_scores`：查进行中比赛实时比分、控球率、射门/射正、角球、红黄牌与关键事件
3. `get_match_preview`：查双方近 10 场主客场攻防均值、近 6 次历史交锋 H2H 与体能休息天数差
4. `get_team_injuries`：查最新公开伤病与停赛名单（含中文伤停原因）
5. `get_league_standings`：按中文联赛名查积分榜、进失球、净胜球与近 5 场走势

### 官方公开开奖模块（`/lottery/mcp`，按需独立接入）
6. `get_lottery_results`：查询国家福彩/体彩官方历史开奖公告（双色球、大乐透、福彩3D、排列三/五、快乐8、七星彩、七乐彩）
7. `get_lottery_stats`：查询客观历史频次、遗漏期数、奇偶比、大小比、和值与区间分布统计

---

## 合规声明
本服务所有工具均为只读公开数据查询，足球模块仅输出客观赛程、实时技术统计、历史交锋与公开伤停，不含任何商业盘口或预测引导；开奖模块仅提供国家依法发行的官方公开历史开奖信息整理与客观描述性统计，不构成任何商业或决策建议。

## License
MIT License · © 2026 海南索数科技有限公司（琼ICP备2026017830号）
