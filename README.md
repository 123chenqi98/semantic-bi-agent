# 指标语义约束的智能问数 Agent（NoSQL 经营分析助手）

**一句话定位**：把「业务口径」写成机器可执行的语义约束层，让 Text-to-SQL 从「SQL 能跑」变成「结果对得上业务定义」。

面向零售 / 电商经营分析场景，回答「上月销售额多少」「复购率最高的是哪个月」这类问题时，
普通 Text-to-SQL 最常见的失败不是语法错，而是**口径错**：GMV 是否含退款、客单价是 `AVG(amount)` 还是 `销售额/订单数`、
「上月」到底指哪 30 天、新客按注册算还是按首单算。

本项目用两层约束解决这个问题：

1. **指标语义层**：8 个核心经营指标（销售额 / 订单量 / 客单价 / 新客数 / 复购率 / 活跃客户数 / 商品动销率 / 区域销售占比）
   以 JSON 沉淀定义、SQL 计算模板、同义词、易混淆口径、时间锚点 5 类元数据；
2. **Agent 工作流**：`意图理解 → 指标语义匹配 → 执行规划 → 受模板约束的 SQL 生成 → 结果校验与自修正 → 洞察输出`，
   在生成前后各设一道语义守门。

---

## 界面

| 工作台首页 | AI 对话问数 |
|---|---|
| ![工作台首页](docs/screenshots/01-workbench.png) | ![AI 对话](docs/screenshots/02-chat.png) |

**企业 BI 问数**（风神 BI 数据集接入，未配凭证时降级为 mock）：
![企业 BI 问数](docs/screenshots/03-enterprise-bi.png)

> 截图取自本地运行版本，数据为仓库内自带的模拟零售样本（`data/processed/retail.db`，4 张表共 21064 行）。

---

## 解决什么问题

| 业务口径错位 | 基线（纯 LLM + DDL）常见写法 | 本系统约束 |
|---|---|---|
| 时间语义 | `date('now')` → 查不到数据 | 把「上月 / 近 6 个月 / Q1」硬编码为确定日期区间 |
| 订单维度 | `COUNT(*)` 把明细行当订单 | 强制 `COUNT(DISTINCT order_id)` |
| 客单价 | `AVG(amount)`（其实是商品单价） | `销售额 / COUNT(DISTINCT order_id)` |
| 新客定义 | 用 `register_date`（注册） | 用首次支付日期 `MIN(order_date)` |
| 复购率 | 跨月追踪新客后续复购 | 当月内下单 ≥2 次的客户占比 |
| 金额口径 | 不过滤退款单 | 强制 `pay_status = '已支付'` |
| 比例与空值 | 直接返回 0.23、除零报错 | `ratio_output_format` 转百分比保留 2 位小数，`null_output` 约定除零返回方式 |

---

## 核心能力

- **8 大指标语义建模**：`src/semantic_layer/metric_semantics.json`，每指标含定义 / SQL 模板 / 同义词 / 易混淆警示。
- **指标词典页**：口径规则、时间语义映射表、指标卡片可查，问数结果与词典同源。
- **SQL 双栏对照**：同一次提问同时给出基线 SQL 与语义优化后 SQL，差异可 diff 查看。
- **结果自校验与重写**：`static_guard` 做确定性静态审查（只读 / 单语句 / 禁止 `date('now')` 类动态时间 / 金额必须过滤
  `pay_status='已支付'` / 订单数必须 `COUNT(DISTINCT order_id)`），再用只读库真实执行拿 DB 报错与空结果，
  任一不通过即把结构化 issue 交回 Generator 重写。
- **图表生成助手**：CSV 粘贴 / 上传 → 7 种图表 + 5 套配色 + 推荐理由。
- **@技能 / 命令**：`@指标词典`、`@图表生成`、`@时间解析`、`@SQL优化`、`@对比实验`；`/help`、`/clear`、`/example`。
- **多 Agent 编排（可选）**：`src/agent_graph/` 用 LangGraph 把 `Intent → Matcher → Generator → Critic` 串成图，依赖见 `requirements-agent.txt`。
- **数据集接入**：本地 SQLite（`currentLocal`）与企业 BI（风神 MCP / OpenAPI）两种数据源，工厂模式切换；另支持上传 CSV 建临时数据集。

---

## 架构与流程

```
用户提问
   │
   ├─ 意图理解（指标 / 时间 / 维度 / 问题类型）
   │
   ├─ 指标语义匹配  ←── src/semantic_layer/metric_semantics.json（8 指标 × 5 类元数据）
   │        └ 命中定义 + SQL 模板 + 必加过滤 + 禁止写法
   │
   ├─ 执行规划（口径确认 → 查询确认，前端可人工介入）
   │
   ├─ SQL 生成（模板约束 + 语义提示词） ──→ 基线 SQL 同时生成，用于对照
   │
   ├─ 结果校验（静态规则 + 真实执行报错/空结果）──不通过──→ 自修正重写
   │
   └─ 结果表 / 图表 / 结论 + 语义溯源（provenance）
```

目录职责：

| 路径 | 作用 |
|---|---|
| `src/semantic_layer/` | 指标语义定义、DDL、语义加载器（项目核心资产） |
| `src/agent/` | 基线 Text2SQL 与语义增强 Text2SQL 两条 Pipeline |
| `src/agent_graph/` | 多 Agent 图编排（LangGraph，可选依赖） |
| `src/datasource/` | 数据源抽象：本地 SQLite / 企业 BI（风神） |
| `src/demo/app_backend.py` | **主后端入口**（Flask API，前端全部接口） |
| `src/demo/app.py` | 旧版单页 Jinja 对比 Demo（保留作最小可跑示例） |
| `src/evaluation/` | 对照实验、消融实验、报告生成 |
| `web/` | React 19 + TS 前端（Vite） |
| `outputs/reports/` | 实验产出：逐题 CSV + 对比报告（可复核） |
| `docs/` | 实验设计、指标语义规则、字段说明、部署与企业 BI 接入说明 |

---

## 技术栈

| 层 | 选型 |
|---|---|
| 前端 | React 19、TypeScript、Vite、Tailwind CSS v4、Recharts、react-syntax-highlighter |
| 后端 | Python 3.11+、Flask、Gunicorn |
| Agent 编排 | LangGraph（可选，`requirements-agent.txt`） |
| 数据 | SQLite（本地样本 4 表）、企业 BI MCP / OpenAPI（可选） |
| 语义层 | JSON 元数据 + 规则校验（不依赖向量库） |
| 前端状态 | React Context + useReducer |

> 前端有完整 mock 数据，不启动后端也能浏览全部页面；接真实模型只需配置 `LLM_API_KEY`。

---

## 可验证结果

在自建的口径陷阱评测集上做对照实验：数据截止 2026-07-01，数据范围 2025-01-01 ~ 2026-06-30，
两组使用同一模型、同一 Temperature=0、同一题库，判分方式为「与参考 SQL 执行结果做数值对比」。

| 指标 | 基线（纯 LLM + DDL） | 本系统（语义约束） |
|---|:---:|:---:|
| 结果语义一致率（业务口径对齐） | 44% | **98%** |
| SQL 可执行性 | 两组同样可执行 | 两组同样可执行 |

基线与本系统的 SQL 都能执行，差别在「跑出来的数对不对得上业务口径」——这也是语义层要解决的问题。
逐题明细、评分口径与消融实验产出见 [`outputs/reports/`](outputs/reports/)（`comparison_report.md`、`ablation_report.md`、逐题 CSV）。

> 说明：以上为受控对照实验，不等同于线上全量业务的准确率。

---

## 如何运行

### 环境要求
Node.js 20+（推荐 22 LTS）、Python 3.11+、SQLite（Python 内置）。

### 1）只看前端（全 mock，最快）
```bash
cd web
npm install
npm run dev          # http://localhost:5173
```

### 2）跑通后端（无需 API Key，模板题模式 + 真实 SQLite 查询）
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

python -m src.demo.app_backend      # http://localhost:5001
curl http://localhost:5001/api/health
# {"ok":true,"mode":"mock-sql+real-sqlite","metrics_count":8,...}
```

### 3）接真实模型
```bash
cp .env.example .env
# 填 LLM_API_KEY / LLM_BASE_URL / LLM_MODEL（OpenAI 兼容接口即可）
```
配置后同一套接口会走真实 LLM 生成，未配置时自动降级，不影响页面演示。

### 4）复现对照评测
```bash
python src/evaluation/run_baseline_eval.py      # → outputs/reports/baseline_results.csv
python src/evaluation/run_experiment_eval.py    # → outputs/reports/experiment_results.csv
python src/evaluation/compare_report.py         # → 对比报告
```

### 5）容器化部署（可选）
`Dockerfile`（前端构建 + API + 静态托管，单容器，配套 `render.yaml`）、
`Dockerfile.backend` / `Dockerfile.frontend` + `docker-compose.prod.yml`（前后端分离 + nginx）。

---

## 目录结构

```
.
├── data/
│   ├── raw/                    # 原始 CSV（customer / order_item / product / date）
│   ├── processed/retail.db     # SQLite 样本库（开箱即用）
│   └── samples/                # 口径陷阱测试问题集（JSON + Markdown）
├── src/
│   ├── semantic_layer/         # 指标语义 JSON、DDL、加载器（核心）
│   ├── agent/                  # baseline / semantic 两条 Text2SQL Pipeline
│   ├── agent_graph/            # LangGraph 多 Agent 编排（可选）
│   ├── datasource/             # 本地 / 企业 BI 数据源
│   ├── evaluation/             # 评测与报告脚本
│   ├── demo/                   # Flask 后端 + 旧版单页 Demo
│   └── utils/                  # LLM 客户端、SQL 执行器、审计
├── web/                        # React 前端
├── outputs/reports/            # 实验结果与对比报告
├── docs/                       # 设计 / 实验 / 语义规则 / 部署文档 + 截图
├── Dockerfile, Dockerfile.*    # 单容器与前后端分离两种部署
└── requirements.txt            # 后端运行依赖
```

---

## 限制与后续

- **评测集规模有限**：题库为人工设计的口径陷阱题（覆盖 8 指标 × 3 难度），数量不大，不足以代表开放域问数能力。
- **语义层是人工建档**：新增指标需手工编写定义与 SQL 模板，尚未做从 SQL 历史自动挖掘指标。
- **数据源**：本地样本为程序生成的模拟零售数据（与任何真实企业无关）；企业 BI 通道依赖对方 MCP / 凭证，未配置时只走 mock。
- **权限与多租户**：审计接口已留点位，行级权限未实现。
- **后续方向**：扩题到 100+ 并引入公开基准、指标自动发现、缓存与查询成本控制、SQL 语义等价性校验。

---

## 说明

零售经营数据为程序生成的模拟样本，仅用于演示；仓库不含任何真实企业数据、凭证或个人信息。
`.env.example` 只列变量名与占位值。
