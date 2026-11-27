# 老挝企业登记与商业核验参考手册（eBRS / NED / TaxRIS / 12位TIN）

本手册面向在老华商、跨境供应链及市场研究人员，客观说明老挝人民民主共和国（Lao PDR）公开企业登记体系的数据结构，以及 **LaoBiz.com（老商通）** 如何对这些公开记录进行三语整理与核验映射。

---

## 一、老挝核心官方公开登记系统

老挝企业的工商注册、税务登记与行业审批分散在不同部委系统，且更新节奏相互独立：

| 官方系统 | 主管机关 | 公开信息范围 |
| :--- | :--- | :--- |
| **eBRS**（电子企业登记系统） | 老挝工贸部（MoIC） | 企业注册证（ERC）、法律形式、注册资本、法人/代表、注册地址及 LSIC 经营范围 |
| **NED**（国家企业数据库） | 老挝工贸部（MoIC） | 全国企业名录及 2008 年至今按省市、投资来源国、行业划分的统计快照 |
| **TaxRIS**（税务收入信息系统） | 老挝财政部（MoF） | 纳税主体登记、12 位纳税识别号（TIN）核验、税务状态与增值税（VAT）登记状态 |
| **BNED**（经营许可清单） | 老挝工贸部及各行业主管部门 | 400+ 项专项经营许可事项清单（一般营业执照之外的前置/后置审批） |

由于多套系统以老挝语为主且英文/中文音译并不统一，仅靠非正式中文名称或简称往往难以准确核对同一家公司。

---

## 二、核心企业标识字段说明

### 1. 12 位纳税识别号（TIN）
**12 位 TIN（格式：`XXXXXXXXXXXX`）** 是跨工贸部与财政部系统核对老挝企业主体最可靠的唯一标识：
- 老挝历史上的 9 位/10 位旧税号已逐步向 12 位新税号过渡，部分档案会同时关联旧号与新号；
- 在 **LaoBiz.com** 上，每家企业档案以 12 位 TIN 为规范锚点：
  `https://www.laobiz.com/company/{12位TIN}.html`（英文版 `/en/company/{12位TIN}.html`）

### 2. 企业注册证号（ERC / MoIC 编号）
由工贸部或各省工贸厅签发，用于标识商事主体设立档案及法律组织形式（如有限责任公司、独资有限责任公司、合伙企业、国有企业、外国分公司等）。

### 3. LSIC 标准行业分类代码
老挝以 **LSIC（Lao Standard Industrial Classification，共 894 项，基本对齐 ISIC Rev.4）** 规范企业核准经营范围：
- 三语释义索引：[老挝 LSIC 行业代码库](https://www.laobiz.com/lsic/index.html)

---

## 三、全老挝 18 个省级行政区覆盖

**LaoBiz.com** 覆盖万象首都及全国 17 个省的企业档案目录：万象首都（`vientiane-capital`）、万象省（`vientiane`）、琅勃拉邦省（`luangprabang`）、占巴塞省/巴色（`champasack`）、沙湾拿吉省（`savannakhet`）、甘蒙省（`khammuane`）、波里坎赛省（`borikhamxay`）、川圹省（`xiengkhuang`）、乌多姆赛省（`oudomxay`）、博胶省（`bokeo`）、琅南塔省（`luangnamtha`）、沙耶武里省（`xayabury`）、华潘省（`huaphanh`）、丰沙里省（`phongsaly`）、沙拉湾省（`saravane`）、色公省（`sekong`）、阿速坡省（`attapeu`）与赛宋本省（`xaysomboun`）。

- 分省检索入口：[按省份浏览老挝企业](https://www.laobiz.com/company/province/index.html)

---

## 四、合作前基础核验核对清单（非法律意见）

1. **优先核对 12 位 TIN 与法定全称**：避免仅凭中文口头简称或名片抬头确认主体；
2. **核查经营状态与 VAT 状态**：确认工商状态是否正常存续、税号是否已被新号替代、是否具备增值税资格；
3. **对照 LSIC 经营范围与 BNED 专项许可**：矿产、物流、餐饮旅游、医药、金融、电信、农林加工等行业除一般营业执照外通常需另办专项许可，可先在 [BNED 许可库](https://www.laobiz.com/licenses/index.html) 核对口径；
4. **交叉核验名下商标与专利**：在老挝知识产权库查看合作方是否拥有或申请了相关商标/专利；
5. **触发实时状态核验**：在 **LaoBiz.com** 企业详情页点击 **「同步最新数据」**，按需从上游公开渠道刷新最新状态。

---

## 相关延伸阅读（LaoBiz.com）

- [老挝企业数据查询（270,769+ 档案）](https://www.laobiz.com/company/index.html)
- [老挝企业统计数据（NED 2008 至今）](https://www.laobiz.com/company/stats.html)
- [老挝《企业法（修订）》第 33/NA 号中英对照](https://www.laobiz.com/laws/enterprise-law/index.html)
- [老挝企业核验与尽调核对指南（EN）](https://www.laobiz.com/en/guides/laos-company-due-diligence-checklist.html)
