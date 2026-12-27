# 04｜垂直行业商情订阅

> **强制协作规则｜2026-12-27｜所有 AI 和人工协作者必须严格执行**
>
> - 本文件是项目唯一规划与研究台账。**只允许增量更新（append-only），不得覆盖、删除、截断、改写或重排已有记录。**
> - 更新前读取最新 main 版本和 blob SHA；保留旧全文，追加新的日期（北京时间）、执行者、任务编号、证据、结论、状态和下一步。纠错时另加「更正记录」，引用旧段落，旧内容保留。
> - 发生并发 SHA 冲突时重新读取、合并新增内容，不强推或回滚其他协作者。写入后复核旧内容完整、实际 Git diff **deletions = 0**；未通过则停止并报告。
> - 本仓库公开：不得写入私有项目名称或代码、真实客户资料、音频、身份/账户、密码或 API 密钥。涉及这些内容须在另行授权的私有环境处理。
> - 当前仅研究与规划。任何注册、付费、客户联系、合同、发布、采购、真实数据处理或生产系统变更须另经负责人明确批准。历史建议不是执行授权。

## 项目定位

- **优先级：P2，长期自动化订阅实验。** 从可合法再利用的公开商情数据中筛选某一行业（初期候选：水泵/水处理设备）的国际采购机会、项目进展、资格条件和截止日期，交付中文/英文精简报告或可筛选表格。
- 用户购买的是筛选、核验和节省时间，不是免费公开原始数据的简单搬运；不能承诺中标、虚构需求或出售个人联系方式。
- 状态：规划/待验证首个付费客户；没有实际订阅收入。

## 数据与市场依据

- [世界银行 Procurement Notice DS00979](https://financesone.worldbank.org/d/DS00979) 与 [IPF Contract Awards DS00005](https://financesone.worldbank.org/contract-awards-in-investment-project-financing/DS00005) 官方数据提供 CC BY 4.0 授权；确认 [世界银行数据许可](https://www.worldbank.org/ext/en/legal/terms-conditions/datasets)、第三方例外及署名要求。
- [世界银行公开采购商机](https://projects.worldbank.org/en/projects-operations/opportunities?srce=both) 是免费竞争。报告必须比免费列表提供更多可核对价值：截止期、实际设备相关性、采购阶段、资格排雷、变更及去重。
- [UNGM Pro](https://www.ungm.org/Public/UNGMPro) 表明采购提醒/筛选是可收费业务，但 [UNGM 条款](https://www.ungm.org/Public/Pages/Terms) 限制商业化转载或跨站存储。**不抓取或转载其受限内容**，仅作竞品参考。

## 最小交付产品

- 单一垂直行业的 7 天新增机会与修订：国家、项目编号、采购对象和数量（有时）、截止期及当地时区、项目阶段、资格是否未知、官方原文链接及核验日期。
- 区分新招标、已截止、资格预审和已授标；禁止把工程总包公告直接确认为设备采购单、把授标额当实收款。
- 中英双语摘要、可筛选 Excel 或轻量私有订阅视图；不包含私人邮箱、手机号、身份或未经授权的招标附件全文。
- 署名原数据源、日期、授权及修改说明。不自动代客户投标、发送销售邮件或做敏感背调。

## 首月验证与价格假设

1. 先选择一个细分行业和地域；只用授权明确的项目/组织字段，做小样本采集、去重及核验。若 API 不可用，记录而不是绕过限制。
2. 手工复核 30 条公开记录：截止期与阶段与官方一致率目标 100%、重复/错配率目标不高于 10%、资格未知明确标注；不达标先修复。
3. 经负责人批准后验证 3 家独立企业是否愿付费，先做一个周报样本，目标一个人民币 99 元/月的自愿订阅。价格是待验证假设，不是实际客户或收入。
4. 示例：10 家 × 99 元 = 990 元/月毛收入，若支付通道假设 2%、计算和服务器 100 元/月，则余约 870.2 元，未扣税、支持、人工复核、退款和获客。未实际验证；先不采购服务或支付费用。

## 分工（待明确）

- 负责人：确定品类与地域，授权对外联系、订阅合同、开票和退款，确认资质与真实买家反馈。
- 主 AI：审核数据许可、定义分类/资格规则、逐项验收、判断是否有付费价值。
- 执行 AI：定时获取获准的公开数据、去重、筛选、摘要、生成报告及维护来源链；在 GitHub 回传结果。
- 人工：重要资格和术语校验、付费决定及客户关系。

## 停止条件

拿不到合法数据、重复/错配率高、免费产品已满足需求或目标用户不愿付费：减少投入，重新选择垂直领域。不得用未经许可数据或低质自动营销弥补需求不足。

## 追加记录

- 2026-12-27｜Dot｜初始化开放数据订阅规划与验证标准；尚未采集业务数据、通知客户、订阅平台或收费。

### 2026-12-27｜Dot｜04-001：首轮公开数据试采（P0）

**决策更新：项目 04 先行。** 先做一份真实可核验的垂直商情报告，不先搭建收费系统。当前选水泵、水处理设备，覆盖公开国际采购公告；尚未验证订阅付款意愿。

**执行结果（北京时间 12 月 27 日）：**
- 世界银行 [开放采购公告数据集](https://datacatalog.worldbank.org/search/dataset/0037795/world-bank-procurement-notices)（CC BY 4.0）：原 API explorer 请求返回 403，未绕过限制。数据集列出的另一独立官方公开搜索 API（https://search.worldbank.org/api/procnotices）读取成功，关键词 pump 返回 3,454 行、3,442 个不同编号。不能将全部历史记录当新商机：分页出现重复、排序/时间筛选有偏差，且 submission_date 与一条实际原公告截止时间不一致。12 月筛出的候选中，有建筑配套、咨询、已截止等；暂不作为自动发报的可靠截止期来源。
- 欧盟 [TED Search API](https://docs.ted.europa.eu/api/latest/search.html) 实测 HTTP 200，可读取采购公告字段，无需登录；查询条件为 `(classification-cpv = 421221* OR classification-cpv = 429123*) AND publication-date = (20261201 <> 20261227) AND deadline-receipt-tender-date-lot >= 20261227`，scope ACTIVE，取得 21 条候选公告。来源使用和署名须遵循[官方再利用说明](https://docs.ted.europa.eu/ODS/latest/reuse/search-api.html)，具体许可条款与第三方例外仍须核验。未抓取个人联系方式。
- 测试发现仅按 CPV 分类也会出现医疗耗材、发电机、泳池工程等误匹配。必须根据品类、采购对象及标段细分；以下为按官方 API 的公告标题及日期筛选的 **试读样本，不是正式可投标清单**。单条公告网页/XML 在当前访问中未能打开，不推测招标文件要求、投标资格、金额或具体时刻。

#### 样本：欧洲地区水泵／水处理采购机会

| 国家 | 公告采购对象（中文摘要） | 公告日 | API 截止日期（公告当地日期） | 初判 | 官方公告 |
| --- | --- | --- | --- | --- | --- |
| 西班牙 | 可逆电渗析 MKIV 组件供应，涉及苦咸水淡化与再生水系统 | 12/04 | 2027-01-07 | 设备供应 | [845968-2026](https://ted.europa.eu/en/notice/-/detail/845968-2026) |
| 立陶宛 | 水泵、变频柜及压力传感器安装 | 12/07 | 2027-01-08 | 供应＋安装 | [849911-2026](https://ted.europa.eu/en/notice/-/detail/849911-2026) |
| 匈牙利 | 取水设施泵的备件供应 | 12/09 | 2027-01-12 | 备件 | [856431-2026](https://ted.europa.eu/en/notice/-/detail/856431-2026) |
| 西班牙 | 饮用水处理站部分电机泵组更新及砂滤清洗 | 12/15 | 2027-01-15 | 配套工程 | [870143-2026](https://ted.europa.eu/en/notice/-/detail/870143-2026) |
| 葡萄牙 | 采购三套水净化系统 | 12/21 | 2027-01-04 | 设备供应；较近截止 | [888472-2026](https://ted.europa.eu/en/notice/-/detail/888472-2026) |
| 拉脱维亚 | 市政防洪设备采购，包括发电机及水泵 | 12/24 | 2027-01-25 | 混合采购；待核标段 | [902109-2026](https://ted.europa.eu/en/notice/-/detail/902109-2026) |
| 德国 | 供水系统调整的工艺设备配套 | 12/24 | 2027-02-04 | 工程线索，非独立设备订单 | [900288-2026](https://ted.europa.eu/en/notice/-/detail/900288-2026) |
| 斯洛伐克 | Závod 市镇水处理厂改造 | 12/09 | 2027-01-12 | 工程线索，非独立设备订单 | [857115-2026](https://ted.europa.eu/en/notice/-/detail/857115-2026) |

上列所有项目：中国供应商准入、GPA/第三国准入限制、投标语言、资质、本地安装、具体截止时刻尚未核实。项目涉及地区的采购规则不同，不能宣称中国企业一定有投标资格。公告可能修订/撤销，正式交付前复查。

**排除示例：** 罗马尼亚医疗耗材 854865-2026；荷兰应急发电机/油箱 858045-2026；捷克内镜清洗设备 901251-2026。仅匹配分类代码并非真实水处理设备客户机会。

**产品价值假设：** 不是卖原始公告，而是每周从合法来源去重，筛选适合具体出口产品的机会，提供中文摘要、截止期、资格排雷、阶段与变更；对工程型线索和设备采购分级。建议优先水泵/水处理，再按需求扩展水泥/矿山/工业设备；也可验证非招标的项目建设、扩建、采购计划和授标后供应链机会，分别标注采购阶段。

**验收状态：** 公开源首轮获取和候选筛选完成，单条正式核验不足，30 条验收与实际收费均未完成。下一步：查官方许可与适用资格，至少 30 条人工对照截止期/状态/品类，验证周报有可重复增量和修订提醒；制作可供试读的周报，经批准再开展独立客户试用、价格与支付验证。严禁抓取付费会员内容、使用内部客户名单或未经授权对外营销。

### 2026-12-27｜Dot｜04-002：B2B 企业资料库与商情联动（候选扩展）

- 对标 [Apollo](https://www.apollo.io/pricing) 的企业搜索/销售情报/数据点数和 [Hunter](https://hunter.io/pricing) 的域名搜索与验证。Hunter 年付折算 Starter $34/月、Growth $104/月、Scale $209/月（页面报价需重新核对）；商用市场有订阅型竞品，但不证明本项目会成交。
- 不复制付费会员资料、软件或公司数据库：[Apollo 标准订阅禁止外部产品用数据或转售](https://www.apollo.io/pricing)；[Hunter 内容政策](https://hunter.io/transparency/content-policy) 不授权个人层面的资料批量导出再分发或转售。不得获取个人电话、个人邮箱、家庭地址或推断个人身份。
- 可研究可再利用的企业级来源：[GLEIF CC0](https://www.gleif.org/en/about/open-data) 与 [GLEIF API](https://www.gleif.org/en/lei-data/gleif-api/)（法人名称、身份码、状态、国家，覆盖并不等于全部公司）；[英国 Companies House 公司数据产品](https://www.gov.uk/guidance/companies-house-data-products)（法人注册号、公司状态、行业 SIC；仅采集企业字段，不采集自然人记录或可能为住宅的地址；遵守适用法律）。匹配官方采购数据和经许可的企业官网链接。核验具体来源许可、准确性及适用隐私规则；不出售个人数据。
- MVP：以一个行业（如水泵/水处理）为切入点，企业可按国家、行业、采购产品、买方类型筛选；返回企业名、法人编号、官网/公开公司联系页面链接、关联采购公告及可信度、最近核验日期。用真实近期需求区分普通潜客和有采购意图的组织；不承诺采购意向或成交。
- 建议顺序：先做 30 条企业级样本与采购条目的交叉核验；再评估自有数据库、独立开发、许可及成本；数据质量、独立权属和付费意愿得到验证后才建检索网站与收费订阅，不单纯靠出售名单。对外联系、账号注册和费用仍需审批。

### 2026-12-27｜Dot｜04-003：确定双会员等级（商业方案）

同一平台、同一企业级数据模型，不另开独立项目，优先推出基础服务，再增加高级会员。

| 会员 | 核心交付 | 待验证定价 |
| --- | --- | --- |
| 基础商情会员 | 订阅指定行业/地区，接收新增招标、项目采购计划、重要变更、截止期及周报 | 99 元/月 |
| 高级拓客会员 | 含基础权益；企业库检索、行业/国家筛选、企业官网、官方法人标识、关联商情、公开采购信号、可核对的企业级数据导出；按品类定向匹配 | 199–299 元/月，按额度控制成本 |

两档价格均为假设。高级权益须验证企业级数据准确性、合法再利用和更新频率；不以出售私人联系方式为商业模式。先验证30条企业资料与商情可关联性、比较单条数据成本和客户愿付价格，再设计查询/导出额度。所有代码、数据、账户均独立取得并核实权属；未经授权，不复用第三方或单位软件、客户库、历史抓取结果、订阅权限或其他资源。开发经验可以用于原创独立实现。

### 2026-12-27｜Dot｜04-004：单项目、首笔收入优先

负责人决定不贪多，逐一验证项目。当前只推进 04 的基础商情周报；高级拓客会员作为后续升级，不提前研发；其余三个项目暂不启动商业化。第一阶段唯一商业目标为独立客户自愿支付第一笔订阅费（实际到账，而非试用、注册或口头意向）。先完成可信周报样本及可重复生产验证，经负责人批准再邀请试用并验证付款；未收到付费前不扩大行业、开发复杂功能或大量投入。若试点无付费意愿，先复盘价值和需求、调整交付，而非同时启动其他项目。

### 2026-12-27 13:44（北京时间）｜Dot｜04-005：第二次公开源试跑，英国 OCDS 与欧盟截止时刻/GPA 字段

本轮优先完成基础商情周报可靠性验证，不启动高级会员、网站、获客或收费。

**英国 Find a Tender（新增实际 API 测试）：** [英国 2026-10-21 官方说明](https://www.gov.uk/government/publications/procurement-act-2023-short-guides/buyers-and-suppliers-how-to-use-the-central-digital-platform-the-enhanced-find-a-tender-service-html) 明确结构化 OCDS 数据可按 OGL 3.0 再利用；[API 官方指引](https://www.gov.uk/government/publications/open-contracting) 和 [参数文档](https://www.find-tender.service.gov.uk/apidocumentation/1.0/GET-ocdsReleasePackages)。真实 GET 测试 `https://www.find-tender.service.gov.uk/api/1.0/ocdsReleasePackages?updatedFrom=2026-12-01T00:00:00&updatedTo=2026-12-27T05:44:00&stages=tender&limit=100`，按返回的 cursor 下一页读取，HTTP 200，100+23=123 条 release，123 个不同 release ID、122 个不同 OCID；7 天窗口单独试跑为 14 条。响应 license 字段为 OGL 3.0。不能把 release 数当独立商机数；以 OCID+release ID 和版本时间识别修订。服务未提供按 CPV 搜索参数，须在本地解析已获取的分类和标题；遇 429/503 应按 Retry-After 暂停，不绕限制。只输出非个人字段，未保存或转载联系人及标书。

- 以标题水泵、水处理、污水等及 CPV 421221/429123/452521/651 等筛查，本批未找到明确直接设备商机。扩大到水/过滤/排水词及 42122/42912 等代码，筛出两个近似候选但不适合本期：英国 NHS Lanarkshire [120477-2026](https://www.find-tender.service.gov.uk/Notice/120477-2026) 通风与水咨询服务（2027-01-20 12:00Z 截止）；University of Glasgow [119954-2026](https://www.find-tender.service.gov.uk/Notice/119954-2026) 水稳定同位素分析仪（2027-01-28 12:00Z 截止，实验室仪器非通用水处理设备）。均为官方 API 字段，尚未逐条比对网页/原招标文件；未纳入正式周报。样本仅是 API 在特定查询条件下返回的记录，不代表英国全国无其他商机。
- **结论：** 英国数据通路可用，但该批目标品类覆盖弱，不为凑数量加无关线索；暂以 TED 和世界银行的明确相关线索为主。

**TED 二次复跑：** 同 04-001 的原查询，HTTP 200，再次返回 21/21 个唯一公告编号。按 [官方可检索字段列表](https://docs.ted.europa.eu/ODS/latest/reuse/field-list.html) 新增 `deadline-receipt-tender-time-lot`、`gpa-lot`、`submission-language`、`reserved-procurement-lot`、`identifier-lot`。八条旧样本截止日期在两次 API 响应中 8/8 相符，本次均为 cn-standard；以下是实测新增字段，不代表已核实具体投标资格或原招标文件。字段列表是公告层聚合的标段值，多标段、缺失字段不得盲目按数组索引拼接。

| 原样本编号 | API 截止（公告当地时刻及 UTC 偏移） | GPA 字段 | 递交语言 | 标段数 |
| --- | --- | --- | --- | --- |
| [845968-2026](https://ted.europa.eu/en/notice/-/detail/845968-2026) | 01-07 23:59 +01:00 | false | 西语 | 1 |
| [849911-2026](https://ted.europa.eu/en/notice/-/detail/849911-2026) | 01-08 08:00 +02:00 | true | 立陶宛语 | 1 |
| [856431-2026](https://ted.europa.eu/en/notice/-/detail/856431-2026) | 01-12 12:00 +01:00 | true | 匈牙利语 | 1 |
| [857115-2026](https://ted.europa.eu/en/notice/-/detail/857115-2026) | 01-12 10:00 +01:00 | false | 斯洛伐克语 | 1 |
| [870143-2026](https://ted.europa.eu/en/notice/-/detail/870143-2026) | 01-15 13:00 +01:00 | false | 西语 | 1 |
| [888472-2026](https://ted.europa.eu/en/notice/-/detail/888472-2026) | 01-04 23:59:59 UTC | false | 葡语 | 1 |
| [900288-2026](https://ted.europa.eu/en/notice/-/detail/900288-2026) | 02-04 10:00 +01:00 | true | 德语 | 1 |
| [902109-2026](https://ted.europa.eu/en/notice/-/detail/902109-2026) | 01-25 10:00 +02:00（两标段） | true/true | 拉脱维亚语（两标段） | 2 |

所有日期为 2027 年，8 条 reserved-procurement 字段均为 none。GPA true/false 与中国供应商的资格不是同一件事，正式产品必须在官方原招标文件和适用规则核实后标注，不能自动判为可参与。完整性/重复性只验证同一 API 读数，当前单条 XML、网页独立对照仍未完成；30 条验收不能宣称通过。[TED 法律声明的公开索引](https://ted.europa.eu/en/legal-notice) 明确公告通常可商用再利用、编辑内容 CC BY 4.0，有第三方权利与个人数据例外；[官方再利用开发文档](https://docs.ted.europa.eu/api/latest/search.html) 明确开放 Search API 给商业数据使用者，正式周报需署名。下一步只做同一行业周报样本：依实际公告分类与标段识别排除非设备项，复核 30 条原公告和真实截止/资格；不在 API 字段缺失时填猜测值，不将此试采当订阅收入。


### 2026-12-27 15:14（北京时间）｜Dot｜04-006：巴西三条采购原公告交叉核验与数据质量陷阱

本轮研究关注周报真正可付费的差异：跨来源校核截止日期、数量、采购编号和履约门槛，而不是堆积公开链接。未开始销售或外联。

世界银行 P158000 [公开当前机会页](https://projects.worldbank.org/en/projects-operations/opportunities)及以下三条项目详情，与执行机构 CI Brasil [现行采购栏目](https://brasil.conservation.org/iniciativas-atuais/paisagens-sustentaveis-da-amazonia/compras-e-contratacoes/abertas)和该机构发布的三份技术文件核对。采购栏目列出 2027-01-08 巴西利亚时间 18:00（UTC−03:00，北京次日05:00）；不是世行概要中的 00:00。三项都是存量机会（世行12月16日发布），不能算本周新增。技术文件条款仅供本轮独立验证，**未授权其文本商用转载或分发**。下表为自写少量事实核验摘要，不是可直接出售的招标文件。

| 世界银行公开公告 | 独立原始来源核验 | 截止/标识质量风险 |
| --- | --- | --- |
| [OP00488042](https://projects.worldbank.org/en/projects-operations/procurement-detail/OP00488042)：900 台振动潜水泵 | [执行方 ET 58460 技术文件](https://cdn.sanity.io/files/71jmx9y3/production/59d91807b052687cd16e78384e248ab79a350007.pdf)，数量、类别、01-08日期一致；采购方式 RFQ | 世行正文还混有无人机模板文字；应按标题及原始技术文件分类 |
| [OP00488039](https://projects.worldbank.org/en/projects-operations/procurement-detail/OP00488039)：372 个储水箱 | [执行方 ET 58461 技术文件](https://cdn.sanity.io/files/71jmx9y3/production/dae0523b0165a982b9df65099afca626f1d28292.pdf)，数量、类别、01-08日期一致 | 世行正文投递主题复制了无人机项目；执行方列表链接标签与文件内编号不一致，原始文件为 ET 58461 |
| [OP00488045](https://projects.worldbank.org/en/projects-operations/procurement-detail/OP00488045)：净水过滤设备 | [执行方 ET 58462 技术文件](https://cdn.sanity.io/files/71jmx9y3/production/cdddc0f19319d1c40d1985cb7729a56ebc24fb65.pdf)确认900件、01-08日期 | 世行元数据为01-08、正文却写12-18，另有错引其他技术文件；必须标识冲突，原采购方当前页面和技术文件一致支持01-08，但最终变更及准入仍待正式投标前核验 |

**履约排雷：** 三份技术文件均要求短交付周期（采购单发出后15天）及当地交货、巴西发票相关条件，报价含税费与运输，不能简单等同中国供应商可直接出口；对应设备本地合规要求也须核对。这些事实是研究性核验结果，具体要求以采购方文件为准，不复制文件或联系人。世界银行[2025采购规则§3.20](https://thedocs.worldbank.org/en/doc/c84273d1b230aeb2b0b8134de5dc8cd7-0290012025/original/Procurement-Regulations-7th-Edition-Sep-2025.pdf#page=29)一般允许符合资格的各国供应商参与，但该批项目公告引用2016版本，具体适用条款、国家市场方式及进口/税务/交货限制须逐案确定。资格状态仍为“待核”，并非承诺能投标。 

**新验收规则：** 不只按借方参考编号去重（ET 58461 和 58462 原始文件参考号重复，执行方栏目链接标签又有错）；采用官方公告号＋实际采购包/产品和版本来判同一商机；标题、正文、日期和原文不一致一律记录为冲突，优先核对采购方最新正式文件及澄清。来源显示 00:00 且正文无具体时刻时不能擅自补；独立来源核验本轮3条，3/30，尚未达标；核验项目产品及日期不等于投标资格已确认。禁止把来源冲突记录自动发给客户作为确定信息。

**许可边界：** CI Brasil [使用条款第1节](https://brasil.conservation.org/politicas/termos-de-uso)对非数据集下载材料限制为非商业用途，另有数据集使用条件；不可把其技术PDF当成 CC BY 4.0 或复制、翻译、转载至收费产品。本轮仅阅读公开文件交叉核对自写事实，未保存或公开原文、联系人及附件。付费周报仅使用许可确认的数据字段与独立分析，原文件以官方入口链接方式供用户自行核对，不暗示机构背书；若拟商用新增原文件内容，先核实许可并取得必要授权。

**加拿大公共数据源（备选而非扩大业务）：** [CanadaBuys 开放数据](https://open.canada.ca/data/dataset/6abd20d4-7a1c-4b38-baa2-9525d0bb2fd2)现提供活跃公告 CSV，[资源更新记录](https://open.canada.ca/data/en/dataset/6abd20d4-7a1c-4b38-baa2-9525d0bb2fd2/resource/5870de7c-86fe-4d05-8d73-cd412e12fdeb)截至12-25。未实测下载；不优先投入：[联邦互惠采购政策](https://canadabuys.canada.ca/en/buy-canadian-policy/interim-policy-reciprocal-procurement)自2025-07-14原则上限制非贸易伙伴直接参与，另有例外，[官方买方指南](https://canadabuys.canada.ca/en/buyer-s-portal/buyer-s-guide/plan/determine-procurement-strategy/interim-policy-reciprocal-procurement)提供公告资格措辞。后续若加入该源，必须先做准入筛选，不把开放数据等同开放投标。

下一轮重点：继续独立原公告对比至30条；以水泵/水处理单一品类产出精简试读周报，不提前开发高级拓客或收费系统。首笔收入仍未发生。

### 2026-12-27 16:44（北京时间）｜Dot｜04-007：西班牙付费竞品、原始开放数据及投标准入门槛

这轮重点是确认周报卖什么、不能卖什么，而非扩展产品。仅公开资料研究，未注册、购买或外联。

- **竞品证据（C：公开报价，不是实收）：** 西班牙政府开放数据门户于 2026-11-12 收录、11-30 更新的 [Licitaciones al día](https://datos.gob.es/es/aplicaciones/licitaciones-al-dia)，其[公开价格页](https://licitacionesaldia.es/precios)显示基础检索/一次周提醒免费，Starter €9.99/月、Pro €29/月（均未含增值税），Pro 每周最多推荐5条机会、每日提醒、AI核对招标要求与辅助投标准备。[单次采购辅助包](https://licitacionesaldia.es/kit-licitacion) €14.99+VAT，不需订阅。该定价和产品实例印证仅罗列公共链接缺乏差异化，付费卖点在筛选、原文核对、行动建议及变更提醒；并未证实用户数、成交量或本项目付款意愿。首期仍以99元/月假设验证，暂不做资质文件生成或投标代办。
- **可再利用的西班牙原始数据：** [财政部开放数据目录](https://www.hacienda.gob.es/es-ES/GobiernoAbierto/Datos%20Abiertos/Paginas/licitaciones_plataforma_contratacion.aspx)列6类数据，包括全国平台采购、地区聚合、采购方名录及采购前市场咨询。[全国采购源643](https://www.hacienda.gob.es/es-es/gobiernoabierto/datos%20abiertos/paginas/licitacionescontratante.aspx)和[地区聚合1044](https://www.hacienda.gob.es/es-es/gobiernoabierto/datos%20abiertos/paginas/licitacionesagregacion.aspx)按日更新前一日变更，每页最多500条、通过Atom next翻页，另提供月度ZIP；同一采购多版本不能当成多条新商机。[市场咨询1403](https://www.hacienda.gob.es/es-es/gobiernoabierto/datos%20abiertos/paginas/consultaspreliminaresmercado.aspx)可跟踪采购前需求而非已开放投标。财政部[信息再利用条款](https://www.hacienda.gob.es/es-es/paginas/avisolegal.aspx)允许适用文件商用及非商用再利用，要求署名、保留原更新日期/许可元数据、不歪曲、不暗示背书；第三方附件及个人字段另核，本轮仅核实入口及条款，三条Atom直接链接、TED四条原公告PDF未能通过当前网页工具读取，未绕过限制、未取得新独立原文比对。下轮可尝试从官方开放数据下载接口正常获取允许再利用的结构化文件，不能从竞品数据库复制。
- **剔除联合国 UNGM 作为商用数据源：** 虽然其[官方说明](https://help.ungm.org/hc/en-us/articles/360012912939-How-to-be-notified-of-relevant-procurement-opportunities)确认免费查找机会、Pro付费提醒模式，且发现水泵类机会，但[UNGM使用条款§5.2–5.3、§6.9、§7](https://www.ungm.org/Public/Pages/Terms)明确限制内容商用、公开传播、向第三方传递和用于其他服务，未获书面许可不得纳入数据库、收费周报或API输出；本轮仅验证规则，不复述公告或保存联系人，没有联络UNGM。世行[网站通用条款](https://www.worldbank.org/ext/en/legal/terms-conditions)也区别明确另行授权的开放数据与普通网站材料；后者不可默认商用。已确认许可的开放数据集优先，第三方文件仅作独立研究而不转载。
- **欧盟资格门槛：** [WTO中国会员官方页](https://www.wto.org/english/thewto_E/countries_E/china_E.htm)仍将大陆中国列为政府采购委员会观察员；欧盟法院 [Kolin C-652/22（2024-10-22）](https://curia.europa.eu/site/upload/docs/application/pdf/2024-10/cp240183en.pdf) 与 [CRRC Qingdao C-266/22（2025-03-13）](https://eur-lex.europa.eu/eli/C/2025/2491/oj/eng)说明没有互惠采购协定的第三国经营者无同等待遇权；后案同时指出成员国不能在无欧盟授权下自行立法排除第三国经营者。因此 TED 的 GPA true 不是大陆企业准入证明，false 亦不能自动判定资格。按“直投资格已确认／需本地合规渠道核实／仅供应链需求信号／明确限制”分级，原始条款不可见则标待核，不能保证通过、建议绕开限制或假设海外公司即有资格。

本轮结论：基础周报仍不扩大品类；有公开竞品定价，开放数据许可边界进一步明确。独立原公告3/30的验收进度未增加，不能声称完成。下一轮优先在西班牙官方开放源实测可读字段并与TED候选独立核对，或选许可明确且原采购文件可访问的来源，逐步完成可核实样本。暂无首笔付款。

### 2026-12-27 18:14（北京时间）｜Dot｜04-008：国家级源实际获取与5条欧洲旧候选交叉核验

本轮继续单行业基础周报验证。实际从[西班牙财政部643](https://www.hacienda.gob.es/es-es/gobiernoabierto/datos%20abiertos/paginas/licitacionescontratante.aspx)和[1044](https://www.hacienda.gob.es/es-es/gobiernoabierto/datos%20abiertos/paginas/licitacionesagregacion.aspx)官方链接下载Atom，HTTP 200。643首文件16.7 MB，496条更新、483个唯一条目ID、2272个分类字段，时间覆盖12/24 08:05至12/26 19:59（+01）；按原CPV前缀421221/429123及相关西语关键词筛查无目标设备候选。1044首文件9.5 KB、0条，仍含指向历史页的next链接，不能认为全国没有机会；仅验证首文件，不计整个12月覆盖。节日低流量、免费数据单期空缺均可能出现；正式周报不凑数。依法复用结构化源并保留出处、版本日期、许可；不从竞品复制资料。

TED Search API 原查询再次HTTP 200、21条，加入[官方字段](https://docs.ted.europa.eu/ODS/latest/reuse/field-list.html) buyer-name、internal-identifier-proc、procedure-identifier、document-url-lot、estimated-value-proc/cur-proc。原8个候选中有2个采购方处于非本次普通民用市场的特殊监管行业，按试点单一民用范围排除，不继续研究或列为客户商机。余6条中5条已找到国家原始公告、采购平台索引或采购方文件作为独立核对入口，德国旧候选还未核验：

| TED编号 | 独立原始来源及本轮核验 | 截止与资格状态 |
| --- | --- | --- |
| 845968-2026 | Tenerife 水务采购 [官方技术条件PDF](https://contrataciondelestado.es/FileSystem/servlet/GetDocumentByIdServlet?DocumentIdParam=kjG9u1%2FGSe0%2BrFZodX16Kxsj85sFDfxP%2B0gfmBFvrSifA1oC6OctFsGHR8IY5ZJBfCysILfp73lDnXBwrzoRvjlhX%2BIDLWHLhQtV900KZkHDdQD9RyhUmzT4jZ2In4zL&cifrado=QUC1GjXXSiLkydRHJBmbpw%3D%3D#page=5) 标明52套脱盐组件（含9套备件），原文件金额€4,152,033与TED一致，含运输通关、需西语资料；文件签署于2025年，匹配现公告标题及金额但需复查最新版本。 | 1/7 23:59 +01为TED时区字段；采购地加那利群岛与西班牙本土时区有别，未核官方当前提交时钟，不称为已确认当地时刻；资格待核。 |
| 870143-2026 | Tarragona 水务联合体[正式行政条件PDF pp.3–4](https://contractaciopublica.cat/portal-api/descarrega-document/302902448/0252816D1F7ED86CF38F7AAF79A2F033#page=3) 核实预计总值€2,501,160.11，并非可直接投标的基础价：基础价€2,273,781.92，另含10%可变更金额；需供应安装及调试，较高财务/同类项目经验门槛。 | TED 1/15 13:00 +01；原文件规定以平台公告时间为准，未独立确认具体截止时刻，非普通独立水泵订单；资格待核。 |
| 857115-2026 | [斯洛伐克国家官方公告1429238](https://www.uvo.gov.sk/vestnik-a-registre/vestnik/oznamenie/detail/1429238?cHash=e2727048e3dcfae405c8c6a2fca35a83)，ID570783和程序UUID与TED一致；水务改造为供货、工程、试运行的综合包，7个月。 | 国家公告1/12 10:00与TED吻合，斯语电子递交；适合SME字段不等于大陆企业资格。 |
| 849911-2026 | [立陶宛官方公共采购索引](https://viesiejipirkimai.lt/epps/quickSearchAction.do?d-3680175-n=1&d-3680175-o=2&d-3680175-p=64&d-3680175-s=awardDate&latest=true&searchType=cftFTS) 搜索索引记录ID10758792、林业育苗供水设备加安装、状态接受投标、1/8 08:00 EET一致；两源金额均显示0，不能解释为零预算，标记未公布或待确认。直接文件页未打开。 | 截止时刻在官方搜索索引与TED一致，但索引会变化，正式交付前再查当前公告；资格待核。 |
| 902109-2026 | [拉脱维亚国家采购监督局索引](https://info.iub.gov.lv/?publicationType2=competition&withInflections=true) 同采购方及项目标题、1/25截止日、两标段；同一编号还对应另一地区无关项目，不能单凭JNP 2026/154匹配。 | 日期一致，具体10:00+02与标段细节仍仅TED；官方原标书未打开，资格待核。 |

**验收分层：** 原有巴西3条，本轮新增3条独立官方公告/索引的品类及日期交叉比对（其中2条有时刻，1条仅日期），合计6/30。另2条西班牙原文件已做品类与金额/技术条件的部分核验，独立截止时间未完成，故不计入完成数。采购方身份/行业、金额含税及估计/预算性质、地方时区、同号异项目都应作为强制验收字段。尚无任何条目保证中国供应商能直接投标，现阶段只有研究样本，未对外发送或收费。此前20余条仅是自动检索候选，不作合规商机名单。继续只做民用水务设备单行业筛选。

**18:21 同轮补充：** 两个源的官方 `next` 页亦HTTP 200：643第二页500条（14.9MB），命中一条水泵/备件框架协议 002568/2026，但状态ADJ（已授标）、截止2026-08-06，不是开放机会；1044第二页443条（4.35MB），命中饮水机租赁/供应记录 CONTR 2026 0000388831，状态EV（评审）、截止12/23，且品类不符合目标工业设备。两条均排除。这证明不能仅凭最新修改日期或CPV认定新商机，以状态及截止字段再次筛查，授标线索与招标线索分离。本轮共检查1439条版本更新记录，不等同1439个独立商机；未保存联系人。独立核验数量不变。

### 2026-12-27 19:44（北京时间）｜Dot｜04-009：哥伦比亚 SECOP II 数据实测，分阶段重复与前置报名排雷

本轮验证非欧洲的民用水务采购数据，不扩展品类、不注册或商业实施。**哥伦比亚 ANCP-CCE 官方数据集 [SECOP II Procesos de Contratación p6dx-8zbt](https://www.datos.gov.co/Estad-sticas-Nacionales/SECOP-II-Procesos-de-Contrataci-n/p6dx-8zbt)**，实际请求 [元数据API](https://www.datos.gov.co/api/views/p6dx-8zbt.json) HTTP 200，许可字段 CC_40_BY_SA、全国、西语、每日更新。官方[开放数据条款](https://herramientas.datos.gov.co/terminos)允许依法商用，CC BY-SA 4.0要求署名及遵循相同方式共享的适用义务；商业收费服务不能将改编数据库当作无约束独占数据限制再利用。只取组织、采购、状态、金额及项目URL，不采集个人记录；投标附件版权另核，不复制/翻译原附件用于收费。

**实际 API 筛查（无需注册或密钥）：** [SODA JSON接口](https://www.datos.gov.co/resource/p6dx-8zbt.json)，使用文档元数据确认字段，在截止窗口 2026-12-27 至 2027-03-01 前检索标题 BOMBA/TRATAMIENTO DE AGUA/POTABILIZ/ELECTROBOMBA 得7条；扩展至主类别 V1.401515/V1.401517/V1.471015 和标题 BOMBEO/ACUEDUCTO，共21条且ID均不重复，15标Publicado、3评审、2草稿、1待审批。仅为特定查询结果、不是完整行业覆盖。剔除4条非本期普通民用市场的特殊机构条目，不做后续研究；其余17条中顾问、工程、维修或资料征询为主，暂无可确认为独立水泵设备采购的现行直接订单。需独立原公告审核后才可发布。金额零值不假定为免费或无预算；状态Publicado也不等于当前阶段允许递交报价。

- **一项采购、三个ID的真实例子**：San Pablo de Borbur SAMC-SPB-009-2026（CO1.REQ.11488829 / 11530168 / 11544373）分别为意见、意向和递交阶段，均返回同一预算及12/29 17:00截止。采购方[正式公告 pp.6–7,9–13](https://community.secop.gov.co/Public/Archive/RetrieveFile/Index?DocUniqueIdentifier=&DocumentId=906428575&InCommunity=False&InPaymentGateway=False#page=9)确认综合水务工程含泵送和处理设备、约COP 444,203,940.56总预算（API整数444203940）、5个月合同；投标截止相符，**但意向报名早在12/21 16:00、澄清12/24截止**，潜在本地中小企业限制另待最终文件核对。新客户不能因12/29未到就认为仍可投标，不纳入直投机会；可标为已核验的供应链需求信号，需等待公开授标事实。采购方发出日期为12/09，业务编号归一化时保留各阶段及其特有时间，不重复计3条。当前平台详情页未能打开，不宣称最新澄清或资格已确定。
- **又一阶段重复和本地限制**：Aguadas SAMC-SOP-030-2026 两个过程ID（11530664、11544285，意向与报价）；官方[条件文件§2.11](https://community.secop.gov.co/Public/Archive/RetrieveFile/Index?DocUniqueIdentifier=&DocumentId=906634437&InCommunity=False&InPaymentGateway=False#page=28)明确本项目限制哥伦比亚本地中小微企业，且[技术附件](https://community.secop.gov.co/Public/Archive/RetrieveFile/Index?DocUniqueIdentifier=&DocumentId=906634432&InCommunity=False&InPaymentGateway=False#page=1)核为管网工程，非本期水泵设备订单，排除。并非两个独立商机。官方公告还将日程指向另一个编号附件，缺少原始截止核对，不计完整验收。
- Gama SAMC-015-2026 为水厂改造、Amazonas GOB-AMA-LP-016-2026 为综合水务工程，API显示征求意见而非确定可递交；FNA-COT-078-2026 是旧的水泵维修市场咨询而非设备邀标。Viterbo LP-SV-012-2026 [采购方技术附件](https://community.secop.gov.co/Public/Archive/RetrieveFile/Index?DocUniqueIdentifier=&DocumentId=901477054&InCommunity=False&InPaymentGateway=False#page=1)核为管网建设且原附件未核最新截止，排除。无一作为已核实直投。独立核验：此前6/30，本轮1条（Borbur品类+原公告截止）合计7/30，另2个采购包的类别/资格部分核验作负样本；不能用其他阶段、未打开附件或二手聚合商内容充数。
- **跨境准入不同于欧洲：** [哥伦比亚采购机关 C-999/2024](https://relatoria.colombiacompra.gov.co/conceptos/c-999-de-2024/)、[C-1256/2025](https://relatoria.colombiacompra.gov.co/conceptos/c-1256-de-2025/)说明无哥伦比亚住所或分支的外资投标者通常免RUP登记，但必须以合法原始文件直接证明各项资质，保险/担保主体须实际投标者。[外国供应商官方指南 p.8](https://www.colombiacompra.gov.co/wp-content/uploads/2024/08/cce_guia_proveedores_extranjeros.pdf#page=8)同样明确，**不等于免平台账户、投标保证金、经验、文件认证或个别本地限制**。任何直投资格须逐案核实，不建议规避限制。

**下一轮方向：** 巴西[PNCP官方开放数据](https://www.gov.br/pncp/pt-br/acesso-a-informacao/copy_of_dados-abertos)和[查询接口文档](https://pncp.gov.br/manual-consulta/pt-br/latest/catalogo_de_servicos/consultar_contratacoes_com_periodo_de_recebimento_de_propostas_em_aberto.html)提供在受付期的采购与源系统链接；尚未实测，需核实具体商业许可、原公告和准入。先找到供应设备明细可独立复检的低门槛民用候选，取得可信样本；不能因查询命中数量多即认为可成交。目前尚未收到首笔收入。


### 2026-12-27 21:14（北京时间）｜Dot｜04-010：巴西 PNCP 实际接口限流与第一期周报验收样式

**巴西官方开放数据：** [PNCP开放数据](https://www.gov.br/pncp/pt-br/acesso-a-informacao/copy_of_dados-abertos)明确可无账户查询及下载供应用处理；[联邦 Decreto 8.777/2016 第2、3、4条现行文本](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2016/decreto/d8777.htm)允许自由使用联邦开放数据，联邦持有经济版权的数据库可免费使用，第三方版权另有条件；原数据署名、源日期、版本均保留。PNCP还汇集州、市及第三方系统数据，不能把联邦通则当成一切附件或所有地方来源的独立商用授权，需按来源确认。没有下载任何受限附件或记录采购联系人。

**实际请求：** [API 2.0 §9.5](https://pncp.gov.br/manual-consulta/pt-br/latest/catalogo_de_servicos/consultar_contratacoes_com_periodo_de_recebimento_de_propostas_em_aberto.html) GET `https://pncp.gov.br/api/consulta/v1/contratacoes/proposta?dataFinal=20270103&codigoModalidadeContratacao=6&pagina=1&tamanhoPagina=50`（电子竞价，开放提案期）。50条分页成功，截止1/3、1/10、1/31分别返回总计2443、6507、11602条采购记录，各实际读取首50条但尚未完成字段审计或品类筛选，不作为目标行业数量。文档称可设500条，实际500与100均HTTP400（页长无效）；随后50条分页请求遇HTTP429，已停止，不更换身份、代理或绕过限制。下一次按服务允许的低频率、50条单页、增量查询，对429遵守Retry-After（若有），没有新证据则不继续批量请求。不能声称巴西新增水泵订单已找到或全量覆盖。接口提供采购唯一控制编号、状态、源系统链接、项目金额及收件日期；可在后续有明确小范围候选时核对明细与变更，不盲目下载全国数据。

**跨境资格：** [巴西联邦采购外国供应商指引](https://www.gov.br/compras/pt-br/nllc/legislacao-14-133-por-tema/fornecedores/fornecedores-estrangeiros)及[IN SEGES/MGI 53/2023](https://www.gov.br/compras/pt-br/acesso-a-informacao/legislacao/instrucoes-normativas/instrucao-normativa-seges-mgi-no-53-de-28-de-dezembro-de-2023)明确可由未在巴西营业的外国企业通过SICAF提交等效资格文件（适用范围为联邦直接、自治机关及基金会）。这不是所有州、市及采购方式的资格保证；币种、翻译认证、履约主体、税务、交货地按原始招标规定逐案查证，不建议规避准入。

**第一期周报内部版式验证（仅研究，不是可直接投标清单或实际对外产品）：** 以此前当日7/30条的独立来源核验作为样本；不重复计数。采购字段只来自允许再利用的结构化公告，另外以原公告核对风险、不复制原始附件或私人信息。下列为其中三种典型分类：

| 研究样例 | 开放数据/原文入口 | 当前审阅结论 | 客户应看到的下一步 |
| --- | --- | --- | --- |
| 巴西水泵采购 | [世行 OP00488042](https://projects.worldbank.org/en/projects-operations/procurement-detail/OP00488042)；[采购方公告目录](https://brasil.conservation.org/iniciativas-atuais/paisagens-sustentaveis-da-amazonia/compras-e-contratacoes/abertas) | 原公告与聚合截止存在冲突；已核验为设备需求，但尚不能断言中国企业可投标。原采购方资料商业复用受限。 | 仅提供源链接、冲突提示；正式样刊在取得可商用结构化字段前不展示受限附件内容，先核实当地交付及资格。 |
| 欧盟水务改造综合项目 | [TED 857115-2026](https://ted.europa.eu/en/notice/-/detail/857115-2026)；[斯洛伐克原公告1429238](https://www.uvo.gov.sk/vestnik-a-registre/vestnik/oznamenie/detail/1429238?cHash=e2727048e3dcfae405c8c6a2fca35a83) | 原公告日期与TED吻合，为综合项目，不是独立泵设备订单；资格待核。 | 归为供应链信号而非直投；先确认项目是否存在可分包的独立供货需求。 |
| 哥伦比亚水务工程 | [SECOP II开放数据](https://www.datos.gov.co/Estad-sticas-Nacionales/SECOP-II-Procesos-de-Contrataci-n/p6dx-8zbt)；[Borbur原公告](https://community.secop.gov.co/Public/Archive/RetrieveFile/Index?DocUniqueIdentifier=&DocumentId=906428575&InCommunity=False&InPaymentGateway=False#page=9) | 编号多个阶段应合并，前置意向期已结束，不能用尚未到期的报价截止推断仍能报名。 | 从直投清单排除；标为阶段结束，若未来有公开授标，可另列供应链信号。 |

**首期验收指标与下一轮：** 报告首页必须同时显示「确认可直投」「资格待核」「综合项目/供应链信号」「排除：前置已截止/限制」四类及数量；目前确认可直投为0，不把未通过的候选包装成付费机会。独立原公告品类+截止核验仍7/30。优先补充能找到低门槛直接供货采购的国家源，并对已核样例复查变更；首次样刊仅一页，交付前必须再次确认当期状态、许可、时区和字段，不因30条验收目标添加无价值条目。已有证据足以验证风险筛选有意义，但没有客户付款证据；商业目标仍为首笔收入，不扩大品类、不建网站、不增加高级会员、不实施营销。下轮可查巴西小范围官方查询是否恢复，或转至许可明确的另一国结构化源。 


---

## 2026-12-27 22:14（北京时间）｜Dot｜04-P0.1｜项目推进正式启动：第一版最小商业方案（待评审，未定版）

**负责人决定：** 当前只推进04。前期先做方案，从不同角度反复讨论、权衡、完善2–3次，确认版本后才进入实施。其后每轮仅实现、优化或升级一个点，逐步迭代，不能一次做成品；在已有90分钟定时任务中持续推进，不同时另开冲突任务。其他项目及高级拓客会员延后至首笔实际收入验证后再评估。可由其他AI分担独立研究/复核，主负责人审核验收，不以协作者声称完成作为实际完成。工作历史、评审、分工、结果均增量记录本文件；不覆盖既有内容。

### V0.1：先售一页差异化商情服务，而不是先开发网站

- **唯一目标：** 第一笔独立客户真实到账的服务收入（暂试99元/月，四期周报；非注册、免费试用或口头承诺）。首个客户先选有实际出口能力、产品线明确的民用水泵/水处理设备企业，而非泛外贸行业；不使用任何雇主资源、私有代码、付费数据库或个人联系人。
- **对比三种低成本入口：** A. 通用招标聚合，容易自动化但免费替代多、噪声高，淘汰；B. 针对一种产品筛选具体采购及投标障碍，价值更明确，当前首选；C. 授标方/工程商/经销商采购前信号，潜在价值大但订单真实性和后续采购时间不确定，作为单独栏目试验，不混称可投标。先验证B能否形成有效样刊，若30条对照仍无可执行机会，比较C是否能提供可行动、有据可查的供应链信号；不假造直接订单、不机械凑数。
- **第一期格式：** 一页中文摘要（目标产品、新增/修订、截止期/时区、阶段、关键信号与风险）+ 最多5条核心机会及少量真实排除例。每条含官方来源、核验时间、法定资格/前置报名、产品规格/数量、交付地及期限、预算性质（无数据写未知）、最值得做的下一步。只保留许可明确可再利用的事实字段，第三方受限材料仅供核验不转载。两轴分别为：①准入「可直投／待核／供应链信号／排除」；②具体产品与履约适配「可报／先核／不报」，注明最大障碍及下一步，例如电气规格、量程、认证或交付。绝不把一个相似标题当作可成交订单；客户未提供产品规格时不判定“可报”。
- **数据最小闭环：** 先用已实测的 TED、World Bank 许可明确数据及 SECOP II；英国源备用，巴西 PNCP 限流先暂停，不追求覆盖全球。采集记录→按统一编号/标段/日期去重→只匹配民用产品→原公告核对→识别版本和截止变动→只保留证据明确、有实用价值的行→输出周报→另一AI独立抽查。禁止抓取受限付费库、违规自动化、绕过429/CAPTCHA、采集或出售私人联系方式。人工最终复核重点金额、数量、时区、产品规格与准入。先使用临时数据和现有 Markdown 研究记录，不建新网站和数据库、不申请支付账户、不产生费用。
- **止损及验收：** 现已7/30条独立品类+日期核验，0条确认可直投。补齐30条独立样本作为质量基准（含排除样本）；任何正式列入机会的条目都要核实当前日期、来源权利、采购阶段与相应关键字段。样刊至少有1条能通过所选具体产品范围及准入的正向例，或由负责人明确同意改做有行动价值、独立核验的供应链信号版；没有就继续调整范围，不发布虚假绿色状态。两轮同源复跑可复现实质变化；复核采集耗时、误报和漏报样本数（不声称未知全集召回率）。任何关键矛盾未解决必须标注或剔除。单次初期成本假设仅合法开放数据及现有工具，不支付额外费用；实际记录处理时长、每期成本、人工核验时间。假设99元四期，单期收入24.75元/客户，先证明生产边际成本和售后负担足够小；首位付款验证后再定价，不能仅凭价格推算净利润。
- **获客与成交路径（待定版及明确授权后）：** 先选3家与产品高度相关的独立企业、通过合规公开企业业务渠道作个性化邀请，先给一页样刊，询问最需要“可投标订单”或“采购/授标信号”、愿意为哪些产品和市场付费。确认明确服务范围、四期交付与退款/取消规则、支付合规和税务；以一位实际付款为成功，若3家反馈均不愿支付，先调整交付价值再验证，不进行群发。未授权不联系对外企业、发布、收费、注册、购买服务或制作实际销售宣传。

### 前期2–3轮评审与版本门（每次只变更一个方向）

| 评审任务 / 预计轮次（北京时间） | 目标与可验收产物 | 状态 |
| --- | --- | --- |
| 04-R1｜12/27 22:44 第一轮：产品与买家价值 | 对比B与C，针对实际民用产品的样例进行正反双向产品适配核查；列最大阻碍、下一步，选择试点卖点；追加V0.2的单项修改和理由。 | 待执行 |
| 04-R2｜12/28 00:14 第二轮：数据和质量 | 确定最小可维护数据源、许可、更新频率、可重复采集/版本检测与人工QA成本；用已核样本、失败样本验收并提出V0.3修改。 | 待执行 |
| 04-R3｜12/28 01:44 第三轮：付费闭环与反证 | 比较99元订阅与单期试用、付款/交付成本、客户验证和止损；将前两轮反证、分歧、尚未核实项纳入最终候选方案V1.0。 | 待执行 |
| 04-GATE｜三轮评审结束 | 整合并提供负责人确认；可在确认前继续低成本研究、样例核验与完善方案，但不启动实际产品开发、收费、对外销售。若仍有关键问题，明确待证与最小下一步，不为定版而定版。 | 待确认 |

**分工与协作：** 主AI负责制定方案、审查来源/许可、核对AI输出、版本门和账本；如需并行独立验证，可将R1/R2/R3中的一个小任务分派给协作者，明确只使用公开、许可允许数据、无费用/外联，与主流程错开不重复。任务账单记录 TASK-ID、指定评审版本、指派对象（角色名）、分派时间、预期产物、状态、证据、复核结论，不公开私人账号/邮箱。未实际分派就写“待派”，无法确认协作者回复不宣称完成。每轮按工作记录顺序完成，不重复派相同任务。

**批准后实施草案（不作为现在的执行授权）：** I1 完成单一试点产品和标准字段；I2 只实现一个合法数据源的增量采集；I3 去重/变更监控；I4 商品适配和资格排雷；I5 独立质量验收；I6 生产首期一页样刊；I7 经确认后小范围试读及收款验证。每轮选择单一小任务并设置可验证测试指标，验收通过后再开始下一轮；失败先修复，不堆新功能。各步增量记录，代码及产物按后续获准的独立项目工作区管理，当前README仍是唯一规划与评审记录。


### 2026-12-27 22:44（北京时间）｜Dot｜04-R1｜V0.2：从“招标机会”改为“采购行动决策”，验证前置计划与直投反证

**独立评审方向：** 产品定位和真实买家价值，不做研发、不扩大行业、不变收费方案。先从此前7条核验的风险排雷出发，重新寻找一个有可核产品范围的正向早期信号，以及一个表面可报但实际未知/不适配的直接采购；不把公开产品目录当成客户，也不记录研究中的个人联系人、私人企业资料或既有单位资源。R1结论由主AI核验；没有委派外部协作者。

**正向信号（C，确有采购规划和品类匹配，不是已开放招标或通过资格）：** 英国 United Utilities 的 PRO004888 / OCID `ocds-h6vhtk-07cc53` 。[英国官方结构化开放 API](https://www.find-tender.service.gov.uk/api/1.0/ocdsReleasePackages/ocds-h6vhtk-07cc53)实测HTTP200、OGL3.0、仅1条release，115626-2026，12/07 13:37:35Z，tag=planning，tender及10个标段状态均planned，预计截止字段2027-02-28 23:59:59Z，采购包估计£65m未税、£78m含税；不能当成确认支出或单一标段预算。[Sell2Wales官方公告](https://www.sell2wales.gov.wales/search/show/search_view.aspx?ID=DEC685688&catID=)核实为计划发布1/18/2027、预计招标截止2/28（摘要显示3/1，保留时区/显示差异）、包括安装/维护在内的十个标段；[采购方自己的采购计划页](https://www.unitedutilities.com/corporate/about-us/governance/suppliers/procurement-pipeline)同编号却列2027年11月预计启动、£60m、120个月，存在时间与金额冲突；Sell2Wales还显示范围£65m–650m且多个标段重复金额，不能简单相加。展示为“计划日期存在冲突，核实正式公告后再决定”，不预测中标或询价。此例解释为何要把计划阶段纳入早期预警，等到开放日期才开始准备可能错过提前了解资格的机会。

- **产品轴正向到品类、未通过具体型号：** [一个公开国内泵制造商的立式多级泵产品系列](https://www.cnppump.com/product/High_Efficient_Light_Vertical_Multistage_Centrifugal_Pump_CDM_CDMF_3870.html)与计划的第8标段产品类别相符，公开资料亦有同一品牌过去与英国本地供货渠道合作的证据（[公开历史规格册](https://www.ttpumps.com/pub/media/datasheet/CDL.pdf#page=1)；历史资料不证明现行合同或授权）。该标段尚未发布完整技术、业绩、安装、维保及实际报价条件，不能判定具体型号达标或实际有当地合作安排。结论“先核”，不是“可报”；建议等待正式公告并由真实企业提供产品规格、当地售后及资格证据后再评价。合法性轴为“采购前信号/待核”。英国[最新官方竞争投标评审指引](https://www.gov.uk/government/publications/procurement-act-2023-guidance-documents-procure-phase/assessing-competitive-tenders-html)及[条约供应商指南](https://www.gov.uk/government/publications/procurement-act-2023-guidance-documents-define-phase/guidance-treaty-state-suppliers-html)明确存在依法排除非条约供应商及其分包安排的权限；不能视经销商或本地注册为可规避限制。只建议核查正式规则，不建议规避。公开厂商网页及历史规格册仅用于事实验证，不复制内容或联系企业。

**反向直投样例（B）：** [南非Tswelopele市政采购官方页 FWPQ 26/2026-27](https://www.tswelopele.gov.za/fwpq-no-26-of-2026-2027-pumps-motors-and-coupling/)及[其正式采购文件 pp.1–2](https://www.tswelopele.gov.za/wp-content/uploads/2026/12/FWPQ-NO-26-of-2026-2027-PUMPS-MOTORS-AND-COUPLING.pdf#page=2)均显示当前拟于1/13 12:00当地时间截止，采购允许指定品牌的等效泵及配套品，但须证明等效条件，并有CSD注册号、SARS税务合规和签署表单要求。不能仅凭公开[同类端吸泵产品系列](https://www.cnppump.com/product/End_Suction_Centrifugal_Pump_NISO_NIS_NISF.html)认定某一型号等效；需真实采购方工况、品牌等效证据及实际供应商资格。[南非财政部CSD注册说明](https://secure.csd.gov.za/Account/RegistrationProcess)进一步支持注册并非单纯填邮箱。当地合规与交付条件未满足时为“资格待核/不报（除非补足所需证明）”，不自动推断所有外国企业无资格。市政页面及附件商用复用许可未确认，故只作内部研究反证，不转载技术明细入收费产品或建立南非数据源。此前巴西已核案例的产品适配亦不能由宽泛产品标题推断；未新增核验数。

**C的第二个支持性/限制性证据（供应链阶段）：** [世行2026-12-13公开授标公告 OP00487225](https://projects.worldbank.org/en/projects-operations/procurement-detail/OP00487225)显示越南项目VL2-PW-1.1A污水处理和泵站工程的正式授标日期早于12月公布，合同工期730日；证实公告发布日期、实际授标日期、未来供货机会是不同概念。承包商确有公开法人身份，但既有投标可能已约定设备及供应商，不得把获标方当作已确认待购客户，也不在公开台账复制个人实际受益人资料。该公告仅用于核验阶段，待适用的世行 CC BY 数据集记录与实际后续独立采购信号查明再决定能否列入样刊；没有确认新的采购单或客户采购意向。

**V0.2 单点修改（拟议、待最终批准）：** 将基础周报的卖点由“给你几条招标链接”改为“让出口销售知道现在要做什么、什么暂时不要投入报价”：同一产品族内，优先列官方采购前计划/将要开放的项目，单独列真正通过资格及产品条件的直投；已授标只列有明确后续供应链迹象的信号，不能自动推断有未采购设备。每条须标出阶段、证据日期、两轴状态、唯一最大障碍和下一步。保持单一细分产品，不增加数据库/高级会员。B优点是即时可报价、但受限于资格和产品明细；C可提供准备窗口、但时间容易变、没有保证订单的价值；本轮1个可核实的采购前信号通过品类预筛，却无一达到完整可直投/可报门槛，暂且**把C作为第一期试读的优先候选，B作为严格放行的栏目**，此为候选方案非已确认商业方向，需要后续两轮和负责人同意。若R2无法从开放许可数据稳定产生这种有行动价值的信号，则撤回C优先假设，先缩小细分领域或继续验证；不做无法重复的单次人工挖掘。7/30独立品类及实际截止核验不变（规划估计时刻、同一发布方网页及附件、已授标未核现场均不凑数），0条确认可直投。R1评审完成，正向直投验收尚未通过；下一轮R2应检验UK开放数据含planning的增量/复跑能力与时间成本，以及World Bank、TED是否形成最小互补。查询接口补充：OCID作query参数HTTP400，需放入已公布的路径，针对本例一次读取成功；不在本轮建系统。无付费、无对外联系、无实施、无新增个人数据。
