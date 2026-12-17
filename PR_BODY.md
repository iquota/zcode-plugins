## Plugin type (required) / 插件类型（必填）

- [ ] **UI Plugin / 是 UI 插件** — provides MCP Apps interactive pages / 提供 MCP Apps 交互页面
- [x] **Standard plugin / 普通插件（非 UI）** — does not provide MCP Apps interactive pages / 不提供 MCP Apps 交互页面
- [ ] **Not applicable / 不适用** — repository-only changes; no plugin content changed / 仅仓库级改动，不涉及插件内容

Affected plugin name(s) / 涉及的插件名称：`iquota-hotels` (Standard plugin)

## What / 改动内容

Adds `external_plugins/iquota-hotels`, a community plugin that connects ZCode to the hosted iQuota MCP server (`https://iquota.io/mcp`, Streamable HTTP, no API key). It lets the agent search, quote and book independent hotels, apartments and villas with live prices; bookings go directly to the owner, the guest pays at the property, 0% commission. Coverage is small today (a few properties in Spain).

新增社区插件 `external_plugins/iquota-hotels`，将 ZCode 接入 iQuota 托管 MCP 服务（`https://iquota.io/mcp`，Streamable HTTP，无需 API key）：查询并直接预订独立酒店、公寓和别墅的实时价格与空房，直接向业主预订，到店付款，0% 佣金。目前收录的住宿很少，均在西班牙。

- Components: `.mcp.json` (one HTTP MCP server, tools `search_hotels`, `get_hotel`, `check_rate`, `book_hotel`, `get_booking`, `cancel_booking`) and a `book-independent-hotels` skill with the booking flow (confirm with the traveller before `book_hotel`, never ask for card details).
- Version 1.0.0 in both `plugin.json` and `marketplace.json`; category `other`; MIT.
- Network/side effects (documented in both READMEs): tool calls go to iquota.io; `book_hotel` creates a real booking request. No local commands, hooks or file writes.
- How it was tested: the endpoint is live and listed in the official MCP Registry (`io.iquota/hotels`). Destination `demo` returns a demonstration property where bookings are test bookings. I have not yet run it inside the ZCode client.

## Self-check / 自查清单

- [x] Plugin name is unique kebab-case; new external plugin directory is `external_plugins/<name>/` / 插件名唯一且 kebab-case，外部新增插件位于 `external_plugins/<name>/`
- [x] Usage `category` is set / 用途分类 `category` 已填写
- [x] Plugin type and affected names are declared above / 已在上方声明插件类型与涉及的插件名称
- [x] `version` set in BOTH `plugin.json` and `marketplace.json` (1.0.0, new plugin) / 两处版本号一致
- [x] `README.md` (EN) and `README_CN.md` (中文) both present and equivalent / 中英文 README 语义一致
- [x] `description_i18n` has both `en` and `zh-CN`
- [x] No secrets, machine-specific paths, or private dependencies / 不含密钥、机器专属路径或私有依赖
- [x] Model/API/network dependencies documented / 网络依赖已写明
- [x] `python3 scripts/validate.py` passes; `build_dist.py` builds the `iquota-hotels` artifact (the full run stops at `excalidraw: incomplete build; run pnpm build first`, unrelated to this PR) / 校验通过；本插件制品构建成功（全量构建在与本 PR 无关的 excalidraw 处停止）

Contact: hello@iquota.io — iQuota Team
