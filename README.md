# Portfolio-SAP-MM-SD-Case-Study-1-
Portfolio (SAP MM/SD Case Studies)

# SAP MM / SD Functional Case Studies (S/4HANA Model)

This repository documents two end-to-end **SAP Logistics (MM/SD)** functional case studies designed to demonstrate business process understanding, master data governance, financial integration (**FI**), error-handling methodology (**AMS / Support**), and **UAT test scripting**.

> **Note:** All company names, codes, and master data identifiers in this repository are fictional and created for portfolio and learning purposes.

## Repository Contents

1.  **Case Study 1: Standard Procure-to-Pay (P2P) & Order-to-Cash (O2C)** — _MVB - Indústrias Distribuição, Lda._
    
    -   Full lifecycle from Purchase Requisition (`PR`) to Customer Billing (`VF01`) with automatic FI postings.
        
2.  **Case Study 2: Subcontracting (MM), MRP & Customer Returns / Credit Memo (SD)** — _NorteClima Sistemas, Lda._
    
    -   Exception-heavy industrial flow covering third-party component consumption (`BOM`), quarantine stock management, and fiscal credit memos.
        

## Case Study 1: Standard P2P & O2C Integration (MM–SD–FI)

### Business Context

-   **Company:**  _MVB - Indústrias Distribuição, Lda._ (industrial components distributor).
    
-   **Objective:** Structure and validate the end-to-end cycle from supplier procurement to customer invoicing, ensuring stock traceability, accurate pricing/tax determination, and automated accounting entries.
    

### Organizational Structure

| **Area** | **Entity** | **Code** | **Description** |
|--|--|--|--|
| **FI / General** | Company Code | `1000` | MVB - Indústrias Distribuição, Lda |
| **MM** | Purchasing Org | `P100` | Domestic Purchasing
| **MM** | Plant | `1010` | Central Warehouse
| **MM** | Storage Location | `0001` | Unrestricted-Use Stock
| **SD** | Sales Org | `V100` | Iberian Sales
| **SD** | Distribution Channel | `10` | Direct B2B Sales
| **SD** | Division | `01` | Industrial Components
| **SD** | Shipping Point | `S101` | Shipping Dock Plant `1010`

### Key Master Data

-   **Material (`MAT-VALV-001` – Industrial Valve 2"):** Material type `HAWA` (Trading Goods), Price Control `V` (Moving Average Price), Valuation Class `3100`.
    
-   **Business Partner – Vendor:** Roles `FLVN00` (FI) + `FLVN01` (Purchasing `P100`), currency `EUR`.
    
-   **Business Partner – Customer:** Roles `FLCU00` (FI) + `FLCU01` (Sales `V100/10/01`), Incoterms `DAP`, tax scheme VAT 23%.
    
-   **Condition Records:**  `PB00` (MM base price), `PR00` (SD base price), `MWST` (output tax).
    

### End-to-End Flow

```
[MM: P2P]  PR -> PO (50 un. @ 40€) -> GR (Mov. 101) -> MIRO (Invoice Verification)
                                          |
                                     Stock (+50)
                                          v
[SD: O2C]  SO (10 un. @ 65€) -> Outbound Delivery -> PGI (Mov. 601) -> Billing (VF01)

```

-   **GR (`101`):** Stock `+50` un. | FI: Dr Stock (`BSX`) `2,000 €` / Cr GR/IR (`WRX`) `2,000 €`.
    
-   **MIRO:** FI: Dr GR/IR `2,000 €` + Input VAT / Cr Vendor.
    
-   **PGI (`601`):** Stock `-10` un. | FI: Dr COGS (`GBB/VAX`) `400 €` / Cr Stock (`BSX`) `400 €`.
    
-   **Billing:** FI: Dr Customer `799.50 €` / Cr Revenue `650 €` + Cr Output VAT `149.50 €`.
    

### Common Support / AMS Error Scenarios

| **Scenario** | **Symptom / Root Cause** | **Troubleshooting & Resolution** |
|--|--|--|
| **MM Price/Qty Variance** | Vendor invoice blocked for payment (_Block R_). | Check price tolerance keys (`PP`), confirm agreed PO price, adjust PO or request credit memo before releasing block. |
| **Account Determination Error** | PGI or billing fails due to missing G/L account. | Review `OBYC` (MM) for Valuation Class `3100` and `VKOA` (SD) account assignment groups.
| **ATP Availability Failure** | Sales Order cannot confirm qty despite physical stock. | Verify if stock is in Quality/Blocked status, reserved by another order, or outside lead-time/checking rule.
| **Billing Not Posted to FI** | Invoice created (`VF01`) without accounting document. | Check posting status, open FI periods (`OB52`), and mandatory tax condition `MWST`.

### UAT Test Script Summary

| **ID** | **Test Description** | **Test Description** | **Expected Result** | **Status**
|--|--|--|--|--|
| **TC-01** | PO Creation & GR (`101`) |  Active material & vendor | Stock `+50` un.; `BSX/WRX` posted at PO value | `Pass`
| **TC-02** | Invoice Verification w/ Variance | PO `40 €`, Invoice `48 €` | Invoice posted with automatic payment block (`R`) | `Pass`
| **TC-03** | SO ATP Check (Short Stock) | Request `60` un. with `40` available | System confirms `40` un. (partial/rescheduled) | `Pass`
| **TC-04** | Full SD Cycle to FI | Stock `>= 10`; `PR00`/`MWST` active | PGI reduces stock & posts COGS; Billing posts revenue | `Pass`

## Case Study 2: Subcontracting, MRP & Customer Returns (MM–PP/MRP–SD–FI)

### Business Context

-   **Company:**  _NorteClima Sistemas, Lda._ (manufacturer and distributor of ventilation assemblies).
    
-   **Objective:** Manage outsourced assembly (**Subcontracting**) with accurate component consumption and handle defective customer returns without polluting unrestricted-use stock or breaking fiscal compliance.
    

### Organizational Structure

| **Area** | **Entity** | **Code** | **Description** |
|--|--|--|--|
| **FI / General** | Company Code | `2000` | NorteClima Portugal
| **MM** | Purchasing Org | `P200` | Industrial & Subcontracting Purchasing
| **MM** | Plant | `2010` | Manufacturing / Logistics Plant
| **MM** | Storage Location (Free) | `0001` | Unrestricted / Raw Materials
| **MM** | Storage Location (Quality) | `Q001` | Quarantine / Quality Inspection
| **SD** | Sales Org / Channel / Div | `V200 / 20 / 02` | B2B Authorized Distributors (HVAC)
| **SD** | Shipping Point | `S201` | Shipping Dock Plant `2010`

### Key Master Data

-   **Subcontracted Product (`KIT-VENT-100` – 100mm Fan Assembly):** Material type `HALB`/`FERT`, active **BOM** (1× `CARC-ALU-10` + 1× `MOT-230V-01`), Valuation Class `7920`.
    
-   **Subcontracting Info Record:** Item category `L`, service fee `15.00 €/un.` (`PB00`).
    
-   **Partners:** Subcontractor (`FLVN00`/`FLVN01`) and Customer (`FLCU00`/`FLCU01`).
    

### End-to-End Flow

```
[MM: Subcontracting]  MRP/PR -> Subcon PO (Cat. L) -> Mov. 541 (Send Components)
                                                            |
                                              GR (Mov. 101 + Auto 543) -> MIRO (Service Fee)
                                                            |
[SD: Returns]         Returns Order -> Returns Delivery (Q001) -> PGI (Blocked) -> Credit Memo

```

-   **Mov. `541`:** Components transferred to _stock provided to vendor_ (company retains ownership).
    
-   **GR (`101` + `543`):** Finished kit enters `0001` (`+30`); components consumed automatically from vendor stock (`-30` each).
    
-   **MIRO:** Vendor invoice verified only for the subcontracting service fee (`30 × 15.00 € + VAT`).
    
-   **Returns Delivery (`Q001`):** Returned units enter quarantine (`Q001`), excluded from free ATP.
    
-   **Credit Memo:** Referenced to original invoice to adjust customer balance, revenue, and VAT.
    

### Common Support / AMS Error Scenarios

| **Scenario** | **Symptom / Root Cause** | **Troubleshooting & Resolution**
|--|--|--|
| **Movement `543` Fails at GR** | `101` blocked due to insufficient component stock at vendor. | Verify `541` transfer posting to correct vendor/plant and check BOM validity date.
| **Outdated / Incomplete BOM** | Finished kit received without consuming key component. | Validate BOM explosion date, component status, and correct master data before retesting.
| **Return Enters Free Stock** | Defective units appear in ATP and get reshipped. | Review storage location determination rules for returns deliveries and route to `Q001`.
| **Blocked / Wrong VAT Credit Memo** | Fiscal mismatch against original invoice. | Check copy control from original billing document, tax code, and condition records.

### UAT Test Script Summary

| **ID** | **Test Description** |  **Pre-condition** | **Expected Result** | **Status**
|--|--|--|--|--|
| **TC-01** | Component Transfer (`541`) | Active BOM; stock in `2010/0001` | Stock moved to subcontractor special stock | `Pass`
| **TC-02** | Subcontracting GR (`101` + `543`) | PO Cat. `L` & `541` completed | `+30` kits in `0001`; components consumed | `Pass`
| **TC-03** | MIRO Service Fee Only | GR posted | Invoice posted for fee only (no double-counting) | `Pass`
| **TC-04** | Return to `Q001` + Credit Memo | Prior customer invoice exists | Stock in `Q001` (non-ATP); Credit Memo VAT valid | `Pass`

## Tools & Concepts Demonstrated

-   **SAP Modules:** MM (P2P, Inventory Management, Subcontracting, Invoice Verification), SD (O2C, ATP, Pricing, Returns/Credit Memo), FI Integration (`OBYC`, `VKOA`, `GR/IR`).
    
-   **Delivery Practices:** Master data matrices, functional flow documentation, root-cause troubleshooting (AMS), and UAT test scripts.
    

## Author

_Feel free to connect via LinkedIn or reach out for opportunities in Junior SAP Functional Consulting (MM/SD), Rollouts, or AMS Support._
