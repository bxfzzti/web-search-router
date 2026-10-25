# web-search-router

> 一个 Skill，解决 AI Agent 所有联网问题。

**7 个工具，4 个 Skills，1 个决策树。** 你说要什么，Agent 自动选最优工具链。

## 为什么需要这个

默认的 AI Agent 联网工具一堆问题：
- `web_search` 绑死一个搜索引擎，挂了就瞎
- `web_fetch` 遇微信/Cloudflare 必死
- 翻墙工具只管浏览器，服务器端请求不走
- 不知道该用搜索 API 还是爬虫还是浏览器

这个 Skill 把 7 个工具的路由逻辑写死了，Agent 不用思考"用哪个"，直接按规则执行。

## 安装

```bash
# 把 SKILL.md 放到你的 Agent skills 目录
cp SKILL.md ~/.openclaw/workspace/skills/web-search-router/

# 需要的基础设施（一次性配置）
# 1. CDP headless Chrome（开机自启）
# 2. ClashX/翻墙工具（系统代理或增强模式）
# 3. Python 3.10+（Scrapling 需要）
# 4. Node.js 22+（CDP proxy 需要）
```

## 架构

```
你说"搜/查/读/看 XX"
        │
        ├── 搜信息
        │     ├── 中文/国内 → CDP 百度
        │     ├── 海外/技术 → CDP Google
        │     └── 平台原生 → Agent Reach (Twitter/B站/小红书)
        │
        └── 读 URL
              ├── 微信 → CDP（已知必拦）
              ├── Cloudflare → CDP（已知403）
              └── 其他 → web_fetch → markdown.new → r.jina.ai → CDP
```

## 工具矩阵

| 层 | 搜 | 看 | 抓 |
|---|---|---|---|
| 通用 | CDP Google/百度 | web_fetch | Scrapling |
| 加速 | — | markdown.new / r.jina.ai | — |
| 平台 | Agent Reach | Agent Reach | CDP @ 3456 |

## 依赖的 Skills

- **Web Access** — 通用联网哲学
- **web-search-router**（本项目）— 环境特化路由
- **Scrapling** — Python 爬虫框架
- **Agent Reach** — Twitter/B站/小红书

## 设计哲学

我们遵循 Web Access 的核心理念：
1. 不给 Agent 写步骤，写策略哲学
2. 补充必要的事实说明（惰性知识）
3. 通过已知站点行为表跳过无效工具

## License

MIT
