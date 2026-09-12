# 快速开始

## Windows 预发行包

1. 在 Releases 下载与当前版本对应的 Windows x64 ZIP 和 `SHA256SUMS.txt`。
2. 核对 ZIP 的 SHA-256 校验值。
3. 解压，将 `.env.example` 复制为 `.env`。
4. 至少填写 `LLM_API_KEY`，并确认 `LLM_BASE_URL`、`LLM_MODEL` 和 `LLM_CONTEXT_TOKENS` 与你的服务商一致。
5. 运行 `雾港来信.exe`。

预发行程序未进行代码签名。不要为了运行未知文件而关闭系统安全功能；不确定时请使用源码。

## 从源码运行

需要 Python 3.11+，运行时不依赖第三方包。

```powershell
Copy-Item .env.example .env
python app.py
```

默认地址为 `http://localhost:8731`。如果浏览器没有自动打开，请手动访问该地址。

## 第一次开局

选择内置剧本、导入模组或即兴模式；再选择难度、篇幅、调查员和 0–3 名同伴。点击“开始调查”后，用自然语言描述行动。
