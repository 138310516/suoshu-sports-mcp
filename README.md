# 索数足球公开赛事数据 MCP（Suoshu Sports MCP）

> 面向 **DeepSeek Harness (dsh) / 腾讯 WorkBuddy / Cherry Studio（DeepSeek · Qwen · Kimi） / TRAE / Cursor / Claude Desktop / OpenClaw / 阿里云百炼 / Dify** 的中文公开足球赛事数据只读 MCP 服务（Streamable HTTP），由海南索数科技有限公司（[索数数据助手](https://www.fbprojpro.cn)）官方提供。

- **足球公开赛事数据端点（主推）**：`https://mcp.fbprojpro.cn/sports/mcp`（5 个只读 Tool）
- **中国官方公开开奖数据端点（独立隔离）**：`https://mcp.fbprojpro.cn/lottery/mcp`（2 个只读 Tool，仅供公开历史信息查询与客观描述性统计）
- **官方接入与免费试用领 Key 页**：`https://www.fbprojpro.cn/mcp/`
- **官方微信客服 / AI 工具内测群**：`https://work.weixin.qq.com/kfid/kfcf814e28c682fd9f9`

---

## 两种免费接入方式（强烈推荐方式一，免填 Key 且额度翻 10 倍）

| 维度 | 网页免费试用 Key | 索数数据助手桌面端（推荐 · v0.9.45+） |
|---|---|---|
| 配置方式 | 网页领 Key 后填入请求头 | **设置页一键开启本地 MCP，免填 Key 直接连** |
| 每日免费额度 | 10 次 / 天 | **100 次 / 天（免费升级 10 倍）** |
| 进行中比分实时性 | 2 分钟缓存延迟 | **0 延迟实时技术统计** |
| 伤停与统计深度 | 每队前 3 条 / 近 30 期 | **完整伤停列表 / 近 200 期历史分布** |
| 桌面端专属能力 | 纯文本 | **置顶悬浮比分小窗 + 交互式走势图 + `suoshu://` 一键唤起** |

- 桌面端下载（macOS Apple Silicon 双公证版 / Windows 10·11 一体包）：`https://www.fbprojpro.cn/download.html?from=mcp&tool=github`
- 登录后进入「**设置 → 本地 MCP 服务**」开启开关，本机仅监听回环地址 `http://127.0.0.1:28765/sports/mcp`（自动复用登录态，密钥绝不写入外部配置文件）。
- 若暂不装桌面端，可先到 `https://www.fbprojpro.cn/mcp/` 免费生成网页试用 Key（`ss_web_...`，10 次/天），下方各工具均给出对应配置。

---

## 国人常用 AI 工具保姆级接入指南

### 1. DeepSeek Harness（`dsh`）
DeepSeek Harness 官方内置 `@deepseek-ai/dsh-mcp-client`，通过补丁配置文件挂载（默认路径 `$DSH_HOME/profiles/web/cordis.patch.yml`，也可在 Web UI 的 `Settings → Open configuration file` 打开）：

**方式一：搭配索数桌面端本地直连（推荐 · 100 次/天 · 0 延迟 · 免填 Key）**
```yaml
- insert:
    - id: mcp-suoshu-sports
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: suoshu_sports
        transport: streamable-http
        url: http://127.0.0.1:28765/sports/mcp
```

**方式二：远端网页试用 Key 直连（10 次/天）**
```yaml
- insert:
    - id: mcp-suoshu-sports
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: suoshu_sports
        transport: streamable-http
        url: https://mcp.fbprojpro.cn/sports/mcp
        headers:
          Authorization: Bearer <你的试用 Key>
```
> 保存后重启 DeepSeek Harness，工具即会自动注册到共享工具表中。

---

### 2. 腾讯 WorkBuddy
1. 打开或创建配置文件 **`~/.workbuddy/mcp.json`**（⚠️ 注意目录是 `.workbuddy`，文件名是 `mcp.json` **没有前导点号**；若已有其他服务，请合并进 `mcpServers`）。
2. 写入以下配置：

**方式一：搭配索数桌面端本地直连（推荐 · 100 次/天 · 0 延迟 · 免填 Key）**
```json
{
  "mcpServers": {
    "suoshu-sports": {
      "url": "http://127.0.0.1:28765/sports/mcp"
    }
  }
}
```

**方式二：远端网页试用 Key 直连（10 次/天）**
```json
{
  "mcpServers": {
    "suoshu-sports": {
      "type": "streamable_http",
      "url": "https://mcp.fbprojpro.cn/sports/mcp",
      "headers": {
        "Authorization": "Bearer <你的试用 Key>"
      }
    }
  }
}
```
3. **关键一步**：保存后回到 WorkBuddy 客户端 → 打开 **连接器 / MCP 管理页面** → 找到 `suoshu-sports` 点击 **「信任 (Trust)」**，即可在对话中直接调用！

---

### 3. Cherry Studio（配合 DeepSeek / 通义千问 / Kimi / 豆包 API）
> DeepSeek 官方网页/App 目前暂不支持手动挂载第三方 MCP，国内最顺手的方案是用 **Cherry Studio（或 Chatbox）** 填 DeepSeek API Key + 可视化挂载本 MCP（全程零代码）：

1. 打开 Cherry Studio → **设置 → MCP 服务器 → 添加服务器**。
2. 名称填 `suoshu-sports`，类型选 **`可流式传输的 HTTP (streamableHttp)`**：
   - **本地直连（推荐 · 100 次/天 · 0 延迟）**：URL 填 `http://127.0.0.1:28765/sports/mcp`，请求头留空。
   - **远端试用（10 次/天）**：URL 填 `https://mcp.fbprojpro.cn/sports/mcp`，请求头填 `Authorization=Bearer <你的试用 Key>`。
3. 点击保存并开启开关；回到 DeepSeek / Qwen / Kimi 聊天窗口，在输入框下方勾选 **MCP → `suoshu-sports`** 即可开聊！

---

### 4. TRAE / Cursor / Claude Desktop / OpenClaw
在对应客户端的 MCP 配置文件（如 Cursor `~/.cursor/mcp.json`、TRAE MCP 设置、Claude Desktop `claude_desktop_config.json`）中添加：

**本地直连（推荐 · 100 次/天 · 0 延迟 · 免填 Key）**
```json
{
  "mcpServers": {
    "suoshu-sports": {
      "url": "http://127.0.0.1:28765/sports/mcp"
    }
  }
}
```

**远端试用 Key（10 次/天）**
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

### 5. 阿里云百炼 / Dify（云端智能体平台）
云端平台需使用公网 HTTPS 端点（先在 `https://www.fbprojpro.cn/mcp/` 领取试用 Key，或在桌面端账号下申请长期 Key）：
- **协议类型**：`Streamable HTTP`
- **服务地址**：`https://mcp.fbprojpro.cn/sports/mcp`（公开开奖模块另配 `https://mcp.fbprojpro.cn/lottery/mcp`）
- **鉴权请求头**：`Authorization: Bearer <你的 Key>`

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
