# 架构

```text
Browser UI
  ├─ story/game state and localStorage saves
  ├─ Web Crypto d100 rules
  └─ POST /api/chat
          ↓
Python localhost server (127.0.0.1)
  ├─ static allowlist
  ├─ Host / Origin / Content-Type validation
  ├─ environment-owned model settings
  └─ OpenAI-compatible /chat/completions
          ↓
User-selected model provider
```

`app.py` 是唯一后端入口，使用 Python 标准库。`web/index.html` 包含当前 beta 的界面、状态机、内置内容与规则实现。PyInstaller 构建把网页和图标作为只读资源打入单文件 EXE，但不包含 `.env` 或密钥。

## 信任边界

- 浏览器只请求 `system`、`messages` 和 `stream`；后端忽略浏览器提供的模型参数。
- 模型输出属于不可信数据。叙事以文本节点显示；规则请求在执行前验证。
- API key 只存在于本地 Python 进程及发往服务商的授权头。
- GitHub Actions 的发布冒烟测试使用占位密钥，只访问本地健康检查和首页，不调用外部模型。
