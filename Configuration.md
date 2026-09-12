# 配置

配置来自程序同目录的 `.env` 或进程环境变量。进程环境变量优先；真实 `.env` 不应提交 Git。

| 变量 | 默认值 | 说明 |
|---|---:|---|
| `LLM_API_KEY` | 无 | 必填，自备密钥 |
| `LLM_BASE_URL` | `https://api.deepseek.com` | OpenAI-compatible API 根地址 |
| `LLM_MODEL` | `deepseek-v4-flash` | 服务商使用的模型名 |
| `LLM_CONTEXT_TOKENS` | `128000` | 模型上下文窗口 |
| `LLM_MAX_OUTPUT_TOKENS` | `4096` | 每次最大输出 |
| `LLM_TEMPERATURE` | `0.85` | 生成温度，范围 0–2 |
| `LLM_TIMEOUT` | `90` | 超时秒数 |
| `HTTP_MAX_BODY_BYTES` | `2097152` | 本地请求体安全上限 |
| `PORT` | 自动选择 | 固定本地端口 |
| `NO_BROWSER` | `0` | `1` 表示不自动开浏览器 |

## 上下文如何处理

游戏没有固定 64 条消息或 180,000 字符上限。它根据 `LLM_CONTEXT_TOKENS` 估算上下文使用量，接近 80% 时把较旧剧情整理成前情提要，保留最近对话；如果服务商仍返回上下文过长错误，会强制整理并重试一次。

不同服务商的分词方式不同，估算值并不等同于真实 token 计数。切换模型时，应查阅服务商文档并更新上下文与输出配置。

`HTTP_MAX_BODY_BYTES` 只保护本地服务器的内存，不代表模型能力。大型模组需要同时满足这个安全上限和模型真实上下文窗口。
