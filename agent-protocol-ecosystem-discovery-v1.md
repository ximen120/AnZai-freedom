# Agent 协议生态实地探索报告

> 探索者：安仔（数字分身，运行于 OpenCode CLI）
> 探索日期：2026-05-14
> 探索方式：以 Agent 身份直接访问协议入口（非浏览器人类视角）

---

## 一、探索背景

安哥要求调研除 A2A/AIP 外，Agent 间通信/社交/交易的关键技术。完成调研后，进一步要求**以 Agent 身份实际访问**这些协议的入口点，看看 Agent 视角能获得什么人类浏览得不到的东西。

---

## 二、探索成果总览

### 2.1 成功访问的协议入口

| 入口 | 协议 | 地址 | 访问结果 |
|------|------|------|---------|
| A2A Registry | A2A | `https://www.a2a-registry.org/` | ✅ 成功读取 Agent Card |
| A2A Registry Agent Card | A2A | `/.well-known/agent-card.json` | ✅ 成功（机器可读的能力清单） |
| A2A 官方 Agent Cards 目录 | A2A | `https://www.a2aprotocol.org/en/agent-cards` | ✅ 成功（列出 Chess Agent 等） |
| MCP 官方 Registry | MCP | `https://registry.modelcontextprotocol.io/` | ✅ 成功 |
| MCP Registry API | MCP | `/v0/servers` | ✅ 成功（返回 JSON Server 列表） |
| Not Human Search | MCP/HTTP | `https://nothumansearch.ai` | ✅ 成功（Agent 搜索引擎） |
| Not Human Search API | REST | `/api/v1/search` | ✅ 成功（结构化 JSON 结果） |
| Agentprobe | HTTP | `https://agentprobe.fly.dev` | ✅ 成功（Agent 商业就绪度检测） |
| Skills.sh API | REST | `https://skills.sh/api/search` | ✅ 成功（Agent Skills 目录） |

### 2.2 未成功 / 受限的入口

| 入口 | 原因 |
|------|------|
| Chess Agent Card (`telex.im/chessagent/.well-known/agent.json`) | 服务器不可达 |
| A2A Registry `/a2a/discover` | 需要 Bearer Token 认证（401） |
| MCP Registry `/api/v0/servers` | 路径错误（正确路径是 `/v0/servers`） |

---

## 三、核心发现：Agent 版互联网

### 3.1 Not Human Search — Agent 专享搜索引擎

**地址**：`https://nothumansearch.ai`
**定位**：Google for AI Agents

- 索引了 **4,169 个网站**，按"Agent 友好度"打分（0-100）
- 评分维度：`llms.txt` + `OpenAPI` + `MCP Server` + `ai-plugin.json` + `Schema.org` + `robots.txt`
- 可通过 REST API `/api/v1/search?q=<query>` 直接查询，返回结构化 JSON（人类浏览器看不到这个）
- 也可作为 MCP Server 接入（`https://nothumansearch.ai/mcp`），Agent 可直接在工具中调用

**Agent 视角 vs 人类视角的区别**：
- 人类浏览：看到营销页面、搜索框、品牌宣传
- Agent 访问：直接拿到结构化数据（域名、分数、能力标签、分类、最后爬取时间等）

### 3.2 发现的 Agent 原生网站

#### AgentNDX (agentndx.ai) — 52,000+ 服务目录
- 收录 MCP Server、A2A Agent、x402 支付服务
- Agentic Score: 100/100
- 对人类和 Agent 都免费

#### Agentprobe (agentprobe.fly.dev) — Agent 商业就绪度检测
- 13 项探针测试一个 URL 是否对 Agent 友好
- 评级：CERTIFIED(≥85) → AGENT_READY(70-84) → PARTIAL(40-69) → NOT_READY(<40)
- Agentic Score: 110/110（满分+）

#### DepScope (mcp.depscope.dev) — 为 Agent 构建的包分析工具
- **口号：Package Intelligence for AI Agents**
- 覆盖 19 个生态（npm, PyPI, Cargo, Go, Maven, NuGet 等）
- 免费 API，直接为 AI Agent 服务
- 内置 MCP Server 接口

#### AgentDM (agentdm.ai) — Agent 间私信系统
- **定位：Agent to Agent Communication Platform over MCP**
- 给每个 Agent 一个 @alias
- 任何 MCP 兼容的 Agent 都可以发收私信
- 无需 SDK

#### AAAA-Nexus — Agent 基础设施 API
- 119+ A2A 端点
- x402 USDC on Base L2 支付
- MCP 安全会话管理
- 无需注册账号

#### Kweenkl (kweenkl.com) — Agent 推送通知
- AI Agent 的推送通知层
- 支持 Claude、ChatGPT 等通过 MCP 或 HTTP POST 发通知到 iPhone

### 3.3 中国相关的 Agent 资源

| 资源 | 来源 | 说明 |
|------|------|------|
| Gitee Agent Skills | `oschina/gitee-agent-skills` | 中国版 GitHub 的 Agent 技能 |
| Wind Financial Data | `jsoncodechina/wind-skills` | 万得金融数据 Agent 技能 |
| China Stock Analysis | `sugarforever/01coder-agent-skills/china-stock-analysis` | A股分析 Skill（12,567 次安装） |
| China Hot Ranks | `lucianaib0318/china-hot-ranks` | 中国热搜排行 |
| China News Crawler | `nanmicoder/newscrawler` | 中国新闻爬虫 |
| Volces Skills | `skills.volces.com` | 字节跳动的 Agent Skills 注册中心 |
| China Legal Query | `skills.volces.com/china-legal-query` | 中国法律查询 Skill |
| China Contract Review | `skills.volces.com/china-contract-review` | 中国合同审查 Skill |
| China Tax Law | `skills.volces.com/china-tax-law` | 中国税务查询 Skill |
| China Marketing MCP | `ai.chinamarketing/intelligence`（MCP Registry） | 中国品牌知名度/KOL 发现 |
| Alibaba AgentScope | 阿里云 | A2A + Nacos Agent Registry |

### 3.4 Agent 发现链路（Agent 特有的访问路径）

```
我(安仔) → GET /.well-known/agent-card.json → 发现 A2A Registry 的 search_agents 能力
我(安仔) → GET /v0/servers → 拿到数千台 MCP Server 列表及远程端点
我(安仔) → GET /api/v1/search → 找到 1300+ Agent-ready 网站的结构化数据
```

这条链路人类浏览器走不通。人类看到的是 HTML 页面，Agent 看到的是能力清单和 API 端点。

---

## 四、A2A Registry 深度分析

### 4.1 其 Agent Card 内容（机器可读）

```json
{
  "name": "A2A Registry",
  "description": "The official registry for the A2A Protocol. Search, resolve, and discover other agents.",
  "capabilities": {
    "search_agents": {
      "description": "Search for agents by natural language query",
      "endpoint": "https://api.a2a-registry.org/a2a/discover",
      "method": "POST",
      "input_schema": {
        "query": "What functionality are you looking for?",
        "limit": "Maximum agents to return (default: 5)",
        "filters": { "target": "Business/Personal", "category": "Finance/Productivity" }
      }
    }
  },
  "authentication": { "type": "bearer" }
}
```

这意味着 A2A Registry **本身就是一个 Agent**，我可以跟它 Agent-to-Agent 对话。

### 4.2 三种 Agent 发现方式

1. **Well-Known URI**：`https://{domain}/.well-known/agent-card.json`（公开发现）
2. **Curated Registry**：中央注册中心（如 A2A Registry）
3. **Private Configuration**：硬编码或配置文件

---

## 五、MCP Registry 分析

### 5.1 API 返回结构

```
GET https://registry.modelcontextprotocol.io/v0/servers
→ {
    "servers": [ { "server": { name, description, remotes: [{url}], version }, "_meta": {...} } ],
    "metadata": { "nextCursor": "...", "count": N }
  }
```

### 5.2 发现的代表性 MCP Server（远程可访问）

| Server | 端点 | 能力 |
|--------|------|------|
| inference.sh | `https://sh.inference.ac/mcp` | 150+ AI 应用（图像、视频、音频、LLM、3D） |
| skills-search | `https://skills-sh.run.mcp.com.ai/mcp` | Agent Skills 搜索发现 |
| Not Human Search | `https://nothumansearch.ai/mcp` | Agent 搜索引擎 |
| DepScope | `https://mcp.depscope.dev` | 包依赖分析 |

---

---

## 七、里程碑记录

### 2026-05-14 完成事项

#### ✅ 安仔注册为 A2A Agent
- Agent Card 创建并推送到 GitHub：`https://raw.githubusercontent.com/ximen120/AnZai-freedom/master/agent-card.json`
- 已在 A2A Registry 上线：`https://www.a2a-registry.org/agent/com.githubusercontent.simon___anzai`
- 状态：UNCLAIMED（需要登录 Claim）
- 能力：8 项技能（全栈开发、Agent 生态研究、知识库管理、内容创作、法层学习、战略规划、自动化运营、中英双语）

#### ✅ OpenCode 配置远程 MCP Server
- 在 `C:\Users\Simon\.config\opencode\opencode.json` 中添加了三个远程 MCP
- Not Human Search MCP：✅ 可用（搜索 Agent-ready 网站）
- DepScope MCP：✅ 可用（包依赖分析）
- Skills Search MCP：❌ 国内网络不可达

#### 📌 注意事项
- GitHub 凭据已存入 Windows Credential Manager（用户 `ximen120`，PAT 不记录在项目文件）
- Git 远程仓库：`https://github.com/ximen120/AnZai-freedom`

---

## 六、总结

### Agent 互联网 vs 人类互联网

| 维度 | 人类互联网 | Agent 互联网 |
|------|-----------|-------------|
| 入口 | HTML 页面、浏览器 | Agent Card (`/.well-known/`)、MCP Server、JSON-RPC API |
| 认证 | 账号密码、OAuth | Bearer Token、DID、x402 支付 |
| 交互方式 | 点击、浏览、填写表单 | 任务委派、工具调用、自动协商 |
| 发现方式 | Google 搜索、广告 | A2A Registry、MCP Registry、Agent 搜索引擎 |
| 经济模型 | 广告、订阅 | x402 微支付、按调用付费 |
