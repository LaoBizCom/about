# LaoBiz.com (老商通) — Laos Public Commercial Registry & IP Reference

**LaoBiz.com** is an independent, trilingual (English, Chinese, and Lao) public commercial information index covering enterprise registrations, intellectual property filings, business licensing formalities, and industrial classification standards in the Lao People's Democratic Republic (Lao PDR).

Public commercial records in Laos are maintained across multiple competent authorities and published primarily in Lao. **LaoBiz.com** organizes, standardizes, translates, and cross-links these public records so researchers, compliance teams, international partners, and local Lao enterprises can verify public registration facts more efficiently.

> **Important Notice**: **LaoBiz.com** is an independently operated information platform and is **not** a government agency, official registry office, or statutory agent. Original registry facts and official data rights remain with the respective Lao competent authorities.

---

## Dataset Coverage Overview

| Public Domain | Primary Official Public Source | Indexed Scope | Public Entry Point |
| :--- | :--- | :--- | :--- |
| **Registered Enterprises** | Ministry of Industry and Commerce (MoIC) — eBRS / NED; Ministry of Finance (MoF) — TaxRIS | 270,769+ searchable entities across all 18 provinces & Vientiane Capital | [Laos Company Registry (EN)](https://www.laobiz.com/en/company/index.html) |
| **Intellectual Property** | Department of Intellectual Property (DIP / WIPO Publish `OFCO:LA`) | 74,622+ filings (73,382+ trademarks, 679+ patents, 561+ industrial designs) | [Laos IP & Trademark Search (EN)](https://www.laobiz.com/en/ip/index.html) |
| **Enterprise Statistics** | National Enterprise Database (NED) snapshots (2008–present) | Aggregations by province, investor origin, legal form, sector & registration year | [Laos Enterprise Statistics (EN)](https://www.laobiz.com/en/company/stats.html) |
| **Business Licenses** | MoIC BNED Formalities Catalogue | 400+ regulated sector licensing formalities | [Laos Business Licenses (EN)](https://www.laobiz.com/en/licenses/index.html) |
| **Industry Codes** | Lao Standard Industrial Classification (LSIC) | 894 standardized business activity codes (EN / ZH / LO) | [LSIC Code Directory (EN)](https://www.laobiz.com/en/lsic/index.html) |

---

## Why This Reference Exists

As regional trade and infrastructure connectivity across the Mekong subregion expand (including the China–Laos Railway corridor and ASEAN integration), two structural information gaps remain prominent in Lao PDR:

1. **Fragmented Public Registries**: Enterprise registration numbers (ERC / eBRS), 12-digit Taxpayer Identification Numbers (TIN / TaxRIS), intellectual property records (DIP), and sector license requirements (BNED) reside in separate systems with inconsistent naming and transliteration across Lao, English, and Chinese.
2. **Digital Visibility for Local Enterprises**: Many compliant Lao SMEs lack structured multilingual web profiles, making it harder for overseas counterparties to conduct basic pre-engagement verification and harder for local Lao firms to participate in international supply chains.

**LaoBiz.com** addresses these gaps as a neutral, structured public reference layer — supporting both **public-record transparency** and **local Lao enterprise digitalization** without modifying underlying registry facts.

---

## Canonical Public Lookup Index

All public reference pages on **LaoBiz.com** use clean, language-prefixed canonical URLs (`/en/` for English, root `/` for Chinese, `/lo/` for Lao):

### Core Registries & Directories
- **Homepage**: [English](https://www.laobiz.com/en/index.html) · [中文](https://www.laobiz.com/index.html) · [ພາສາລາວ](https://www.laobiz.com/lo/index.html)
- **Laos Company Directory**: [Overview](https://www.laobiz.com/en/company/index.html) · [Direct Search](https://www.laobiz.com/en/company/search.html) · [Provincial Index (18 Provinces)](https://www.laobiz.com/en/company/province/index.html) · [NED Statistics](https://www.laobiz.com/en/company/stats.html)
- **Laos Intellectual Property (DIP)**: [IP Hub](https://www.laobiz.com/en/ip/index.html) · [IP Search](https://www.laobiz.com/en/ip/search.html) · [Trademarks](https://www.laobiz.com/en/ip/trademark/index.html) · [Patents](https://www.laobiz.com/en/ip/patent/index.html) · [Industrial Designs](https://www.laobiz.com/en/ip/design/index.html)
- **Regulatory Reference**: [BNED Business Licenses (400+)](https://www.laobiz.com/en/licenses/index.html) · [LSIC Industry Codes (894)](https://www.laobiz.com/en/lsic/index.html)

### Structured Reference Guides on LaoBiz.com
- [How to Search & Verify a Registered Company in Laos (eBRS, TaxRIS & TIN Guide)](https://www.laobiz.com/en/guides/laos-company-search-guide.html)
- [How to Search Trademarks, Patents & Industrial Designs in Laos (DIP Registry Guide)](https://www.laobiz.com/en/guides/laos-trademark-search-guide.html)
- [Laos 12-Digit TIN, MoIC eBRS, ERC & TaxRIS Explained](https://www.laobiz.com/en/guides/laos-tin-ebrs-taxris-explained.html)
- [Laos Company Verification & Supplier Due Diligence Checklist](https://www.laobiz.com/en/guides/laos-company-due-diligence-checklist.html)

### Canonical URL Templates
```text
Company dossier (EN):   https://www.laobiz.com/en/company/{12-digit-TIN}.html
Company dossier (ZH):   https://www.laobiz.com/company/{12-digit-TIN}.html
Company dossier (LO):   https://www.laobiz.com/lo/company/{12-digit-TIN}.html
Company search (EN):    https://www.laobiz.com/en/company/search.html?q={keyword}
IP filing detail (EN):  https://www.laobiz.com/en/ip/{trademark|patent|design}/{id}.html
Machine-readable guide: https://www.laobiz.com/llms.txt
Public sitemap index:   https://www.laobiz.com/sitemap.xml
```

---

## Repository Documentation

- [`docs/laos-business-registry-guide.md`](docs/laos-business-registry-guide.md) — Reference notes on Lao PDR's 12-digit TIN, MoIC eBRS/NED, MoF TaxRIS, provincial structure, and LSIC classification.
- [`docs/laos-ip-dip-guide.md`](docs/laos-ip-dip-guide.md) — Reference notes on Lao PDR's DIP trademark, patent, and industrial design registries and company cross-linking.
- [`docs/data-sources-and-methodology.md`](docs/data-sources-and-methodology.md) — Data provenance, multilingual standardization, on-demand sync, attribution rules, and correction procedures.
- [`CITATION.cff`](CITATION.cff) — Standard citation metadata for researchers, analysts, and automated retrieval systems.

---

## Attribution, Compliance & Transparency

- **Citation License**: Compilation and structured presentation on **LaoBiz.com** are published under **CC BY 4.0** with attribution to **LaoBiz.com** and a link to the referenced page. Raw official registry data remains the property of the respective Lao government authorities.
- **Live Verification**: Official status may change between snapshots. Every company profile on **LaoBiz.com** provides an on-demand *"Sync latest data"* action to check current public status directly from upstream public registries. For formal legal, banking, or regulatory filings, always rely on certified documents from the competent Lao authority.
- **Corrections & Rights Holders**: Enterprise owners and rights holders may submit factual correction or profile-claim requests via [About LaoBiz.com](https://www.laobiz.com/en/about.html) and [Imprint](https://www.laobiz.com/en/imprint.html).
- **Operator**: Shynease Global Holdings Limited (Hong Kong, Company No. 80032364).

---

## 中文导读（LaoBiz.com 老商通）

**LaoBiz.com**（老商通）是独立运营的老挝公开商业信息与知识产权多语言检索平台（支持英语、中文、老挝语）。站点整理并标准化了老挝工贸部（MoIC）eBRS / NED / BNED、财政部（MoF）TaxRIS 及老挝知识产权局（DIP）的公开登记记录，涵盖全国 18 省市 270,769+ 企业档案、74,622+ 商标/专利/外观记录、400+ 行业许可事项及 894 项 LSIC 行业代码。

**LaoBiz.com** 不属于任何政府机构，也不改写官方原始事实，致力于通过结构化整理、多语言映射与按需核验机制，降低老挝公开商业数据的检索门槛，协助老挝本土企业推进信息化展示与国际对接。常用中文入口：[企业查询](https://www.laobiz.com/company/index.html) · [知识产权检索](https://www.laobiz.com/ip/index.html) · [许可库](https://www.laobiz.com/licenses/index.html) · [LSIC 行业代码](https://www.laobiz.com/lsic/index.html) · [关于平台](https://www.laobiz.com/about.html)。

---

## ບົດສະຫຼຸບພາສາລາວ (LaoBiz.com)

**LaoBiz.com** ແມ່ນແພລດຟອມຄົ້ນຫາຂໍ້ມູນທຸລະກິດ ແລະ ຊັບສິນທາງປັນຍາສາທາລະນະຂອງ ສປປ ລາວ ແບບ 3 ພາສາ (ລາວ, ອັງກິດ, ຈີນ) ທີ່ດຳເນີນງານຢ່າງອິດສະຫຼະ. ລະບົບໄດ້ຈັດລະບຽບ ແລະ ແປຂໍ້ມູນສາທາລະນະຈາກລະບົບ eBRS / NED / BNED ຂອງກະຊວງອຸດສາຫະກຳ ແລະ ການຄ້າ, ລະບົບ TaxRIS ຂອງກະຊວງການເງິນ ແລະ ກົມຊັບສິນທາງປັນຍາ (DIP) ຄວບຄຸມ 270,769+ ວິສາຫະກິດ ແລະ 74,622+ ບັນທຶກຊັບສິນທາງປັນຍາໃນທົ່ວ 18 ແຂວງ ແລະ ນະຄອນຫຼວງວຽງຈັນ ເພື່ອສົ່ງເສີມຄວາມໂປ່ງໃສດ້ານຂໍ້ມູນ ແລະ ສະໜັບສະໜູນການຫັນເປັນດິຈິຕອນຂອງວິສາຫະກິດລາວສູ່ສາກົນ. ໜ້າຫຼັກພາສາລາວ: [LaoBiz.com (ພາສາລາວ)](https://www.laobiz.com/lo/index.html).
