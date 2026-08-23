# DeepSeek + Ox Alpha

在 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（`dsh`）中接入
[OpenRouter](https://openrouter.ai) 上的 **Ox Alpha**（`stealth/ox-alpha`）推理模型，并设为默认模型。

## 这是什么

- **DeepSeek Harness（`dsh`）**：基于 cordis 插件体系的编码 Agent 运行环境，支持 `web` / `headless` / `tui` 三种形态。
- **Ox Alpha**：OpenRouter 上的 stealth（匿名）推理模型，专为编码、长程 agentic 工作和生产负载设计。
- **本项目做的事**：通过 `dsh` 内置的 `@deepseek-ai/dsh-llm-pi-ai` 适配器，把 Ox Alpha 注册为一个可选的模型 provider，并设为默认模型。**纯配置，无需改代码、无需装新插件。**

## 模型信息

| 项 | 值 |
|---|---|
| 模型 ID | `stealth/ox-alpha` |
| 显示名 | Ox Alpha |
| 上下文窗口 | 1,048,576（1M） |
| 最大输出 | 131,072（128K） |
| 输入模态 | 文本 + 图片 |
| 推理档位 | `low` / `high` / `max`（默认 `max`） |
| 价格 | 免费 |
| 接口 | OpenRouter（OpenAI 兼容） |

## 目录结构

```
.
├── README.md          # 本说明
├── settings.yaml      # dsh 的 settings 配置（可安全提交，不含密钥）
├── .gitignore         # 排除密钥 / 本地文件
└── LICENSE            # MIT
```

## 快速开始

### 1. 准备 dsh

```bash
# 通过 pnpm dlx 运行（首次会自动初始化 ~/.dsh）
pnpm dlx @deepseek-ai/dsh@0.1.1-rc.2 web
```

### 2. 获取 OpenRouter API Key

1. 登录 [openrouter.ai](https://openrouter.ai)
2. 打开 <https://openrouter.ai/settings/keys>，创建一个 Key（格式 `sk-or-v1-...`）

### 3. 设置环境变量

把下面这行写进 `~/.zshrc`（或 `~/.bashrc`），把 `sk-or-v1-...` 换成你的真实 Key：

```bash
export OPENROUTER_API_KEY="sk-or-v1-在此粘贴你的密钥"
```

然后使其生效：

```bash
source ~/.zshrc
```

> 也可以不写进 shell 配置，而是写进 `~/.dsh/.credentials.yaml`（该文件已被 `.gitignore` 排除）：

```yaml
version: 1
refs:
  OPENROUTER_API_KEY: sk-or-v1-...
```

### 4. 应用配置

把本仓库的 `settings.yaml` 内容合并进 `~/.dsh/settings.yaml`（保留其中的 `llm-pi-ai` 和 `agent-default-model` 两段即可）。

### 5. 启动

```bash
dsh web
# 或
pnpm dlx @deepseek-ai/dsh@0.1.1-rc.2 web
```

打开后默认模型即为 **Ox Alpha**，也可以在模型选择器中切换推理档位（Low / High / Max）。

## 配置说明

`settings.yaml` 的核心内容：

```yaml
llm-pi-ai:
  providers:
    openrouter-ox:
      displayName: OpenRouter Ox Alpha
      apiKeyEnv: OPENROUTER_API_KEY   # 密钥引用名，不是密钥本身
      api: openai-completions
      baseURL: https://openrouter.ai/api/v1
      models:
        - id: stealth/ox-alpha
          name: Ox Alpha
          contextWindow: 1048576
          maxTokens: 131072
          input: [text, image]
          reasoningEfforts:
            low: low
            high: high
            max: max

agent-default-model:                # 可选：设为默认模型
  provider: openrouter-ox
  model: stealth/ox-alpha
```

字段说明：

- `apiKeyEnv`：指向环境变量的**名字**。密钥只通过环境变量或 `~/.dsh/.credentials.yaml` 提供，永不写进配置文件。
- `contextWindow` / `maxTokens`：来自 OpenRouter 官方模型元数据。
- `input: [text, image]`：声明支持文本与图片输入。
- `reasoningEfforts`：声明可选的推理强度（`low` / `high` / `max`），与 OpenRouter 公布的 `supported_efforts` 一致。

## 安全须知

- `settings.yaml` 只包含密钥的**引用名**，不含真实密钥，可以放心提交。
- **不要提交**：`~/.zshrc`、`~/.dsh/.credentials.yaml`、`~/.dsh/.env` 或任何包含真实 `sk-or-v1-...` 的文件。
- 如需在仓库里放示例，使用占位符（如 `sk-or-v1-在此粘贴你的密钥`）。

## 其它模型

Ox Alpha 通过 OpenRouter 提供。如果以后想加更多 OpenRouter 模型，只需在 `providers.openrouter-ox.models` 下追加条目，例如：

```yaml
        - id: 其它模型id
          name: 其它模型显示名
          contextWindow: 200000
          maxTokens: 32768
```

## License

[MIT](./LICENSE)
