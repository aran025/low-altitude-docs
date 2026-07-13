# 新田无人机违建巡检：RTMP 与无人机状态精准匹配方案

## 1. 问题定义

在新田无人机违建巡检中，AI 识别结果来自 RTMP 视频帧，无人机位置、姿态、云台角度等状态来自另一条状态链路。要把识别框准确落到地图或三维模型上，核心不是简单按“服务器收到识别结果的时间”匹配状态，而是要还原“该视频帧被相机采集时”的无人机状态。

首期目标：每条识别结果都能稳定生成候选点位、范围、同步置信度和地图落点；对状态时间差过大、状态质量差、姿态不满足条件的结果做低置信标记，不硬判新增。

## 2. 总体结论

可行方案采用“三层时间轴 + 状态缓冲插值 + 动态延迟校准 + 置信度兜底”：

1. **统一时间基准**：所有服务端统一 UTC 毫秒时间；RTMP 接入服务、状态接入服务、算法服务都记录服务端接收时间。
2. **还原视频帧采集时间**：优先使用端侧注入的帧采集时间；没有端侧时间时，用 RTMP PTS 加会话基准时间，并扣除动态估计的视频链路延迟。
3. **状态按采集时间匹配**：无人机状态进入环形缓冲区，识别结果按视频帧采集时间查找前后状态点，做线性/角度插值。
4. **定位时输出置信度**：输出候选点位时，同时输出状态时间差、状态质量、姿态质量、落图质量，不满足阈值时只进入人工复核或补采。
5. **首期约束飞行条件**：固定航线、固定高度、固定云台角度、稳定速度，降低时间误差被放大的风险。

## 3. 推荐链路

```text
无人机/机场/遥控器
  ├─ RTMP 视频流 → RTMP 接入服务 → 帧索引/PTS → AI 识别 → 识别结果
  └─ 状态流      → 状态接入服务 → 状态缓冲区      → 时间插值

识别结果 + 帧采集时间 + 插值状态 + 云台角度 + 相机参数 + 三维模型/底图
  → 候选点/候选面生成
  → 同步置信度、定位置信度
  → 地图/三维模型展示
```

## 4. 时间字段设计

### 4.1 RTMP 会话表 `rtmp_session`

| 字段 | 说明 |
| --- | --- |
| `stream_id` | RTMP 流 ID |
| `flight_id` | 巡检任务/飞行批次 ID |
| `drone_id` | 无人机 ID |
| `rtmp_ingest_start_ms` | 服务端首次收到该 RTMP 流的时间 |
| `first_video_pts_ms` | 首帧或首个关键帧 PTS |
| `video_delay_est_ms` | 当前估计的视频链路延迟 |
| `clock_offset_ms` | 端侧时钟到服务端时钟的偏移估计 |
| `sync_mode` | `edge_ts` / `pts_delay_est` / `ingest_fallback` |

### 4.2 视频帧索引表 `video_frame_index`

| 字段 | 说明 |
| --- | --- |
| `frame_id` | 服务端生成的帧 ID |
| `stream_id` | RTMP 流 ID |
| `pts_ms` | RTMP/解码后的帧 PTS |
| `frame_ingest_ms` | 服务端收到该帧或解码出该帧的时间 |
| `frame_capture_ms` | 估算或端侧上报的真实采集时间 |
| `is_keyframe` | 是否关键帧 |
| `width` / `height` | 视频分辨率 |

### 4.3 无人机状态表 `drone_state`

| 字段 | 说明 |
| --- | --- |
| `flight_id` | 巡检任务/飞行批次 ID |
| `drone_id` | 无人机 ID |
| `state_capture_ms` | 状态在端侧产生的时间；没有端侧时间时用服务端接收时间修正 |
| `state_recv_ms` | 服务端收到状态的时间 |
| `lat` / `lng` / `alt` | 经纬度、高度 |
| `vx` / `vy` / `vz` | 速度，用于短时外推和误差评估 |
| `yaw` / `pitch` / `roll` | 飞机姿态 |
| `gimbal_yaw` / `gimbal_pitch` / `gimbal_roll` | 云台姿态 |
| `gps_quality` | GPS/RTK/定位质量 |
| `seq` | 状态序号 |

### 4.4 识别结果表 `ai_detection`

| 字段 | 说明 |
| --- | --- |
| `detection_id` | 识别结果 ID |
| `frame_id` | 对应视频帧 ID |
| `frame_capture_ms` | 用于状态匹配的视频帧采集时间 |
| `bbox` | 目标框 |
| `detect_confidence` | 算法置信度 |
| `matched_state_before_id` / `matched_state_after_id` | 插值用的前后状态点 |
| `state_delta_ms` | 识别帧时间到最近状态点的时间差 |
| `sync_confidence` | RTMP 与状态同步置信度 |
| `geo_confidence` | 空间落图置信度 |
| `geo_point` / `geo_polygon` | 候选点/候选范围 |

## 5. 匹配算法

### 5.1 帧采集时间计算

优先级如下：

1. **端侧帧时间优先**：若无人机端、机场端或边缘网关能在视频帧 SEI/metadata 中写入 `capture_ms`，直接使用该值并换算到服务端统一时间轴。
2. **RTMP PTS + 会话基准**：没有端侧帧时间时，使用：

```text
frame_capture_ms = rtmp_ingest_start_ms
                 + (pts_ms - first_video_pts_ms)
                 - video_delay_est_ms
```

3. **接收时间兜底**：如果 PTS 异常或重置，则临时使用 `frame_ingest_ms - video_delay_est_ms`，并降低同步置信度。

### 5.2 状态插值

按 `frame_capture_ms` 在状态缓冲区中查找前后两个状态：

```text
S0.state_capture_ms <= frame_capture_ms <= S1.state_capture_ms
```

位置、高度、速度使用线性插值；航向角、云台角需要先处理 0/360 度跨越，再做角度插值。若有四元数姿态，则使用姿态插值。伪代码：

```pseudo
function matchState(flightId, frameCaptureMs):
    states = stateBuffer[flightId]
    S0, S1 = states.findBeforeAfter(frameCaptureMs)

    if S0 == null or S1 == null:
        nearest = states.findNearest(frameCaptureMs)
        if abs(nearest.state_capture_ms - frameCaptureMs) <= 500ms:
            return extrapolateByVelocity(nearest, frameCaptureMs), LOW_CONFIDENCE
        else:
            return null, NO_MATCH

    gap = S1.state_capture_ms - S0.state_capture_ms
    nearestDelta = min(abs(frameCaptureMs - S0.state_capture_ms), abs(S1.state_capture_ms - frameCaptureMs))

    if gap > 300ms:
        confidencePenalty += HIGH

    ratio = (frameCaptureMs - S0.state_capture_ms) / gap
    matched = interpolate(S0, S1, ratio)
    return matched, confidence(gap, nearestDelta, S0.quality, S1.quality)
```

### 5.3 建议阈值

| 指标 | 建议阈值 | 处理方式 |
| --- | --- | --- |
| 状态前后点间隔 | `<= 300ms` | 正常插值 |
| 最近状态点时间差 | `<= 150ms` | 高同步置信度 |
| 最近状态点时间差 | `150ms - 500ms` | 可落图，但标记中/低置信 |
| 最近状态点时间差 | `> 500ms` | 不做自动新增判断，只进入人工复核/补采 |
| 云台俯仰角 | 接近 `-90°` | 首期高置信落图 |
| 飞行速度 | 稳定且不突变 | 超阈值时降低置信度 |

阈值上线后需要用现场试飞数据校准。经验上，时间误差会按飞行速度直接转为空间误差：

```text
位置误差 ≈ 飞行速度 × 时间误差
```

例如飞行速度 5 m/s 时，200ms 时间误差会带来约 1m 的沿航向误差。因此首期要控制飞行速度并输出 `state_delta_ms`。

## 6. 视频链路延迟校准

### 6.1 首期可落地做法

首期不强依赖改造无人机端，先在服务端做动态延迟估计：

1. RTMP 接入时记录 `rtmp_ingest_start_ms`、`first_video_pts_ms`。
2. 状态流每条记录 `state_recv_ms` 和 `state_capture_ms`；没有端侧时间时先用 `state_recv_ms`。
3. `video_delay_est_ms` 初始按现场链路实测设置，例如通过试飞校准得到默认值。
4. 每次试飞开始做一个同步动作：悬停 3 秒，然后执行一次明显的云台俯仰或机头偏航动作，同时状态流会记录角度变化，视频画面也会出现可观测变化。用该动作估计 RTMP 视频相对状态流的延迟。
5. 同一场飞行中持续统计延迟抖动，超过阈值时降低同步置信度。

### 6.2 推荐增强做法

如果可以改造边缘端或无人机接入端，建议在视频帧写入端侧采集时间：

- H.264/H.265 SEI 写入 `capture_ms`、`frame_seq`、`drone_id`、`flight_id`。
- 状态流也携带同一端侧时钟下的 `state_capture_ms`。
- 服务端只做时钟偏移换算，不再猜测 RTMP 链路延迟。

这是长期最稳的方案，可把“按接收时间猜状态”升级为“按帧真实采集时间找状态”。

## 7. 落图计算

首期建议按接近正射场景处理：

1. 使用目标框中心点和四个角点生成相机射线。
2. 结合无人机经纬度、高度、飞机姿态、云台姿态、相机内参/FOV，转换到世界坐标。
3. 与三维模型、DSM 或地面高度面求交。
4. 中心射线求交点作为候选点，角点射线求交多边形作为候选范围。
5. 若缺少三维求交能力，首期可用近似地面高度兜底，但必须降低 `geo_confidence`。

对于云台接近 `-90°` 的情况，可优先采用简化正射投影；对于斜视角，必须依赖更完整的相机姿态与三维求交，否则只作为低置信线索。

## 8. 置信度设计

最终不要只输出一个点，要输出“点 + 为什么可信/不可信”。

```text
sync_confidence = f(状态时间差, 状态频率, RTMP 延迟抖动, 是否端侧时间戳)
geo_confidence  = f(GPS/RTK质量, 云台角度, 高度, 姿态稳定性, 三维求交质量, 识别置信度)
```

建议分级：

| 等级 | 条件 | 业务动作 |
| --- | --- | --- |
| 高 | 有端侧帧时间或状态差 `<=150ms`，云台接近正射，GPS/RTK质量好 | 可进入新增比对 |
| 中 | 状态差 `150-500ms` 或链路抖动较大 | 可展示候选点，人工复核后入库 |
| 低 | 状态差 `>500ms`、姿态缺失、云台斜视明显 | 不自动入库，建议补采 |

## 9. 调试与验收页面

必须提供一个“RTMP-状态同步调试页”，否则现场问题很难排查。页面展示：

- 当前 RTMP 延迟估计值 `video_delay_est_ms`。
- 每个识别结果的 `frame_capture_ms`、`matched_state_time_ms`、`state_delta_ms`。
- 状态频率、状态丢包、RTMP PTS 是否连续。
- 同步置信度和定位置信度。
- 视频截图、目标框、候选点、候选范围、无人机轨迹点。

验收时至少看三类结果：

1. 正常固定航线：每条识别结果都有落点。
2. 状态短时抖动/延迟：结果降级但不误判新增。
3. RTMP 卡顿或重连：会话重建，PTS 重新基准化，异常结果进入低置信。

## 10. 开发任务拆分

### 第 1 阶段：状态同步与落图

- 建立 `rtmp_session`、`video_frame_index`、`drone_state`、`ai_detection` 字段。
- RTMP 接入侧记录 PTS、帧接收时间、关键帧信息。
- 状态接入侧建立按 `flight_id` 分区的环形缓冲区。
- 实现 `frame_capture_ms` 计算、状态插值、同步置信度。
- 前端地图展示候选点、候选范围、状态时间差、置信度。

### 第 2 阶段：基础建库与新增标记

- 只有高/中置信结果允许进入基础底库。
- 低置信结果进入人工复核或补采，不参与自动新增判断。
- 新增比对时同时比较空间位置、截图、航线批次、采集姿态，避免因为时间错配造成误报。

### 第 3 阶段：现场试飞与优化

- 固定区域、航线、高度、云台角度进行试飞。
- 每次起飞后执行同步动作，用于校准视频延迟。
- 记录 `state_delta_ms` 分布、落点偏差、误报/漏报样本。
- 根据现场数据调整阈值。

## 11. 关键风险与兜底

| 风险 | 影响 | 兜底 |
| --- | --- | --- |
| RTMP 端到端延迟波动 | 状态和画面错位 | 动态延迟估计 + 同步置信度降级 |
| RTMP 断流重连导致 PTS 重置 | 帧时间轴错乱 | 按会话重新生成 `rtmp_session` 和 `first_video_pts_ms` |
| 状态频率低或丢包 | 插值误差大 | 最近状态差超过阈值则低置信/补采 |
| 云台不是正射 | 目标落点偏差大 | 依赖三维求交；无三维求交时低置信 |
| 飞行速度过快 | 时间误差放大为空间误差 | 首期限速，输出状态时间差和速度 |
| 无端侧帧时间 | 只能估计视频延迟 | 首期可用，长期建议 SEI/metadata 注入采集时间 |

## 12. 首期落地口径

首期不要承诺“所有点绝对精准”，应承诺：

1. 每条识别结果都能按帧时间匹配无人机状态。
2. 每个候选点都带同步置信度和定位置信度。
3. 高置信结果进入基础底库和新增比对。
4. 中低置信结果进入人工复核或补采。
5. 现场通过固定航线、固定高度、固定云台角度、稳定速度降低误差。

这样可以形成可演示、可验收、可迭代的首期闭环，同时为后续端侧时间戳增强和三维精确求交预留接口。