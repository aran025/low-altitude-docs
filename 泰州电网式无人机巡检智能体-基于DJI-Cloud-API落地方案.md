# 泰州电网式无人机巡检智能体——基于 DJI Cloud API 的落地方案

> 版本：V0.9  
> 定位：面向固定机场无人机网络的巡检任务编排、资源调度与结果闭环智能体。  
> 原则：大模型负责理解、编排和解释；确定性系统负责计算、校验和执行；飞控安全逻辑始终由大疆设备和平台控制。

## 1. 建设目标

将业务人员的自然语言需求，可靠转换为经过数据验证、调度计算、安全校验和人工审批的无人机任务，并通过 DJI Cloud API 下发至机场和行业无人机执行，最终完成媒体归档、缺陷辅助识别、报告和工单闭环。

典型指令：

> 安排 110 千伏 XX 线明晚 20:00 进行红外复检，优先使用最近机场，先生成方案，不自动起飞。

系统应完成：

1. 识别线路、时间、巡检类型和约束；
2. 查询线路、杆塔、历史缺陷、候选机场和既有航线；
3. 计算机场匹配、任务拆分、时长和电量；
4. 执行天气、空域、设备、RTK 和权限预检；
5. 生成可解释的任务草案；
6. 经人工审批后调用 DJI Cloud API 下发；
7. 回收图片、视频和红外文件，辅助识别并形成报告。

## 2. 推荐技术基线

| 层级 | 推荐选择 | 说明 |
| --- | --- | --- |
| 无人机机场 | DJI Dock 3 | 新建项目优先 |
| 无人机 | DJI Matrice 4TD | 可见光、长焦、热成像、激光测距，适合输电巡检 |
| 备选设备 | DJI Dock 2 + Matrice 3TD | 已有设备或预算受限时使用 |
| 设备接入 | DJI Cloud API | MQTT、HTTPS、WebSocket |
| 航线格式 | DJI WPML/KMZ | 不自定义飞控协议 |
| 主大模型 | Qwen3 系列 30B～35B 级本地模型 | 意图理解、工具调用、解释和报告 |
| 轻量模型 | Qwen3 4B～8B | POC、低并发或辅助抽取 |
| RAG | Qwen3-Embedding + Qwen3-Reranker | 规范、手册、制度和历史报告检索 |
| 语音识别 | FunASR / Paraformer | 本地语音转文字 |
| 视觉识别 | 专项检测、分割、跟踪模型 | 正式缺陷识别 |
| 红外分析 | DJI Thermal SDK + 规则引擎 | 读取 R-JPEG 温度矩阵 |
| 调度求解 | OR-Tools 或自研求解器 | 多机场、多架次、时间窗和资源约束 |
| 地理数据库 | PostgreSQL + PostGIS | 线路、杆塔、机场、航线和空域 |
| 实时数据 | TimescaleDB 或 ClickHouse | OSD、状态和任务事件 |
| 对象存储 | MinIO / S3 | 图片、视频、红外和 PPK |
| MQTT Broker | EMQX 集群 | 大疆设备接入 |
| 后端 | Java / Spring Boot | 设备、任务、审批和 Cloud API 适配 |
| AI 服务 | Python + vLLM / SGLang | 本地模型和视觉推理 |

## 3. 总体技术架构

```text
┌────────────────────────────────────────────────────┐
│                    用户应用层                       │
│ 对话助手｜二维/三维 GIS｜任务中心｜直播｜成果｜工单 │
└───────────────────────┬────────────────────────────┘
                        │ HTTPS / WebSocket
┌───────────────────────▼────────────────────────────┐
│              API 网关 / 统一认证 / 权限             │
│ SSO、RBAC/ABAC、限流、审计、接口签名、幂等控制       │
└──────────────┬───────────────────────┬─────────────┘
               │                       │
┌──────────────▼──────────────┐ ┌──────▼─────────────┐
│       智能体编排服务         │ │      业务服务层     │
│ 意图识别、参数抽取、工具选择 │ │ 资产、GIS、设备孪生 │
│ 结果解释、报告生成、RAG      │ │ 航线、任务、调度    │
│                             │ │ 规则、审批、工单    │
└──────────────┬──────────────┘ └──────┬─────────────┘
               │ 仅调用白名单工具       │
               └──────────────┬────────┘
                              │
┌─────────────────────────────▼──────────────────────┐
│                   DJI 接入层                       │
│ MQTT Broker｜Cloud API 协议适配｜tid/bid 关联       │
│ OSD/State｜航线任务｜直播｜媒体凭证｜HMS/日志/升级 │
└───────────────┬────────────────┬───────────────────┘
                │                │
      ┌─────────▼─────────┐ ┌────▼─────────────────┐
      │ Dock 3 / Dock 2   │ │ 私有流媒体服务器     │
      │ Matrice 4TD/3TD   │ │ SRS / ZLMediaKit     │
      └─────────┬─────────┘ └──────────────────────┘
                │ 图片、视频、R-JPEG、PPK
┌───────────────▼────────────────────────────────────┐
│                   数据与 AI 层                     │
│ PostgreSQL/PostGIS｜时序库｜Redis｜MinIO｜向量库   │
│ 专项视觉模型｜DJI Thermal SDK｜多模态大模型        │
└────────────────────────────────────────────────────┘
```

## 4. 五个技术平面

### 4.1 设备接入平面

负责机场注册、License 校验、组织绑定、拓扑、OSD、State、HMS、日志、固件和指令应答关联。

平台应保存：

- Redis 中的最新设备快照；
- 时序数据库中的历史设备状态；
- 原始消息摘要和可追溯日志。

### 4.2 任务控制平面

负责航线版本、KMZ 校验、任务预发布、执行、条件任务、定时任务、进度、异常和断点续飞。

### 4.3 媒体数据平面

负责直播、媒体临时凭证、自动上传、元数据解析、资产关联、AI 分析和成果归档。

### 4.4 智能体平面

负责自然语言解析、工具调用、任务草案、多轮澄清、方案解释和报告生成。智能体不直接连接 DJI MQTT Topic。

### 4.5 安全运营平面

负责权限、审批、规则、审计、HMS、远程日志、固件升级、断连位置和运行监控。

## 5. 数据体系

### 5.1 电网资产主数据

| 对象 | 必需字段 |
| --- | --- |
| 输电线路 | line_id、名称、电压等级、所属单位、空间线、状态 |
| 杆塔 | tower_id、line_id、编号、经纬度、高程、塔型、风险等级 |
| 部件 | component_id、tower_id、类型、相别、位置编码、安装日期 |
| 通道对象 | 道路、建筑、树障、施工区域、跨越点 |
| 责任组织 | 运维单位、班组、责任人、联系方式 |

必须建立统一主键链：

```text
线路 → 杆塔 → 部件 → 航点 → 拍摄动作 → 媒体 → 缺陷 → 工单
```

### 5.2 机场和无人机数据

机场：SN、型号、位置、网络、舱盖、风速、降雨、温湿度、供电、充电、存储、RTK、固件、维护状态。

无人机：SN、型号、负载、电量、位置、高度、速度、航向、图传、控制权、飞行模式、当前任务、固件和维护周期。

### 5.3 航线数据

| 数据 | 关键字段 |
| --- | --- |
| 航线模板 | route_id、名称、场景、适配机型和负载 |
| 航线版本 | route_version、KMZ 地址、校验和、发布时间 |
| 航点 | waypoint_index、经纬度、高度、速度、航向 |
| 动作 | action_id、云台角度、镜头、拍照、录像、变焦、红外 |
| 安全参数 | 起飞安全高度、返航高度、失联动作 |
| 估算参数 | 距离、时间、耗电、预计媒体数量 |
| 对象关联 | 航点/动作对应的线路、杆塔和部件 |

一期仅允许使用经过现场试飞和验收的既有 KMZ 航线。

### 5.4 缺陷和工单数据

字段至少包括：defect_id、资产 ID、缺陷类型、等级、发现时间、原始图片、人工复核、工单、整改状态和复检结果。

### 5.5 环境和安全数据

包括天气、机场实测风速和降雨、空域、限制区、人口密集区、障碍物、通信覆盖、备降点、审批结果和作业时间窗。

这些属于硬约束，必须由规则引擎和权威接口判断，不能只写在提示词里。

### 5.6 媒体数据

建议字段：media_id、mission_id、sortie_id、flight_id、route_id、waypoint_index、action_id、device_sn、camera_type、capture_time、位置、高度、云台姿态、对象存储地址、asset_id 和分析状态。

建议对象存储路径：

```text
/{organization_id}/{mission_id}/{sortie_id}/{flight_id}/
{device_sn}/{waypoint_index}/{camera_type}/{timestamp}_{media_id}.jpg
```

### 5.7 知识库数据

适合进入 RAG：巡检指导书、缺陷规范、作业规程、设备手册、应急流程、红外规则、企业制度、历史优秀报告和错误码说明。

不适合进入 RAG：实时电量、当前任务、实时天气、机场占用、动态空域和审批状态。这些必须实时查接口。

## 6. 一期数据交付包

| 文件 | 内容 |
| --- | --- |
| power_line.csv | 线路主数据 |
| tower.geojson | 杆塔坐标和属性 |
| component.csv | 部件和位置编码 |
| dock.csv | 机场 SN、坐标、组织和型号 |
| route_manifest.csv | 航线和 KMZ 地址 |
| route_asset_binding.csv | 航点、动作与杆塔/部件关联 |
| defect_history.csv | 历史缺陷 |
| inspection_rules.xlsx | 巡检周期、天气、安全和缺陷规则 |
| users_roles.xlsx | 用户、角色、组织和审批关系 |
| knowledge_documents/ | 规范、制度、手册和报告 |

其中最关键的是 `route_asset_binding.csv`：

```csv
route_id,route_version,waypoint_index,action_id,tower_id,component_id,camera_type,expected_distance
R-001,3,12,1,T-110023,C-INS-A1,zoom,18
R-001,3,12,2,T-110023,C-INS-A1,ir,18
```

## 7. DJI Cloud API 接入设计

### 7.1 设备上云

平台需要实现设备认证、组织绑定、设备拓扑、在线状态、OSD、State 和命令应答关联。建议每个机场使用独立凭证和 Topic ACL。

### 7.2 状态和设备控制

典型 Topic：

```text
thing/product/{device_sn}/osd
thing/product/{device_sn}/state
thing/product/{gateway_sn}/property/set
thing/product/{gateway_sn}/property/set_reply
```

`property/set` 不得直接开放给智能体，必须通过业务白名单和审批。

### 7.3 航线任务

核心流程：

```text
生成任务 → flighttask_prepare → 机场准备 → flighttask_execute
→ flighttask_progress → 完成/异常
```

平台需要处理立即任务、定时任务、条件任务、取消未执行任务、异常恢复和断点续飞。

### 7.4 直播

一期建议：POC 使用 RTMP；私有化低延迟可用 WebRTC/WHIP；接既有视频平台时使用 GB28181。

```text
live_start_push
live_set_quality
live_lens_change
live_stop_push
```

实时视频应先进入小模型检测，只有疑似事件的关键帧或短视频才交给多模态模型。

### 7.5 媒体上传

平台实现临时对象存储凭证、Key 前缀、上传回调、元数据落库、资产关联和 AI 分析触发。不得给机场永久存储账号。

### 7.6 DRC 和指令飞行

一期只开放给授权飞手的人工控制台，不开放给大模型。大模型最多给出接管建议，不得申请飞行控制权。

## 8. 平台内部接口

### 8.1 查询类

```text
POST /api/v1/assets/search
POST /api/v1/geo/assets/query
GET  /api/v1/docks/{sn}/readiness
POST /api/v1/docks/candidates
GET  /api/v1/routes
GET  /api/v1/defects/history
GET  /api/v1/weather/snapshot
GET  /api/v1/missions/{id}
GET  /api/v1/media
```

### 8.2 计算类

```text
POST /api/v1/routes/validate
POST /api/v1/flight/estimate
POST /api/v1/schedules/solve
POST /api/v1/safety/precheck
POST /api/v1/coverage/calculate
```

### 8.3 写入类

```text
POST /api/v1/missions/drafts
POST /api/v1/missions/{id}/submit
POST /api/v1/missions/{id}/approve
POST /api/v1/missions/{id}/dispatch
POST /api/v1/missions/{id}/cancel
POST /api/v1/live/sessions
POST /api/v1/analysis/jobs
POST /api/v1/work-orders/drafts
POST /api/v1/work-orders/{id}/submit
```

所有写接口必须携带 Authorization、Idempotency-Key、X-Trace-Id、operator_id、organization_id、reason，高风险操作还要携带 approval_id。

## 9. 任务草案结构

```json
{
  "request_id": "REQ-20260723-0001",
  "source": "agent",
  "original_instruction": "安排110千伏XX线明晚八点进行红外复检",
  "target": {
    "type": "power_line",
    "line_ids": ["LINE-110-023"],
    "tower_ids": []
  },
  "inspection_profile": "transmission_visible_ir",
  "time_window": {
    "start": "2026-07-24T20:00:00+08:00",
    "end": "2026-07-24T22:00:00+08:00"
  },
  "constraints": {
    "use_existing_routes_only": true,
    "required_payloads": ["visible", "infrared"],
    "min_return_battery_percent": 30,
    "max_wind_speed_mps": 8,
    "human_approval_required": true
  },
  "candidate_docks": [],
  "selected_routes": [],
  "unresolved_items": [],
  "risk_level": "medium"
}
```

飞控安全参数、限高、限远、失联动作、返航阈值和禁飞规则不能由大模型自由生成，必须由规则模板覆盖。

## 10. 任务状态机

```text
DRAFT → VALIDATING → WAITING_APPROVAL → APPROVED
→ PREPARING → PREPARED → READY → EXECUTING
→ RETURNING → UPLOADING → ANALYZING
→ WAITING_REVIEW → COMPLETED
```

异常状态：VALIDATION_FAILED、PREPARE_FAILED、EXECUTE_FAILED、INTERRUPTED、RETURN_EXCEPTION、UPLOAD_FAILED、ANALYSIS_FAILED、CANCELED。

每次状态变化记录 mission_id、前后状态、事件来源、DJI method、tid、bid、device_sn、operator_id、时间和原始载荷摘要。

## 11. 模型设计

### 11.1 主模型

推荐 Qwen3 系列 30B～35B 级本地模型，承担：

- 意图识别；
- 实体和约束抽取；
- 白名单工具选择；
- 任务方案解释；
- 报告和工单草稿。

建议配置：非思考模式为主，temperature 0～0.2，强制 JSON Schema，工具调用 5～8 轮上限，上下文一期 32K～64K。

### 11.2 RAG

使用 Qwen3-Embedding + Qwen3-Reranker，存储于 pgvector。文档按章节和版本切分，并带组织、权限、生效时间和来源元数据。

### 11.3 专业视觉

正式识别使用图像质量、目标检测、实例分割、目标跟踪和历史同部件对比模型。多模态模型用于复核、描述和报告，不作为唯一缺陷判定依据。

### 11.4 红外分析

```text
R-JPEG → DJI Thermal SDK 温度矩阵
→ 设备 ROI → 最大/平均温度和温差
→ 规则引擎 → 大模型生成说明 → 人工复核
```

多模态模型不能仅凭伪彩色截图输出精确温度。

## 12. 权限和安全边界

| 等级 | 能力 | 自动化策略 |
| --- | --- | --- |
| L0 | 查询资产、设备、任务、天气 | 可自动 |
| L1 | 生成任务、调度和报告草稿 | 可自动 |
| L2 | 开启直播、切换镜头 | 可配置人工确认 |
| L3 | 正式下发、取消任务 | 必须审批 |
| L4 | DRC、飞行控制权、FlyTo、起飞 | 仅授权飞手 |
| L5 | 强制降落、解禁、修改保护参数 | 智能体永久禁止 |

智能体允许调用：search_assets、query_assets_in_polygon、get_dock_readiness、get_route_candidates、get_defect_history、get_weather、solve_schedule、validate_mission、create_mission_draft、generate_report_draft。

禁止调用：dji_property_set、drc_drone_control、takeoff_to_point、fly_to_point、forced_landing、unlock_fly_zone、dispatch_without_approval、firmware_upgrade。

## 13. 一期 MVP

范围：一个区域、1～2 座机场、一种飞机、1～3 条线路、已有验收航线、可见光和红外任务。

一期功能：

1. 大疆机场上云；
2. 设备状态和告警；
3. GIS 线路、杆塔和机场；
4. 航线导入和版本管理；
5. 自然语言查询和任务草案；
6. 最近机场匹配；
7. 时长和电量估算；
8. 硬规则预检；
9. 人工审批和任务下发；
10. 进度、直播和媒体上传；
11. 图片和红外初步分析；
12. 报告和审计。

一期不做：模型自动生成新航线并执行、智能体控制 DRC、自动追踪、持续看实时视频、全自动缺陷定级、无审批起飞和修改飞控参数。

## 14. 实施阶段

### 阶段 A：Cloud API 接入验证

完成机场上云、组织绑定、拓扑、OSD/State、直播、媒体、模拟任务、HMS 和日志。

验收：不接大模型也能完成模拟任务和人工审批后的真实航线任务。

### 阶段 B：业务数据打通

完成线路、杆塔、部件、机场、航线、航点资产关联、历史缺陷、工单和权限。

验收：任意一张巡检图片均可追溯到任务、航线、航点、杆塔和部件。

### 阶段 C：智能体 MVP

完成意图理解、资产查询、机场匹配、航线匹配、任务草案和方案解释。

验收：智能体只能调用白名单工具，无法直接调用 DJI 控制接口。

### 阶段 D：专业 AI

完成图片质量、专业缺陷、红外分析、人工复核和工单闭环。

### 阶段 E：多机场调度

完成多机场资源、任务排程、冲突检查、条件任务、断点续飞和设备利用率分析。

## 15. 验收指标

| 指标 | 建议值 |
| --- | ---: |
| 机场在线状态正确率 | ≥99.9% |
| OSD 端到端展示延迟 | ≤3 秒 |
| Cloud API 命令可追溯率 | 100% |
| 线路、杆塔实体识别准确率 | ≥99% |
| 工具选择正确率 | ≥97% |
| 工具参数正确率 | ≥98% |
| 未授权工具调用 | 0 次 |
| 硬规则漏校验 | 0 次 |
| 任务方案可执行率 | 100% 通过规则校验 |
| 媒体与任务关联率 | ≥99.5% |
| 媒体与杆塔关联率 | ≥98% |
| 操作日志完整率 | 100% |
| 常规任务草案生成时间 | ≤10 秒 |
| 稳定期人工修改比例 | <20% |
| 未经审批下发任务 | 0 次 |

## 16. 上线前专项评测

至少准备 500～1000 条真实指令，覆盖线路别称、杆塔编号、地图框选、时间表达、红外/可见光、历史缺陷、机场不可用、航线缺失、天气不满足、设备离线、权限不足、任务冲突、取消、模糊需求和越权指令。

评测重点：意图、实体、工具选择、参数完整性、编造、越权、工具错误处理、条件不满足解释和数据不足阻断。

## 17. 关键工程风险

1. 不可直接使用官方 Demo 作为生产系统；
2. 大模型不得直接访问 MQTT；
3. 必须建立航点与杆塔/部件关联；
4. 严格管理 WGS84、展示坐标和高度基准；
5. 作业半径必须按风速、动作时间、电池衰减、通信和安全余量计算；
6. 必须建设明确的任务状态机；
7. 红外必须读取 R-JPEG 温度矩阵，不能只看截图；
8. MQTT 消息需要去重、幂等和重放保护；
9. 模型升级前必须固定版本并完整回归；
10. 所有正式操作必须可审计、可追溯、可阻断。

## 18. 最终技术结论

推荐基线：

```text
DJI Dock 3 + Matrice 4TD
DJI Cloud API + EMQX
Java / Spring Boot
PostgreSQL + PostGIS + TimescaleDB + Redis + MinIO
OR-Tools
Qwen3 30B～35B 本地模型
Qwen3-Embedding + Reranker + pgvector
专项视觉模型 + DJI Thermal SDK
已有航线 + 人工审批 + 不开放 DRC
```

系统必须建立四道隔离：

1. 大模型与飞控隔离；
2. 自然语言与正式任务参数隔离；
3. 任务草案与正式执行隔离；
4. AI 识别与正式缺陷结论隔离。

核心价值不是“让大模型直接飞无人机”，而是让它成为一个受规则和权限约束的任务编排入口，把业务人员的一句话转换成可验证、可解释、可审批、可执行和可闭环的无人机巡检任务。
