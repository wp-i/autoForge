# AutoForge

用大模型生成 Python MCP 工具。从选题、生成代码和测试，到封装 MCP 接口和执行 Ruff 检查，每次尝试都会留下运行记录。

[查看实际运行记录](factory_report.md) · [实现说明](IMPLEMENTATION_GUIDE.md)

## 本地运行

准备 Python 3.12 或更高版本，以及兼容 OpenAI Chat Completions 的模型服务。在 Windows PowerShell 的仓库根目录运行以下命令。

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

在 macOS 或 Linux 上，虚拟环境的激活命令为 `source .venv/bin/activate`。在项目根目录创建 `.env`，填入服务地址、模型名称和自己的密钥。当前[模型客户端](engine/llm_client.py)使用以下拼写。在区分大小写的系统上，请把配置示例中的全大写前缀改为 `AUToforge_`。客户端会在服务地址后追加 `/v1/chat/completions`。

```dotenv
AUToforge_LLM_API_KEY=your-key
AUToforge_LLM_BASE_URL=https://api.deepseek.com
AUToforge_MODEL_NAME=deepseek-chat
```

运行 `python main.py` 启动工厂。生成和修复过程会调用所配置的模型服务；可在 [config.yaml](config.yaml) 调整重试次数、测试超时和每个项目的 token 预算。

## 查看结果

- `output/` 保存生成中的项目和测试。完成交付后，源码及 MCP 配置会复制到 `delivered/<项目名>/`。
- [工厂报告](factory_report.md)记录每次尝试的结果、耗时和消耗。SyncSweep 先后出现过失败和成功交付；该目录由运行产生，当前仓库未附 SyncSweep 成品。
- 工厂使用模型密钥。对生成工具的依赖要求见[工程规则](RULES.md)。

## 许可证

[MIT](LICENSE)
