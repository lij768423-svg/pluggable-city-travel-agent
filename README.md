# 行记 · 可插拔城市旅行规划器

[官网](https://melancholy.live/) · [English](README.en.md) · [快速开始](#快速开始) · [行程示例](#行程示例) · [接入城市](#接入城市)

用网页问卷或 MCP 客户端规划 1–5 天的城市旅行，在地图上查看每天的时间表。**模型或规则挑地点，OR-Tools 排顺序，程序检查时间、步行和花费。**

## 演示

10 座城市共用一套规划逻辑。换城市只需切换配置与数据。[免密钥体验杭州 →](#快速开始)

![杭州双日游，从选择城市、填写问卷到查看排程和地图](docs/assets/hangzhou.gif)

**杭州 · 2 天 · 6 段游览 · 4 顿正餐 · 人均估算 ¥368**。浏览器实录，剪去等待。规则选点，按估算交通排程。地图回放高德返回的 8 段步行与驾车路线，两天各 4 段。

## 快速开始

**无需账号或 API Key。** 需要 Git、Python 3.12+、uv、Node.js 22 和 npm。以下命令在 macOS / Linux 的同一个终端依次执行。安装、下载数据和加载地图底图需要网络。

**1. 获取代码，安装后端依赖**

```bash
git clone https://github.com/lij768423-svg/pluggable-city-travel-agent.git
cd pluggable-city-travel-agent/backend
cp .env.example .env
uv sync --frozen
```

**2. 只下载杭州数据，构建网页**

```bash
uv run python scripts/fetch_data.py --city hangzhou
cd ../frontend
npm ci
npm run build
cd ../backend
```

**3. 启动本机服务**

```bash
TTA_OFFLINE=1 uv run uvicorn app.api:app --host 127.0.0.1 --port 18600
```

**4. 打开 [行记](http://127.0.0.1:18600/)，试排同一组偏好**

- 选 **杭州 → 自己选**。勾选「博物馆展览」「人文历史」，选「慢慢逛」「打车」「早点休息」。
- 点「继续」，人均填 `1000`，选「当地特色」。再点「继续」，选「2 天」「朋友」，日期任选，起点不定。
- **补充说明留空**。在最后一页下方选 **规划设置 → 纯规则打分选点 → 保存选择 → 生成行程**。

> **免密钥运行时只显示地图点位和估算时间。** 要查看演示中的道路路径，请配置 `AMAP_WEB_KEY` 并关闭离线模式。
>
> 默认选项是大模型选点。「跟 AI 说」和补充说明也会触发模型解析。`TTA_OFFLINE=1` 禁止模型联网，缺缓存时这些操作会失败。遇到 SOCKS 依赖报错且已有可用 HTTP 代理时，可在当前终端执行 `unset ALL_PROXY all_proxy`，重试下载和启动。

## 为什么这样排

- **一键推荐。** 在「跟 AI 说」中点击「一键推荐」，先按默认条件填好可编辑的行程票。填票无需模型，确认生成时仍需配置模型。
- **时间有出处。** 从城市目录检索候选，按片区分天，把营业时段、停留时间和交通放进同一份日程。校验发现冲突后，最多尝试三轮修复，仍有疑问的项目留给用户核实。
- **地点有上下文。** 同一景区内的景点可以合并游览。苏堤这类长线景点可以从一端进入，从另一端计算下一段路程。
- **修改可以预览。** 换餐、换景点或调节某一天的节奏，先看费用和步行变化，再确认或撤销。多日行程没有固定起点时，还可以比较住宿片区的往返时间。

## 行程示例

![第一天的时间表、地图点位与费用](docs/assets/itinerary.webp)

实录日期选了 2027 年 4 月 10–11 日。以下摘自行程，时间按当地时间显示。

| 日期 | 时间 | 安排 |
| --- | --- | --- |
| 1 | 09:30–10:15 | 苏东坡纪念馆 |
| 1 | 10:33–13:03 | 杭州博物馆 |
| 1 | 14:14–16:44 | 胡庆余堂中药博物馆 |
| 2 | 13:33–16:03 | 杭州孔庙 |

门票 ¥50 + 餐饮 ¥313 + 估算交通 ¥5，不含住宿和往返杭州交通。起点不定时，首站前和末站后的交通也不计入。导航路径用于地图展示，未据此重算时间和费用。数据是历史快照，请核实开放时间、预约、票价和饮食限制。

[问卷截图](docs/assets/preferences.webp) · [规划进度截图](docs/assets/planning.webp)

## 系统架构

```mermaid
flowchart TD
  W["Vue 3 · Web"] --> U["FastAPI · form or natural language"]
  U --> R["Retrieve candidates"]
  R --> P["Model, rules or Jev"]
  M["MCP · prepare_trip"] --> C["Client chooses candidate IDs"]
  C --> G["generate_trip"]
  D["City registry and catalog"] --> R
  D --> M
  P --> S["Group by area · OR-Tools time windows"]
  G --> S
  S --> F["Meals and evening activities"]
  F --> V["Validate"]
  V -->|conflict| B["Bounded repair"]
  B -->|changed| S
  B -->|unchanged| E["Optional refinement and result"]
  V -->|done or limit reached| E
```

[LangGraph 工作流](backend/app/graph.py) 在 Web 端通过 FastAPI 流式报告进度。MCP 客户端自己选点，服务端从[调度节点](backend/app/nodes/schedule.py)进入同一张图，再[校验](backend/app/nodes/validate.py)和[修复](backend/app/nodes/repair.py)。

## 配置

快速开始可直接使用 [backend/.env.example](backend/.env.example) 的空密钥。以下是只启用杭州的最小示例，保存在 `backend/.env`。

```dotenv
TTA_CITIES=hangzhou
LLM_API_KEY=
AMAP_WEB_KEY=
AMAP_JS_KEY=
AMAP_JS_SECURITY=
```

| 场景 | 需要的设置 |
| --- | --- |
| 自然语言或模型选点 | 配置 `LLM_API_KEY`、`LLM_BASE_URL` 和 `LLM_MODEL`，按服务商要求设置 `LLM_THINKING`，不支持时留空。去掉启动命令中的 `TTA_OFFLINE=1` 并重启。 |
| 在线路线和地点查询 | `AMAP_WEB_KEY`。无密钥时 Web 用估算。在线调用需关闭离线模式。 |
| 高德 JS 地图 | `AMAP_JS_KEY` 和 `AMAP_JS_SECURITY`。演示使用 Leaflet 加载高德底图。 |
| Jev 实验选点 | `TYPESAFE_API_KEY`，失败时可能回退到大模型。 |
| 数据目录 | 在启动进程前导出 `TTA_DATA_DIR`，下载与运行保持一致。默认使用仓库的 `data/`。 |

在线服务可能计费。仅地图 JS Key 提供给浏览器，请限制域名。不要提交密钥、账户库或历史行程。公网部署需配置 HTTPS、`TTA_PUBLIC_HOSTS`、登录和限流。部分编辑会话和计数保存在单进程内存中。

### MCP

[双端口入口](backend/app/mcp_server.py) 需要已有网站账号 `TTA_MCP_USERNAME`、至少 24 位随机凭据 `TTA_MCP_TOKEN` 和对应 Web 地址 `TTA_MCP_SITE_URL`。默认 Web 端口为 18600，MCP 使用 `http://127.0.0.1:18602/mcp`（Streamable HTTP），仅在可信网络使用。

`connect_account` → `prepare_trip` → 客户端挑候选 ID → `generate_trip` → `get_job` → `get_trip`。服务端不调用语言模型，但正式结果需要路线证据。只有 `ready` 可当作正式结果，`draft` 待核实，`data_unavailable` 表示证据不足。换餐先 `preview_meal_change`，确认后才 `confirm_meal_change`。另有 `cancel_job` 和 `disconnect_account`。

先停止单独运行的 Web 进程，按上述要求配置 `backend/.env`，将站点地址设为 `http://127.0.0.1:18600`，在 `backend/` 启动两个入口。

```bash
uv run python -m app.mcp_server --web-port 18600 --mcp-port 18602
```

## 接入城市

[城市注册表](backend/app/assets/cities.json) 定义边界、起点和住宿区，[城市资产](backend/app/assets/cities/) 提供停留参考、片区和审阅信息。[运行数据](data/README.md) 按城市分目录。每次规划固定城市和地点目录版本，候选 ID 只在对应目录内有效。

已配置北京、上海、广州、深圳、成都、重庆、武汉、杭州、南京和苏州。已有城市只需下载对应表，再设置如 `TTA_CITIES=hangzhou,suzhou` 并重启。查看接入流程可在 `backend/` 运行以下预演。

```bash
uv run python scripts/onboard_city.py --name 武汉 --dry-run
```

[接入脚本](backend/scripts/onboard_city.py) 涵盖配置、数据、标签、交通标定、片区、审查与评测。去掉 `--dry-run` 会写文件并可能产生模型和高德费用。数据集之外的城市还需 `--key` 和同格式数据。

## 开发与贡献

从 `backend/` 运行完整测试前，先按 [CI](.github/workflows/ci.yml) 补齐其余九城。部分测试需要额外的标签或标定文件，缺少时跳过。

```bash
for city in beijing shanghai guangzhou shenzhen chengdu chongqing wuhan nanjing suzhou; do
  uv run python scripts/fetch_data.py --city "$city" || break
done
NO_PROXY=127.0.0.1,localhost no_proxy=127.0.0.1,localhost uv run pytest -q
cd ../frontend
npm run build
```

请按[贡献指南](CONTRIBUTING.md)附上去除个人信息的问卷、复现步骤和预期结果。[PUBLIC_RELEASE.json](PUBLIC_RELEASE.json) 记录导出时的文件摘要，后续变更以 Git 为准。

## 许可

原创代码与文档使用 [MIT](LICENSE)。ChinaTravel Sandbox 数据采用 CC BY 4.0，11 条 Wikivoyage 改编样本采用 CC BY-SA 4.0。地图底图 © 高德地图。照片及其他第三方材料见[来源与许可](THIRD_PARTY_NOTICES.md)。

友情链接 · [LINUX DO](https://linux.do)
