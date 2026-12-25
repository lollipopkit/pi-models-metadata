# Pi Model Metadata Extension

[English](./README.md) | 中文

## 安装

```bash
pi install npm:pi-models-metadata
# 自定义 provider base URL 和 API Key
export PIMM_BASE_URL=https://openrouter.ai/api/v1
export PIMM_API_KEY=your_api_key_here
# 然后启动 pi
pi
```

## 可选配置

```bash
# 默认使用 OpenAI Responses API
export PIMM_API_TYPE=openai-responses
# OpenAI Chat Completions 兼容 provider 使用这个
export PIMM_API_TYPE=openai-completions
export PIMM_PROVIDER_NAME=custom-provider-name
# 默认使用 OpenRouter 的模型列表
export PIMM_METADATA_DATA_URL=https://openrouter.ai/api/v1/models
export PIMM_CACHE_TTL_SECONDS=3600
export PIMM_CACHE_DIR=/path/to/cache
export PIMM_SKIP_CACHE=true
```

### 配置文件

扩展也会从 `~/.pi/agent/pi-models-metadata.env` 读取 `PIMM_*` 变量（位于 pi agent
目录，可通过 `PI_CODING_AGENT_DIR` 修改），格式见
[`pi-models-metadata.env.example`](./pi-models-metadata.env.example)。其他 key
会被忽略，真实环境变量优先级高于文件中的值。

```bash
cp pi-models-metadata.env.example ~/.pi/agent/pi-models-metadata.env
chmod 600 ~/.pi/agent/pi-models-metadata.env
```

该文件是明文。如果要把 API key 存在 macOS Keychain 中，不要把 `PIMM_API_KEY`
写进文件，改为在 shell profile 中 export：

```bash
security add-generic-password -a "$USER" -s pi-models-metadata -w  # 交互输入 key
export PIMM_API_KEY="$(security find-generic-password -a "$USER" -s pi-models-metadata -w)"
```

使用 1Password 时，把 key 存为 Password 类条目，用 `op` CLI 读取（1Password 会请求授权当前 shell）：

```bash
export PIMM_API_KEY="$(op read --no-newline op://Dev/pimm-api-key/credential)"
```

扩展不读取项目目录下的 `.env`，否则任意仓库都可以把 provider API key 转发到其他主机。
当前目录的 `.env` 中包含 `PIMM_*` 变量时，扩展会输出 warning。

### 缓存与网络

模型列表和 metadata 默认本地缓存 1 小时。默认缓存目录是
`$XDG_CACHE_HOME/pi-models-metadata`；未设置 `XDG_CACHE_HOME` 时使用
`~/.cache/pi-models-metadata`。设置 `PIMM_SKIP_CACHE=true` 可以在启动时强制重新请求
provider 模型列表和 metadata；请求成功后仍会更新本地缓存。

请求超时时间为 10 秒。请求失败时使用最近一次的缓存，不限缓存时间。offline 模式
（`pi --offline` 或 `PI_OFFLINE=1`）下不发送请求，只使用缓存。session 期间 pi 会在后台刷新
模型列表（例如 `/model` 搜索时），缓存 TTL 过期后扩展才会重新发送请求。

在 session 中执行 `/pimm-refresh` 可以跳过缓存 TTL，立即重新加载模型列表和 metadata。
启动时加载失败的情况下，该命令也会补注册 provider。

## 更新内容

- 模型 ID 和显示名称
- Context window
- 最大输出 token 数
- 文本/图片输入能力
- Reasoning 支持
- 输入/输出/cache 价格

## 更多插件

- [tab-follow-up](https://github.com/lollipopkit/pi-tab-follow-up/blob/main/README.zh.md): 使用 <kbd>Tab</kbd> 而不是 <kbd>Alt</kbd>+<kbd>Enter</kbd> 来触发跟进输入。
- [ui-finetune](https://github.com/lollipopkit/pi-ui-finetune/blob/main/README.zh.md): 微调UI, 显示简洁
