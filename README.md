# AutoForge

AutoForge 是一个实验性的 Python MCP 工具生成器。它用大模型选题、生成代码和测试，根据 pytest 结果尝试修复，再生成 MCP 接口并执行 Ruff 检查。

**[查看实际运行记录](factory_report.md)** · [实现说明](IMPLEMENTATION_GUIDE.md) · [工程规则](RULES.md)

以 SyncSweep 为例，报告记录了多次失败和一次交付，交付记录标注 26 项测试全部通过。仓库提供生成器源码和运行记录，未附 SyncSweep 成品。

## 运行前

- 生成器调用模型时**需要密钥**，生成和修复都会消耗 token。[工程规则中的免密钥要求](RULES.md)针对生成的工具。
- 程序会自动安装依赖并运行生成的代码和测试。测试子进程会继承环境变量，包括已加载的模型密钥。请使用**独立的测试环境和限额密钥**，避免放入其他凭据或重要文件。Python 虚拟环境只隔离依赖。
- 请先**备份已有结果**。重复交付同名项目时，程序会替换 `delivered/` 下对应的目录。

## 本地运行

准备 Python 3.12 或更高版本，以及兼容 OpenAI Chat Completions 的模型服务。在 Windows PowerShell 的仓库根目录运行以下命令。

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

在 macOS 或 Linux 上，虚拟环境的激活命令为 `source .venv/bin/activate`。

在项目根目录创建 `.env`，填入自己的密钥、服务地址和模型名。请按下方大小写填写，尤其是区分大小写的系统。[模型客户端](engine/llm_client.py)读取的前缀为 `AUToforge_`，与 [.env.example](.env.example) 中的全大写前缀有差异。客户端会自动在地址后追加 `/v1/chat/completions`。

```dotenv
AUToforge_LLM_API_KEY=your-key
AUToforge_LLM_BASE_URL=https://api.deepseek.com
AUToforge_MODEL_NAME=deepseek-chat
```

在 [config.yaml](config.yaml) 中按需调整重试次数、测试超时和单项目 token 预算。预算统计依赖服务返回的 `usage.total_tokens`。确认后运行 `python main.py`。

## 查看结果

| 位置 | 内容 |
| --- | --- |
| [factory_report.md](factory_report.md) | 每次尝试的状态、修复次数、耗时和 token 用量 |
| `output/` | 生成中的源码、测试和子项目环境 |
| `delivered/<项目名>/` | 交付后的项目副本，含 `mcp_server.py`、`mcp_config.json` 与 `delivery_summary.json` |

归档后仍需验证 MCP 调用。[调度器](main.py)不会因最终 MCP 预检返回失败或 Ruff 检查未通过而停止归档。接入客户端前，请检查生成的代码、测试和日志，并确认配置中的 `python` 指向装有该工具依赖的解释器。

## 许可证

[MIT](LICENSE)
