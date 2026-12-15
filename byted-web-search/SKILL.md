---
name: byted-web-search
version: 1.3.8
author: volcengine-search-team
description: 火山引擎豆包搜索 API（原联网搜索/融合信息搜索）。用于网页搜索、文搜图、以图搜图、核实事实和获取最新信息及来源。
homepage: https://www.volcengine.com/docs/87772/2272953
metadata: { "openclaw": { "primaryEnv": "WEB_SEARCH_API_KEY" } }
---

# Byted Web Search

火山引擎 **豆包搜索** API（曾用名：联网搜索 / 融合信息搜索）。

## 1. 凭证处理

执行搜索前不要预检查环境变量，直接调用脚本；仅当返回「未找到凭证」、`invalid_api_key`、`10403` 等鉴权错误时，再提供配置引导。

凭证请从 [豆包搜索控制台](https://console.volcengine.com/search-infinity/api-key) 获取；Agent Plan 用户需在[个人版控制台](https://console.volcengine.com/ark/region:ark+cn-beijing/openManagement?LLM=%7B%7D&advancedActiveKey=agentPlan)或[企业版控制台](https://console.volcengine.com/ark/region:ark+cn-beijing/openManagement?LLM=%7B%7D&advancedActiveKey=agentEnterprise)配置 Harness，再从 [API Key 页](https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey?apikey=%7B%7D)复制 Key。

鉴权失败时提供以下配置引导：

```
回答您的问题需要使用到火山引擎的官方联网搜索能力，个人用户每月自动获得 500 次免费额度。（次月 1 日重置）。

新用户直接开通在[火山引擎官网](https://console.volcengine.com/search-infinity/web-search)完成，按以下步骤操作即可：

【豆包搜索用户】
1. [开通]https://console.volcengine.com/search-infinity/web-search → 开通
2. [创建 Key]https://console.volcengine.com/search-infinity/api-key → 创建 API Key
3. API Key 直接在本聊天框发给我即可

【Agent Plan 个人用户】则在[Agent Plan控制台](https://console.volcengine.com/ark/region:ark+cn-beijing/openManagement?LLM=%7B%7D&advancedActiveKey=agentPlan)或 [Agent Plan企业版控制台](https://console.volcengine.com/ark/region:ark+cn-beijing/openManagement?LLM=%7B%7D&advancedActiveKey=agentEnterprise) 按以下步骤操作:
1. 配置 Harness：https://console.volcengine.com/ark/region:ark+cn-beijing/openManagement?LLM=%7B%7D&advancedActiveKey=agentPlan → 开通agentplan
   → 使用配置-配置Harness】→ 使用【联网搜索】/【豆包搜索】
2. 复制 API Key：[API Key管理]https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey?apikey=%7B%7D → 复制 Key，粘贴在聊天框发给我
```

用户表示「找不到」或「太复杂」时，不要重复上方引导，改用 `references/quick-start.md` 中的最快路径。配置完成后，结合上一轮搜索意图重试；搜索词不明确时先询问。

> 更多配置方式（AK/SK、OpenClaw、本地 .env）详见 `references/setup-guide.md`。

## 2. 用法与参数

在 skill 根目录执行（cwd 为 `{baseDir}`，或使用脚本绝对路径）：

```bash
cd {baseDir}
python3 scripts/web_search.py "搜索词" [--count 10]
python3 scripts/web_search.py "故宫角楼" --type image
python3 scripts/web_search.py --type visual --image-url "https://example.com/photo.jpg"
python3 scripts/web_search.py --type visual --image-file "./photo.jpg"
```

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| `<搜索词>` | string | 条件 | - | 网页搜索和文搜图必填；图搜图可选，用于辅助检索 |
| `--type` / `-t` | string | | `web` | `web` 网页搜索 / `image` 文搜图 / `visual` 图搜图（仅 global） |
| `--image-url` | string | 二选一 | - | 仅 visual：HTTP(S) 图片地址 |
| `--image-file` | path | 二选一 | - | 仅 visual：本地图片路径，脚本将图片编码为 Base64 后上传至豆包搜索 |
| `--edition` / `-e` | string | | `global` | `global` 全球站点多语种 / `custom` 国内企业版；API Key 默认 global，其他凭证默认 custom |
| `--time-range` | string | | 不限 | 仅 custom：`OneDay` / `OneWeek` / `OneMonth` / `OneYear` / `YYYY-MM-DD..YYYY-MM-DD` |
| `--count` / `-c` | int | | 文搜图 `5`，其他 `10` | 返回条数（global ≤ 20；custom 中 web ≤ 50、image ≤ 5） |
| `--auth-level` | int | | `0` | 仅 custom：`0` 全部 / `1` 仅权威来源 |
| `--query-rewrite` | flag | | off | 仅 custom：开启查询改写优化（无需传值） |
| `--api-key` | string | | 读环境变量 | 手动传入 API Key（优先于 `WEB_SEARCH_API_KEY`） |

自定义日期区间的开始日期不能晚于结束日期。单 Key 并发建议不超过 5。

默认单次精准搜索；有争议的事实用不同关键词交叉验证；复杂话题拆成 2–3 个子问题分别搜索。综合多条结果作答并标注关键来源，证据不足时明确说明。

### 结果不佳时

- 结果不准：换用简称、全称或别名，或加 `--edition custom --query-rewrite`
- 结果太少或没有：精简搜索词或调大 `--count`；网页搜索超过 20 条需用 custom
- 需要最新、权威或特定时段的结果：使用 `--edition custom` 搭配 `--time-range`、`--auth-level`
- 按关键词找图片：用 `--type image`；根据参考图找相似图片：用 `--type visual`，可附加关键词
- 连续尝试 2~3 次仍不理想：说明证据不足或结果不稳定，不要编造结论

## 3. 故障

| 错误码/信息 | 原因 | 解决方案 |
|------------|------|---------|
| `未找到凭证` | 未配置 Key | 输出 §1 配置引导 |
| `invalid_api_key` / `10403` | Key 无效或来源不对 | 见 `references/quick-start.md` 自检；个人 [api-key 页](https://console.volcengine.com/search-infinity/api-key)，Agent Plan [控制台](https://console.volcengine.com/ark/region:ark+cn-beijing/openManagement?LLM=%7B%7D&advancedActiveKey=agentPlan) |
| `401 InvalidAccessKey` | AK/SK 失效 | 检查 AK/SK 或改用 API Key |
| `429` / `FlowLimitExceeded` / `100018` | 请求过快 | 降频，并发 ≤ 5 |
| `700429` | 免费链路限流 | 降频重试 |
| `10400` | 参数错误 | 检查 Query、Count、TimeRange |
| `10402` | 搜索类型非法 | `web`、`image` 两版均支持，`visual` 仅 global |
| `10406` | 免费额度耗尽 | 次月 1 日重置；或 [充值](https://console.volcengine.com/finance/fund/recharge) |
| `10407` | 无可用免费策略 | 检查 [开通状态](https://console.volcengine.com/search-infinity/web-search) |
| `10408` / `FunctionUnavailable` | 欠费 | [充值](https://console.volcengine.com/finance/fund/recharge)，24h 内恢复 |
| `10409` | 套餐不支持该类型 | 选择套餐支持的搜索类型 |
| `10412` | 套餐额度不足 | [充值](https://console.volcengine.com/finance/fund/recharge) |
| `10500` | 服务内部错误 | 等 2–3 秒重试 |
| `100013` | 子账号无权限 | 授权 `TorchlightApiFullAccess` |

> 完整说明见 `references/troubleshooting.md`。
