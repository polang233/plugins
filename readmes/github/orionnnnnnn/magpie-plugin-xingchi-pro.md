# magpie-plugin-xingchi-pro

星驰 API 网关（<https://api.xingchiapi.com>）的 **Magpie 原样透传增强版（`星驰 Pro`）** 供应商插件。

基于 `passthrough: true` 与插件内透传设计，使经 Magpie 转发的请求对齐 Codex Desktop / Claude Code 原生直连形态，同时完整保留多账号、浏览器登录、每日签到、自动抽奖与 100 轮防撞墙能力。

## 核心特点

- **网关层 `passthrough: true`**：让 Magpie 网关将 Codex Desktop / Codex CLI / Claude Code 的原始请求头、Query（含 `?beta=true`）与原始 JSON 字节原样送入插件，不做字段重排与清洗。
- **对齐原生直连形态**：
  - OpenAI Responses 默认发往 `POST https://api.xingchiapi.com/responses`（不带 `/v1`）；
  - 原样保留 `Codex Desktop/...`、`codex_cli_rs/...`、`claude-cli/...` 的真实 `User-Agent` 及 `originator`、`x-codex-*`、`x-openai-*`、`session-id`、`thread-id`、`x-client-request-id`、`anthropic-beta`、`x-app`、`x-stainless-*` 等请求头；
  - 自动清理 Magpie 注入的 `x-openai-actor-authorization: magpie`（保留原生值），并还原 `x-codex-turn-metadata` 请求头及 `client_metadata["x-codex-turn-metadata"]` 中的供应商前缀（如 `xingchi-pro/gpt-6.3-astra` → `gpt-6.3-astra`）；
  - 按 `session-id` / `thread-id` 缓存上游返回的 `X-Codex-Turn-State`，并在同会话下一轮自动补回以维持上游节点粘性。
- **透传兼容的 100 轮防撞墙保护**：
  - 在插件 `fetch` 内部完成（不破坏 Magpie 的 `passthrough: true`）；
  - 未到 100 轮时零改写原始字节；
  - 触及 100 轮（或上游返回 `session_turn_limit_exceeded`）时，原生保留开头的 `developer` 指令与 `additional_tools`，按 `repackQuantum`（默认 `15` 轮）对齐边界无损归档早期历史并自动重试一次。
- **完整账号与面板能力**：
  - 支持 **Xingchi 浏览器登录（CDP）**、**API Key**、**Xingchi 网页令牌（服务器/Docker 可用）** 三种登录方式；
  - 浏览器登录支持代理/过渡页宽容等待，避免加载缓慢或拦截页导致的临时 `SecurityError` 中断；
  - 多账号与多分组 Key 自动路由、倍率标注、余额走势、专属额度、每日签到、周转盘抽奖与自动开盲盒。

## 安装与登录

### 从 GitHub 安装

```sh
magpie plugin add github:orionnnnnnn/magpie-plugin-xingchi-pro
magpie plugin login xingchi-pro
magpie provider test xingchi-pro
```

也可以在浏览器打开 Magpie 插件直达链接：
<https://usemagpie.ai/p/github/orionnnnnnn/magpie-plugin-xingchi-pro>

### 从本地目录安装

```sh
magpie plugin add ./magpie-plugin-xingchi-pro
magpie plugin login xingchi-pro
```

### 网页令牌登录（适合服务器 / Docker 或浏览器登录被代理拦截时）

在已登录 <https://xingchiapi.com> 的浏览器控制台执行：

```js
copy(JSON.stringify({
  access_token: localStorage.getItem("auth_token"),
  refresh_token: localStorage.getItem("refresh_token"),
}))
```

登录方式选 **「Xingchi 网页令牌」** 并粘贴复制的内容即可。

## 登录信息存储位置

- 账号凭据（API Key、网页令牌与分组路由元数据）由 Magpie 自身账号存储管理；
- 分组缓存（`xingchi-pro-groups.json`）、轮次上限缓存（`xingchi-pro-turn-limits.json`）与抽奖节流状态（`xingchi-pro-lottery-gate.json`）存放在 Magpie 配置目录，不会写入插件目录。

## 注意事项（确保 `passthrough` 生效）

根据 `yetone/magpie` 网关机制，以下情况会让 Magpie 自动退出 `passthrough` 回退到普通转发模式：

1. 对请求开启了 **隐私脱敏**；
2. 启用了会改写该供应商请求体的外部 **网关中间件** 或请求钩子；
3. 发生跨协议转换（例如用 Claude Code 请求 OpenAI 模型；且星驰服务端会对 OpenAI 模型校验客户端类型）。

## 插件选项

可在 Magpie 的 **设置 → 插件 → 星驰 Pro** 中调整：

| 选项 | 默认值 | 说明 |
| --- | --- | --- |
| `responsesRootPath` | `true` | Responses 请求发往 `/responses`；设为 `false` 则发往 `/v1/responses` |
| `preserveTurnState` | `true` | 缓存并回传上游的 `X-Codex-Turn-State` 响应头 |
| `historyPacking` | `true` | 触及轮次上限时无损归档早期历史（未超限时零改写字节，原生保留 `developer` 与 `additional_tools`） |
| `presetTurnLimits` | `true` | 预设 100 轮模型上限用于冷启动防撞墙，同时自动学习上游返回的真实上限 |
| `repackQuantum` | `15` | 归档边界对齐粒度（轮数），保持上游前缀缓存命中 |
| `transportRetry` | `true` | 仅在收到响应头前的连接复位时原样重发一次 |
| `autoProvisionKeys` | `false` | 面板无已分组 Key 时是否允许插件自动新建/改绑 Key |

## 测试

```sh
npm test
```

## License

MIT
