# Laos Business Registry Reference Guide (eBRS, NED, TaxRIS & TIN)

This reference document explains how public enterprise registration records are structured in the Lao People's Democratic Republic (Lao PDR) and how **LaoBiz.com** maps these public datasets for multilingual lookup and preliminary verification.

---

## 1. Core Public Systems in Lao PDR

Enterprise registration and tax records in Laos are published across distinct ministerial systems:

| System | Responsible Authority | Primary Scope |
| :--- | :--- | :--- |
| **eBRS** (Electronic Business Registration System) | Ministry of Industry and Commerce (MoIC) | Enterprise registration certificates (ERC), legal form, capital, legal representative, address, and business activities (LSIC). |
| **NED** (National Enterprise Database) | Ministry of Industry and Commerce (MoIC) | Nationwide registry directory and historical statistical snapshots (2008–present) across provinces, sectors, and investor origins. |
| **TaxRIS** (Tax Revenue Information System) | Ministry of Finance (MoF) | Taxpayer registration records, 12-digit TIN verification, tax status, and VAT registration status. |
| **BNED** (Business License Formalities) | Ministry of Industry and Commerce (MoIC) & line ministries | Sector-specific operating license requirements (400+ regulated formalities) required after general enterprise registration. |

Because these systems operate independently, an entity's commercial registration record and tax registration record may update on different schedules, and official entries are typically recorded in Lao script with varying English transliterations.

---

## 2. Understanding Key Identifiers

### 12-Digit Taxpayer Identification Number (TIN)
The **12-digit TIN** (format: `XXXXXXXXXXXX`) is the most reliable primary key for identifying a legal entity across MoIC and MoF records in Laos.
- Historical 9-digit or 10-digit tax numbers were progressively migrated to the 12-digit standard.
- On **LaoBiz.com**, each enterprise profile is anchored to its canonical 12-digit TIN:
  `https://www.laobiz.com/en/company/{12-digit-TIN}.html`

### Enterprise Registration Certificate (ERC) / MoIC Number
Issued upon commercial incorporation through MoIC (or provincial Departments of Industry and Commerce). It identifies the enterprise's commercial filing and legal form (e.g., Limited Company, Sole Limited Company, Partnership, State Enterprise, Foreign Branch).

### LSIC Business Activity Codes
Lao PDR classifies permitted commercial scopes using the **Lao Standard Industrial Classification (LSIC)** — aligned broadly with ISIC Rev. 4 across 894 standardized activity codes.
- Browse standardized trilingual definitions: [LSIC Industry Codes on LaoBiz.com](https://www.laobiz.com/en/lsic/index.html)

---

## 3. Geographic Coverage (18 Administrative Units)

Public registry coverage spans Vientiane Capital and all 17 provinces:

- Vientiane Capital (`vientiane-capital`), Vientiane Province (`vientiane`), Luang Prabang (`luangprabang`), Champasak (`champasack`), Savannakhet (`savannakhet`), Khammouane (`khammuane`), Bolikhamxai (`borikhamxay`), Xiangkhouang (`xiengkhuang`), Oudomxai (`oudomxay`), Bokeo (`bokeo`), Luang Namtha (`luangnamtha`), Sainyabuli (`xayabury`), Houaphanh (`huaphanh`), Phongsaly (`phongsaly`), Salavan (`saravane`), Sekong (`sekong`), Attapeu (`attapeu`), and Xaisomboun (`xaysomboun`).

Provincial directory index: [Laos Companies by Province](https://www.laobiz.com/en/company/province/index.html)

---

## 4. Practical Verification Checklist (Non-Legal Reference)

When conducting preliminary background research on a Lao registered entity:

1. **Match the 12-digit TIN and legal name**: Confirm the exact 12-digit TIN rather than relying solely on an informal English trade name.
2. **Check operating & tax status**: Verify whether the registration status is active and whether VAT registration is recorded in TaxRIS.
3. **Review registered scope (LSIC) and sector licenses (BNED)**: General company registration does not automatically authorize regulated activities (e.g., mining, logistics, tourism, pharmaceuticals, finance, telecommunications). Cross-check against the [BNED Business License Reference](https://www.laobiz.com/en/licenses/index.html).
4. **Cross-check intellectual property**: Review whether matching trademarks or patents are filed under the entity's name at DIP.
5. **Trigger live public status refresh**: Use the on-demand *"Sync latest data"* tool on the entity's **LaoBiz.com** dossier page to check for recent upstream registry updates.

---

## Further Reading on LaoBiz.com

- [Laos Company Search Hub (270,769+ entities)](https://www.laobiz.com/en/company/index.html)
- [Laos Enterprise Statistics (NED 2008–Present)](https://www.laobiz.com/en/company/stats.html)
- [How to Search & Verify a Registered Company in Laos](https://www.laobiz.com/en/guides/laos-company-search-guide.html)
- [Laos 12-Digit TIN, MoIC eBRS, ERC & TaxRIS Explained](https://www.laobiz.com/en/guides/laos-tin-ebrs-taxris-explained.html)
- [Laos Company Verification & Supplier Due Diligence Checklist](https://www.laobiz.com/en/guides/laos-company-due-diligence-checklist.html)
