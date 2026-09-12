# 开发

## 环境

运行代码需要 Python 3.11+，不依赖第三方包。测试同样使用标准库：

```powershell
python -m unittest discover -s tests -v
```

Windows 打包额外需要 `requirements-dev.txt` 中固定版本的 Pillow 与 PyInstaller：

```powershell
python -m pip install -r requirements-dev.txt
python tools/icon_draw.py
python -m PyInstaller packaging/letters-from-foggart.spec --noconfirm --clean
```

## 提交边界

仓库只接收游戏源码、原创跑团内容、BRP ORC 规则实现、测试、打包和相关文档。禁止提交 `.env`、真实密钥、个人资料、私人聊天、无权分发的第三方模组或任何无关文件。

代码默认 MIT；原创内容默认 CC BY 4.0；明确的 BRP 衍生规则材料受 ORC License 约束。提交前请阅读 `NOTICE.md` 与 `CONTRIBUTING.md`。
