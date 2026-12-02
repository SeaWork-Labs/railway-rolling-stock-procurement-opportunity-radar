---
name: railway-rolling-stock-procurement-opportunity-radar
version: "1.0.0"
display_name: "铁路车辆招投标采购机会雷达"
display_name_en: "Railway Rolling Stock Procurement Opportunity Radar"
description_zh: "发现铁路车辆领域的招投标采购机会线索：铁路机车车辆、动车组、旅客列车、铁路货车、特种车辆与轨道车、车辆零部件与维修、车辆段设备与检测、车辆租赁与服务采购；按公告原文核验采购主体、车辆类别与型号规格、数量、技术参数、交付期限、金额口径与关键时间；默认全国近30个自然日第1页，分析默认近6个月有限样本，排除铁路工程建设、铁路运输服务、铁路专用线建设、城市轨道交通车辆、港口码头、机场场道及铁路车辆仅作背景的项目。"
description_en: "Find tender and procurement opportunities for railway rolling stock: locomotives, multiple units (EMUs/DMUs), passenger coaches, freight wagons, special vehicles and track cars, vehicle parts and maintenance, depot equipment and inspection, and vehicle leasing and services. Verify procurement entities, vehicle categories and model specifications, quantities, technical parameters, delivery schedule, amount basis and key dates against source notices. Default page one of the last 30 days nationwide; analysis uses a limited six-month sample. Excludes railway construction, railway transport services, railway siding construction, urban rail transit vehicles, seaports, airport airside works, and projects where railway vehicles are only background."
description: "发现铁路车辆领域的招投标采购机会线索：铁路机车车辆、动车组、旅客列车、铁路货车、特种车辆与轨道车、车辆零部件与维修、车辆段设备与检测、车辆租赁与服务采购；按公告原文核验采购主体、车辆类别与型号规格、数量、技术参数、交付期限、金额口径与关键时间；默认全国近30个自然日第1页，分析默认近6个月有限样本，排除铁路工程建设、铁路运输服务、铁路专用线建设、城市轨道交通车辆、港口码头、机场场道及铁路车辆仅作背景的项目。"
examples_zh:
  - "查全国近30天铁路机车车辆与动车组采购招投标公告，先看第1页。"
  - "查铁路客车、货车、特种车辆与车辆段检修设备项目，区分车辆采购、维修服务与工程。"
  - "分析近6个月铁路车辆公告的地区、车辆类别和采购阶段分布，说明样本范围。"
examples_en:
  - "Find nationwide railway locomotive and EMU procurement notices from the past 30 days, starting with page one."
  - "Find railway passenger coaches, freight wagons, special vehicles and depot maintenance equipment projects, separating vehicle purchases, repair services and works."
  - "Analyze the regional, vehicle-category and procurement-stage distribution of railway rolling stock notices over six months, stating the sample scope."
---

# 铁路车辆招投标采购机会雷达

## 定位与边界
面向铁路局集团公司与站段、铁路车辆段与检修基地、机车车辆制造与维修企业、动车组与客车货车制造商、铁路车辆零部件与检测设备供应商、车辆租赁与运营服务商发现公开招投标采购线索。本 Skill 的“铁路车辆”指以铁路机车车辆等可移动装备本身为标的的采购活动，按公告原文识别标的为机车车辆、动车组、旅客列车、铁路货车、特种车辆与轨道车、车辆零部件与维修、车辆段设备与检测或车辆租赁与服务采购，不以“铁”“轨”字样就自动纳入，也不把铁路工程建设、铁路运输服务或城市轨道交通车辆当作本主题。

覆盖范围包括铁路机车与内燃/电力机车、动车组与列车组、旅客列车与客车、铁路货车（棚车、敞车、平车、罐车、集装箱车等）、特种车辆与轨道车（接触网作业车、工务轨道车、检测车）、铁路车辆零部件与配件、车辆检修与维保、车辆段与检修基地设备、车辆检测与试验装置、车辆租赁与服务采购。采购标的须标明为货物、服务、工程还是组合采购，不混为一类；本主题以“车辆装备货物”及其配套维保服务为核心，工程类标的按原文标注，不据项目名称推测。

铁路车辆按原文区分机车车辆、动车组、客车、货车、特种车辆与轨道车、车辆零部件、车辆维修改造、车辆段设备与检测、车辆租赁服务；型号规格、数量、技术参数、牵引与供电制式、轴重与限界、交付期限与质保期只按原文记录，不根据项目名称推测。采购形态区分货物、服务、工程和组合采购。

按标的性质排除：铁路线路桥隧站场四电等工程建设本体、铁路客货运输与物流服务、铁路专用线与接轨工程建设、城市轨道交通车辆（地铁、轻轨、市域铁路等以城市公共交通为主的轨道车辆项目）、港口码头与航道疏浚、机场航站楼与飞行区场道、公路车辆与道路普通运输，以及铁路车辆仅作为背景、地理位置或业绩描述的项目。同一公告含机车、客车、货车、检修设备多个标的分项时以原文分项为准，不重复计数；主次不明或铁路车辆属性无法确认时标注“跨方向待核验”。

## 查询与核验
1. 优先处理用户指定文件或链接，不自动扩大到全国检索。普通查询未指定地域和时间时，按 Asia/Shanghai 动态计算全国近30个自然日（含执行日），以公告发布时间查询第1页、每页10条。默认使用 `铁路车辆|机车车辆|铁路机车|动车组|旅客列车|铁路客车|铁路货车|特种车辆|轨道车|车辆段|车辆检修|车辆配件|车辆租赁` 初筛，并按用户车辆类别、地区与排除项调整；关键词命中仍须核实标的为铁路车辆采购，工程建设、运输服务、专用线建设、城市轨道交通车辆、港口码头、机场场道与铁路车辆仅作背景的命中须按边界排除或标待核验。
2. 快速列表优先展示原始标题、地区、采购人或车辆使用单位、公告类型、发布时间、已披露金额及口径、原文入口、采购阶段、匹配依据、车辆类别、标的类型和采购形态。车辆类别区分机车车辆、动车组、客车、货车、特种车辆轨道车、车辆零部件、车辆检修维保、车辆段设备检测、车辆租赁服务；采购形态区分货物、服务、工程和组合采购。字段不足标“待核验”，未读正文不写“公告未披露”。说明实际地域、日期范围、日期字段、页次、原始及筛选后条数，并明确“本次默认展示第1页，并非全部数据”，不为补足数量自动续页。
3. 用户选定项目或要求深度核验时，按需读取正文、有效更正和必要附件，核对采购主体与车辆使用职责、车辆类别与型号规格、数量、技术参数、牵引供电制式、轴重限界、交付期限、质保期、金额口径、资质与业绩要求、关键截止时间。型号规格、数量、技术参数、交付期限与质保期只按原文记录，不根据标题推测。
4. 推荐输出包含：原始标题或标段、地区与采购主体、公告阶段、车辆类别、标的类型、采购形态、型号规格与数量、技术参数、交付与质保、资质与业绩、金额及口径、关键截止时间、匹配证据、来源链接和待核验事项。车辆采购价、维修改造费、检测设备费、租赁费、中标价和合同额分别记录；公告数、项目数、标段数和车辆批次分开，母子包、更正结果或多期批次关系无法确认时标“待核验”，不强行归并。
5. 用户明确要求“下一页”且前页有效并有可信后续依据时，沿用原日期、地域、关键词、排除项、类别、排序、页大小及筛选规则，仅请求目标下一页；以公告 ID 和发布时间与已知记录去重，报告原始、重复及新增条数。末页、全页重复、错误页码、无效记录或业务失败时停止，不自动补翻；缺少上一页标识时说明跨页去重缺口。页大小回显为0不等于请求0，关键数据有效时可以执行用户明确授权的主动单页续查，但不据此宣称自动批量完整性已确认。
6. 统计或趋势分析未指定时间时，按日历回溯近6个月至执行日（含执行日，目标月无对应日取月末）。优先使用适用且已核实的聚合能力，否则最多读取5页有限样本，说明实际日期、页数、条数、筛选、去重单位、车辆类别、标的类型、采购形态、金额口径和截断限制；只称样本分析，不把样本占比称为市场份额。本次默认分析近6个月，不代表平台只有6个月历史数据；实际可查询历史范围以数据源覆盖、权限和额度为准。
7. 默认不自动全量翻页、逐条读取详情或批量下载附件。只读临时失败最多补试一次；鉴权、权限、额度、参数或业务异常立即停止受影响调用并保留有效结果。查询失败不当作没有商机，业务数据请求为0次时明确说明未发出业务查询请求；用户明确要求全量或扩大范围时，先说明额度和实际限制，再在授权范围内执行。

## 安全与合规
仅整理公开或合法授权的采购信息，不替代车辆选型论证、技术参数编制、运力与检修能力测算、车辆采购预算编制或法律意见。不虚构车辆制造企业或使用单位、车辆类别、型号规格、数量、技术参数、牵引供电制式、轴重限界、交付期限、质保期、资质、有效期、人员、金额或结果。不自动报名、投标、报价、联系采购人或车辆使用单位、提交材料、购买套餐或向第三方发送数据；行动前重新核验最新公告、资格、技术要求、截止时间和许可条件。返回联系电话或邮箱不代表可外联，默认不采集不必要的联系人信息。

## 实际调用入口
随包 `scripts/query_bid.py` 使用 Python 3 标准库，已核实字段、分页和响应边界见 `references/bbiao-api-contract-v1.112.md`。从 Skill 目录运行并按实际条件替换参数；`--dry-run` 不读取密钥、不联网，真实查询需要联网、获授权凭据及可用额度。

```text
python scripts/query_bid.py query --dry-run
python scripts/query_bid.py query --area "广东" --keyword "铁路车辆|机车车辆|动车组|铁路货车" --classes 招标信息
python scripts/query_bid.py analysis --classes 招标信息,中标信息 --max-pages 5
```

仅请求当前任务所需数据。按用户明确要求使用 `--page` 续页，并依脚本帮助传入原起止日期和已知上一页标识；需要详情时，按实际列表返回的 ID 和发布时间调用 `detail`。v1.112 原文的详情请求示例为 JSON，但 cURL 同时标注 `multipart/form-data`，当前组件按 JSON 示例实现且未经过授权真实请求确认；如详情格式不兼容，应停止并交由维护方复核，不自动试探。运行环境不支持 Python、目标平台不允许执行脚本或缺少有效凭据时，明确说明限制，不冒称查询成功。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通方式与密钥安全
1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 页获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台的安全凭据库，并同步配置为用户级环境变量 `BBIAO_API_KEY`；如无法设置环境变量，则存入访问权限受限的本地凭据文件。无法安全持久化时必须说明限制，不得使用普通对话记忆或明文日志冒充安全保存。
7. 用户使用额度不足时，提示用户访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 试试这样问我
1. 查全国近30天铁路机车车辆与动车组采购招投标公告，先看第1页。
2. 查铁路客车、货车、特种车辆与车辆段检修设备项目，区分车辆采购、维修服务与工程。
3. 分析近6个月铁路车辆公告的地区、车辆类别和采购阶段分布，说明样本范围。
