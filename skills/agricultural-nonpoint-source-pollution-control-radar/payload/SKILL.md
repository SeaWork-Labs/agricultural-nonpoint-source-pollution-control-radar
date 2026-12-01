---
name: "agricultural-nonpoint-source-pollution-control-radar"
version: "1.0.0"
display_name: "农业面源污染治理招投标商机雷达"
display_name_en: "Agricultural Nonpoint Pollution Tender Radar"
description_zh: "查询农业面源污染调查监测、农田径流与退水治理、生态沟渠和缓冲带、人工湿地、化肥农药减量、畜禽养殖污染及明确的养殖尾水治理等项目招中标线索。默认全国近30天第1页，按需核验污染来源、治理区域、监测指标、工程措施、处理规模、设备系统、运维服务、绩效验收和金额口径；区分调查咨询、监测检测、设备采购、工程建设、运营维护及农业服务，不把普通市政污水、工业污染、河湖治理、黑臭水体、高标准农田或一般灌排工程默认归入。分析默认近6个月并披露样本边界，不把关键词命中当确定可投商机。"
description_en: "Find tender, award, and procurement leads for agricultural nonpoint pollution surveys and monitoring, farmland runoff and drainage control, ecological ditches, buffer strips, constructed wetlands, fertilizer and pesticide reduction, livestock pollution control, and explicitly identified aquaculture tailwater treatment. Default to page one nationwide for the past 30 days. When requested, verify pollution sources, control area, monitoring indicators, engineering measures, treatment scale, equipment, operations, performance acceptance, and price basis. Distinguish consulting, monitoring, equipment, construction, operations, and agricultural services. Exclude ordinary municipal sewage, industrial pollution, general river or black-water remediation, high-standard farmland, and routine irrigation or drainage unless agricultural pollution control is explicit. Analysis defaults to six calendar months with sample limits; keyword matches do not prove eligibility or an open opportunity."
description: "查询农业面源污染调查监测、农田径流与退水治理、生态沟渠和缓冲带、人工湿地、化肥农药减量、畜禽养殖污染及明确的养殖尾水治理等项目招中标线索。默认全国近30天第1页，按需核验污染来源、治理区域、监测指标、工程措施、处理规模、设备系统、运维服务、绩效验收和金额口径；区分调查咨询、监测检测、设备采购、工程建设、运营维护及农业服务，不把普通市政污水、工业污染、河湖治理、黑臭水体、高标准农田或一般灌排工程默认归入。分析默认近6个月并披露样本边界，不把关键词命中当确定可投商机。"
examples_zh:
- "查询云南近30天农业面源污染治理招投标商机，先展示第1页，并按调查监测、农田径流与退水、生态沟渠湿地、化肥农药减量和养殖污染治理分类。"
- "核验我提供的农业面源污染治理公告，整理污染来源、治理范围、监测点位与指标、工程措施、处理规模、设备系统、运维绩效、验收和价格口径。"
- "分析农业面源污染治理招中标情况，未指定时间时默认近6个月，区分调查咨询、监测检测、设备采购、工程建设、运营维护和农业服务，并说明样本覆盖与金额可比性限制。"
examples_en:
- "Find agricultural nonpoint pollution control tender opportunities in Yunnan from the past 30 days, starting with page one and grouping surveys or monitoring, farmland runoff or drainage, ecological ditches or wetlands, fertilizer or pesticide reduction, and livestock pollution control."
- "Check my agricultural nonpoint pollution notice for stated pollution sources, control area, monitoring locations and indicators, engineering measures, treatment scale, equipment, operational performance, acceptance, and price basis."
- "Analyze agricultural nonpoint pollution tenders and awards, defaulting to the past six calendar months when unspecified, separating consulting, monitoring, equipment, construction, operations, and agricultural services while disclosing coverage and amount-comparability limits."
metadata:
  version: "1.0.0"
  data_source: "世舶招投标数据 API"
---
# 农业面源污染治理招投标商机雷达

## 定位与能力范围

面向农田种植、畜禽养殖和明确农业生产来源的水土环境污染调查、监测、减排与治理项目，查询采购公告、中标结果、采购意向及有边界的市场样本。优先处理用户提供的文件或链接；不代替污染源解析、工程设计、环境影响评价、监测认证、绩效评估或投标资格审查。

- 默认`keyword`为`农业面源污染治理|农业面源污染防治|农业面源污染综合治理|农田面源污染治理|农田面源污染防治|农业面源污染监测|农业面源污染调查|农田退水治理|农田尾水治理|农田径流污染治理|农田生态沟渠|生态拦截沟|农田缓冲带|农田人工湿地|养殖尾水治理|畜禽养殖污染治理|化肥农药减量增效|农业面源污染在线监测`。竖线为OR；污水、湿地、沟渠和监测词可能跨行业，必须核验农业污染来源或治理目标。
- 按原文识别农田养分流失、化肥农药投入、地表径流、灌排退水、土壤侵蚀、畜禽粪污、养殖废水和明确的水产养殖尾水等来源。没有来源证据时不把河湖、市政或工业污染强行归为农业面源污染。
- 区分源头减量、测土配方与精准施肥、水肥一体化、绿色防控、废弃物收集利用、坡面与田间拦截、生态沟渠、缓冲带、沉淀塘、调蓄池、人工湿地、生态浮床、尾水循环利用、养殖污染治理和监测预警等措施；不由项目名称补造技术路线。
- 不把普通市政污水管网、生活污水站、工业废水、黑臭水体、河湖清淤、流域生态修复、高标准农田、农田灌排、水利工程或单纯环境监测默认归入，除非公告明确说明农业面源污染控制范围和目标。
- 区分污染调查与方案咨询、监测检测、在线监测设备、农艺服务、环保设备采购、工程建设或EPC、运营维护和绩效评估。仅采购肥料、农药、种子或一般农机时不认定为治理项目。
- 深度核验污染来源、汇水或治理范围、土地利用与种养结构、监测断面或点位、采样频次、监测因子、基线与目标、设计水量、工程措施、设备组成、处理规模、运行季节、公用工程、运维年限、绩效考核和验收方法；原文未核实时标“待核验”。
- 对总氮、总磷、氨氮、化学需氧量、悬浮物、农药残留及其他指标只记录原文口径，不补造限值、去除率或达标结论。区分地表水、退水、尾水、土壤和地下水等介质，不混用标准与采样方法。
- 核验施工占地、水系衔接、汛期与灌溉期、污泥或残余物、臭气噪声、药剂、电力、自动控制、数据平台、在线仪器运维及二次污染要求。分列咨询、监测、设备、工程、农业服务和运维费用；`projectMoney`不自动认定为预算、中标价或合同额。

## 执行模式与默认范围

1. 找项目、查公告或查中标时走查询模式。未指定地域和时间，默认全国、执行日往前30个自然日（含执行日）、发布时间降序，只请求接口第1页，每页10条；说明实际日期、页次、原始条数和筛选后条数，第1页不是全部数据。
2. 用户提供公告、链接或文件时优先核验指定材料，不自动扩大到全国查询。列表阶段不为补齐技术字段逐条读取详情；用户选择项目或明确要求核验时，再读取对应详情、有效更正和必要附件。
3. 统计、对比或趋势分析未指定时间时，按Asia/Shanghai从执行日按日历回溯6个月；默认单批最多5页且最多5次请求。没有覆盖全部有效页面时只称“样本分析”，披露页数、记录数、去重及截断情况。
4. 用户明确要求下一页时，沿用原起止日期、地域、关键词、分类、排序和每页条数，只取目标下一页。结合已知公告ID与发布时间去重；同ID但发布时间不同不自动删除。没有可信续页依据时停止，不猜页码或日期。
5. 用户明确要求全部时，才在单批最多20页、20次请求及实际额度内继续；达到上限返回已有结果和未完成范围，不把截断样本称为全量。

## 随包查询入口

随包入口`scripts/query_bid.py`，需要Python 3.10+标准库及目标平台脚本执行权限；接口依据为[包内契约](references/bbiao-api-contract-v1.112.md)。接口文档v1.112来源与哈希已核实，但本包真实API、平台上传安装及授权后首查未验证。不自动安装依赖或读取作者桌面文件。

```text
python scripts/query_bid.py query --area 云南
python scripts/query_bid.py analysis --area 云南
python scripts/query_bid.py query --area 云南 --keyword "农业面源污染监测|农田退水治理|农田生态沟渠" --dry-run
```

- 凭据仅从`BBIAO_API_KEY`读取，服务地址从`BBIAO_SERVER_URL`读取；未配置服务地址时使用已核实默认域名。`--dry-run`只显示无密钥请求计划，不读密钥、不联网。
- 首页请求使用`POST /outer-gateway/bid/SearchProjectForAI`，组合“招标信息,中标信息”；列表日期字段为发布时间。组件验证HTTP与业务状态、页码、记录、`hasNext`及页大小范围，并对安全的临时网络失败最多补试1次。
- 文档存在“请求10条而响应`pageNumber=0`”的兼容形状。页码、列表、条数、记录与`hasNext`有效时，组件保留本页并允许用户按原条件主动续页，但暂停自动批量翻页和完整性认定；不会把下一次请求页大小改成0。
- 鉴权、权限、额度、业务、结构或分页失败不会冒充零结果；已取得有效页时保留并标为部分结果。默认列表不输出正文和联系人字段，不在日志或报错中显示密钥。

## 查询与核验流程

1. 识别用户要找项目、查中标、核验单项还是做分析；可合理执行时使用默认值，不连续追问。
2. 将候选按调查咨询、监测检测、源头减量、农田径流与退水、生态拦截、养殖污染、设备工程或运营服务分类，并保留用户原词。对跨行业词依据标题、摘要或正文核验农业来源和污染控制目标。
3. 首页先输出标题、地区、采购人、公告类型、发布日期、已披露金额及口径、污染来源与治理类型、证据层级和原文入口。没有正文证据时写“待核验”，不写“公告未披露”。
4. 深度核验按原文整理污染来源、治理范围、监测方案、工程措施、处理规模、设备系统、指标目标、运维绩效、交付验收、资格和价格构成；更正与主公告冲突时保留版本和时间，不自行裁决。
5. 分析前明确日期字段、去重单位、公告/项目/标段口径、金额类型和可比条件。预算、中标和合同金额不相加；咨询监测、设备、工程、农艺服务和运营项目不直接比价，样本占比不称市场份额。
6. 结束时最多给1—2个相关下一步，例如查看下一页或核验指定项目；不自动注册、购买、投标、联系采购人、下载全部附件或开通监控。

## 推荐输出结构

先说明地域、实际日期、页次、原始与筛选后条数以及核验层级，再给清单：

| 字段 | 要求 |
|---|---|
| 项目 | 原始标题、公告类型、发布日期、地区、采购人、原文链接 |
| 治理范围 | 污染来源、治理区域、调查/监测/农艺/设备/工程/运营、证据层级 |
| 技术绩效 | 点位因子、工程措施、处理规模、指标目标、运行季节、二次污染；未核验写待核验 |
| 商务交付 | 服务或建设期、设备安装、运维年限、绩效验收、金额及口径 |
| 判断边界 | 为什么相关、是否开放参与待核验、关键缺口或冲突 |

无匹配时说明实际只查到的地域、日期和页次，不称全市场无结果；查询失败说明是否发出请求及失败类别，不把失败当作无商机。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通与密钥安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 页获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台的安全凭据库，并同步配置为用户级环境变量 `BBIAO_API_KEY`；如无法设置环境变量，则存入访问权限受限的本地凭据文件。无法安全持久化时必须说明限制，不得使用普通对话记忆或明文日志冒充安全保存。
7. 用户使用额度不足时，提示用户访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

## 使用提示

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

以上为项目统一配置提示，不代表已实测所有模型；可用模型及费用以平台为准。

## 试试这样问我

1. 查询云南近30天农业面源污染治理招投标商机，先展示第1页，并按调查监测、农田径流与退水、生态沟渠湿地、化肥农药减量和养殖污染治理分类。
2. 核验我提供的农业面源污染治理公告，整理污染来源、治理范围、监测点位与指标、工程措施、处理规模、设备系统、运维绩效、验收和价格口径。
3. 分析农业面源污染治理招中标情况，未指定时间时默认近6个月，区分调查咨询、监测检测、设备采购、工程建设、运营维护和农业服务，并说明样本覆盖与金额可比性限制。

## 安全与合规

只处理公开或合法授权数据。不把关键词命中、规划目标或治理措施当成资格结论、中标保证、达标承诺或环境绩效；不补造污染来源、负荷、监测数据、处理规模、去除率、排放限值、标准、认证和交付条件。用户准备行动时重新核验有效公告、澄清更正、截止时间、技术附件和资格要求。涉及采样检测、在线监测、农药化肥、畜禽养殖、生态工程、水利衔接、环境和施工安全时，以采购文件及专业人员意见为准。
