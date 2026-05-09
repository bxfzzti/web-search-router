---
name: web-search-router
description: 统一联网搜索路由——根据目标站点特征自动选择最优工具链，无需人工判断。覆盖日常搜索、页面抓取、反爬处理、微信/Cloudflare 等特殊站点。支持 web_search(DuckDuckGo)、web_fetch、URL-to-Markdown(markdown.new/r.jina.ai)、CDP headless Chrome、Scrapling、Agent Reach 六层降级。
---

# 联网搜索路由 Skill

## 触发

你说任何搜索/查资料/读网页的话都触发。不需要记关键词。

## 一、搜索：多引擎并行

搜信息时，不要只用一个引擎。根据内容特征选最合适的：

```
搜索请求
  │
  ├── 中文实时/国内热点    → CDP 搜百度 (google/baidu)
  ├── 海外/英文/AI/技术    → web_search (DuckDuckGo) 或 CDP 搜 Google
  ├── Twitter/X            → Agent Reach twitter search
  ├── Reddit               → Agent Reach rdt search
  ├── B站                  → Agent Reach bilibili
  ├── 小红书/微博/抖音      → Agent Reach 或 CDP
  └── 不确定/通用          → web_search + CDP Google 双搜
```

**原则：中文/国内信息用百度，海外/技术用 Google，平台原生用 Agent Reach。不要只依赖一个搜索引擎。**

## 二、读 URL：分层降级

```
读已知 URL
  │
  ├── mp.weixin.qq.com        → 直接 CDP @ 3456（已知必拦）
  ├── *.cloudflare WAF        → 直接 CDP @ 3456（已知 403）
  ├── 百度搜索                → CDP @ 3456（高频验证码）
  │
  └── 其他 URL
       → web_fetch
       → 被拦 → markdown.new/URL（新闻/博客首选）
       → 被拦 → r.jina.ai/URL（备选）
       → 被拦 → CDP @ 3456（最后防线）
```

## 三、深度爬取：CDP 和 Scrapling 平级

二者互补，按需选择：

| 场景 | 用 CDP | 用 Scrapling |
|---|---|---|
| 读单个页面 | ✅ 首选 | ❌ 太重 |
| 批量抓取多个页面 | ⚠️ 串行慢 | ✅ 并发+Spider |
| 网站结构复杂/需自适应定位 | ❌ | ✅ 自适应选择器 |
| Cloudflare Turnstile | ✅ 能过 | ✅ 也能过 |
| Python 数据分析集成 | ❌ | ✅ 原生 |
| 启动成本 | 0（服务常驻） | 需 Python 3.10+ |

**规则：单页读用 CDP，批量抓用 Scrapling。**

## 四、工具速查

| # | 工具 | 命令 | 场景 |
|---|---|---|---|
| 1 | web_search | 系统内置 | 海外/英文/技术搜索 |
| 2 | web_fetch | 系统内置 | 公开页面 |
| 3 | markdown.new | `curl https://markdown.new/URL` | 新闻/博客 |
| 4 | r.jina.ai | `curl https://r.jina.ai/URL` | 备选 |
| 5 | CDP Google/Baidu | `curl localhost:3456/new?url=...` | 搜索/反爬/微信 |
| 6 | Scrapling | Python scrapling 库 | 批量爬取/自适应 |
| 7 | Agent Reach | agent-reach CLI | Twitter/Reddit/B站/小红书 |

## 五、CDP 速查

```bash
# 读页面
TID=$(curl -s "http://localhost:3456/new?url=URL_ENCODED" | python3 -c "import sys,json;print(json.load(sys.stdin)['targetId'])")
sleep 3
curl -s -X POST "http://localhost:3456/eval?target=$TID" -H "Content-Type: text/plain" -d 'document.body.innerText.substring(0,5000)'

# 搜 Google
curl -s "http://localhost:3456/new?url=https://www.google.com/search?q=KEYWORD"

# 搜百度
curl -s "http://localhost:3456/new?url=https://www.baidu.com/s?wd=KEYWORD"
```

CDP 常驻（3456/9222），开机自启。

## 六、Agent Reach 速查

```bash
export PATH="$HOME/.local/share/uv/python/cpython-3.12.13-macos-aarch64-none/bin:$PATH"
agent-reach install --channels=twitter,weibo,xiaohongshu,douyin  # 首次
```
