# PDF Processor PRD v0.3

## 1. 产品概述
PDF Processor 是一款基于 Electron 的桌面应用，面向复杂 PDF（不规则表格、扫描件、图文混排）提供结构化提取与导出能力。解析引擎基于 Docling。

## 2. 目标与非目标
### 2.1 产品目标
1. 在 Windows 与 macOS 提供稳定一致的 PDF 结构化处理能力。
2. 提供本地优先与云回退的双路径处理模式。
3. 支持 JSON、Markdown、HTML 导出，方便下游系统接入。
4. 提供可收费的订阅能力与额度管理。

### 2.2 非目标
1. 当前版本不做人工修正编辑器。
2. 当前版本不做多人协作编辑。
3. 当前版本不开放第三方插件生态。

## 3. 平台与兼容性
1. Windows 10+
2. macOS 12+
3. mac Intel + Apple Silicon

## 4. 核心架构
1. Electron 桌面层：负责 UI、任务调度、IPC、打包与升级。
2. 本地解析层：Python sidecar 托管 Docling，负责本地提取。
3. 云解析层：与本地 sidecar 同构 API，作为回退路径。
4. 存储层：海外 R2，国内 OSS。
5. 计费层：Stripe + 微信支付 + 支付宝。
6. 生命周期：处理产物保留 30 天后自动删除。

## 5. 详细功能点（MVP）
| ID | 功能点 | 说明 | 验收要点 |
|---|---|---|---|
| F-01 | 跨平台安装包 | Windows/macOS 安装、升级、卸载 | 双平台可稳定安装运行 |
| F-02 | 双架构支持 | mac Intel + Apple Silicon | 功能一致 |
| F-03 | Sidecar 管理 | Electron 启停 Python 进程 | 异常可自动拉起 |
| F-04 | 文件导入 | 单文件、批量、拖拽 | 可批量创建任务 |
| F-05 | 文件校验 | 格式/大小/密码保护检测 | 错误码明确 |
| F-06 | 任务队列 | 排队、并发、状态机 | 状态完整可追踪 |
| F-07 | 任务控制 | 取消、重试、失败重跑 | 行为稳定 |
| F-08 | 处理模式 | LOCAL_ONLY/CLOUD_ONLY/AUTO | 切换生效 |
| F-09 | 离线锁 | 绝不联网硬开关 | 开启后无网络请求 |
| F-10 | OCR 模式 | AUTO/FORCE/OFF | 模式行为可验证 |
| F-11 | OCR 自动决策 | 页级 OCR + 整文重跑策略 | 命中逻辑正确 |
| F-12 | Docling 提取 | 文本、版面、表格结构 | 复杂表格可输出 |
| F-13 | 导出能力 | JSON/Markdown/HTML | 三格式稳定可用 |
| F-14 | 结果预览 | 原文与结构结果对照 | 可快速判断质量 |
| F-15 | 置信度提示 | 低置信度区域标记 | 风险可见 |
| F-16 | 云回退 | 本地失败自动回退云端 | 回退成功率达标 |
| F-17 | 存储路由 | 海外 R2、国内 OSS | 路由正确 |
| F-18 | 保留策略 | 30 天自动删除 | 生命周期生效 |
| F-19 | 账号体系 | 登录、会话、权限 | 云任务门控有效 |
| F-20 | 免费额度 | 云页数额度扣减 | 计量准确 |
| F-21 | 订阅套餐 | Basic/Pro/Team | 权限一致 |
| F-22 | 支付渠道 | Stripe/微信/支付宝 | 回调幂等 |
| F-23 | 多语言 | zh-CN / en-US 不混用 | 全界面单语 |
| F-24 | 日志脱敏 | 脱敏与屏蔽策略 | 不落原文内容 |
| F-25 | 错误码体系 | 统一错误码和建议 | 易诊断 |
| F-26 | 审计日志 | 支付/删除/权限动作追踪 | 可审计 |

## 6. OCR 与处理流程
### 6.1 主流程（Mermaid）
```mermaid
flowchart TD
A["导入 PDF"] --> B["校验并创建任务"]
B --> C{"离线锁是否开启"}
C -->|是| D["LOCAL_ONLY"]
C -->|否| E["按用户模式执行"]
D --> F["本地 Docling 解析"]
E --> F
F --> G{"本地是否成功"}
G -->|是| H["生成结构化结果"]
G -->|否| I{"是否允许云回退"}
I -->|否| J["失败并返回错误码"]
I -->|是| K["上传并云解析"]
K --> L{"云解析是否成功"}
L -->|否| J
L -->|是| H
H --> M["导出 JSON/Markdown/HTML"]
M --> N["预览与置信度标记"]
N --> O["任务完成并写审计日志"]
```

### 6.2 OCR 自动决策（ASCII）
```text
[Start]
  |
  v
[Parse without OCR]
  |
  v
[Page quality check]
(text_len, garbled_ratio, image_ratio)
  |
  +--> good page ------> keep native result
  |
  +--> bad page -------> run OCR on page
                 |
                 v
[ocr_pages/total_pages > 30% ?]
  | yes                         | no
  v                             v
[force OCR full doc once]   [keep merged result]
  |
  v
[Finish]
```

## 7. 商业化方案
### 7.1 免费与订阅
1. 免费层：本地处理不限量，云处理 200 页/月。
2. Basic：49 元/月，2000 页/月，并发 2。
3. Pro：149 元/月，10000 页/月，并发 5。
4. Team：499 元/月，50000 页/月，团队席位。
5. 超额计费：0.06 元/页。
6. 年付折扣：8 折。

### 7.2 支付渠道
1. Stripe
2. 微信支付
3. 支付宝

## 8. 安全、隐私与日志规范
1. 离线锁开启后禁用云回退、遥测与在线请求。
2. 日志不得记录原文文本、OCR 文本、表格单元格内容。
3. 文件路径、账号标识、设备标识需哈希或脱敏。
4. token、密钥、Cookie 全量屏蔽。
5. 仅保留作业级指标与错误码用于诊断。

## 9. 公开接口与类型
### 9.1 IPC
1. processing:createJob
2. processing:getJobStatus
3. processing:cancelJob
4. processing:exportResult
5. settings:updateProcessingMode
6. settings:updateOfflineLock
7. settings:updateLanguage

### 9.2 引擎 API
1. POST /v1/jobs
2. GET /v1/jobs/{job_id}
3. POST /v1/jobs/{job_id}/cancel
4. GET /v1/jobs/{job_id}/artifacts

### 9.3 关键类型
```ts
type ProcessingMode = "LOCAL_ONLY" | "CLOUD_ONLY" | "AUTO";
type OcrMode = "AUTO" | "FORCE" | "OFF";
type UiLanguage = "zh-CN" | "en-US";

interface CreateJobRequest {
  inputPath: string;
  outputFormats: ("json" | "markdown" | "html")[];
  processingMode: ProcessingMode;
  ocrMode: OcrMode;
  offlineLock: boolean;
}
```

## 10. 验收标准与测试场景
### 10.1 验收指标
1. 作业成功率 >= 95%
2. 非空输出页占比 >= 98%
3. 复杂表格结构 F1 >= 0.82
4. JSON/Markdown 映射一致率 >= 99%
5. AUTO 模式云回退成功率 >= 98%

### 10.2 测试场景
1. 双平台安装、升级、卸载。
2. 三种 OCR 模式行为正确。
3. 离线锁下零网络请求。
4. 本地失败后云回退链路。
5. R2/OSS 路由与 30 天自动删除。
6. Stripe/微信/支付宝支付回调幂等。
7. 中英文切换不混显。
8. 大文件与批处理稳定性。
9. 样本回归：杨三强.pdf。

## 11. 路线图（4-6 个月）
1. 第 1 阶段（1-4 周）：架构 POC 与主链路打通。
2. 第 2 阶段（5-10 周）：OCR 策略、任务系统、离线锁、打包。
3. 第 3 阶段（11-16 周）：云回退、存储、计费与支付闭环。
4. 第 4 阶段（17-24 周）：稳定性优化、灰度、收费上线。

## 12. 明确假设
1. 当前版本不实现人工修正。
2. 当前样本集先从单 PDF 开始，后续扩展回归集。
3. 国内云固定 OSS，海外云固定 R2。
4. PRD 版本号：v0.3，日期：2026-02-17。

## 公共接口/类型变化
1. 新增桌面 IPC 通道与统一任务状态机类型。
2. 新增本地与云同构任务 API。
3. 新增计费套餐与额度模型类型定义。

## 测试与验收清单
1. 跨平台与双架构一致性测试。
2. OCR 策略与云回退功能测试。
3. 订阅支付全链路测试。
4. 存储生命周期与脱敏合规测试。

## 假设与默认值
1. 不做人工修正直到后续版本。
2. 离线锁为强约束能力，优先级高于云回退。
3. 目前先以单样本建立回归基线，后续持续扩展。
