# Inventory Optimization & End-to-End Odoo ERP Implementation
**Case Study: PT. Lumina Botanica & Apparel**  
*By M. Rafly Alviansyah*

---

## 📌 Project Overview
This repository contains the complete data analysis workbook, Odoo master data import templates, and executive presentation deck for an end-to-end **Odoo ERP & Inventory Optimization** case study covering **30+ active SKUs** across skincare and apparel product lines.

Using a **365-day daily demand matrix** (including zero-sale days to prevent overstock bias), historical sales and returns were segmented through an **ABC-XYZ Inventory Matrix** and translated directly into automated Odoo configurations—covering subcontracting BoMs, safety stock reordering rules, monthly Master Production Scheduling (MPS), custom Odoo Studio approval governance, and barcode-verified warehouse execution.

---

## 📂 Repository Contents & Direct Links

Click any file below to view or download the dataset and presentation deck directly:

| File Name | Format | Description |
| :--- | :---: | :--- |
| [Inventory Optimization & Odoo ERP Case Study.pdf](./Inventory%20Optimization%20%26%20Odoo%20ERP%20Case%20Study.pdf) | `PDF` | **13-slide portfolio presentation** covering ABC-XYZ analytics, Odoo configurations, Studio governance, and warehouse workflows. |
| [Sales_Orders_And_Returns.xlsx](./Sales_Orders_And_Returns.xlsx) | `XLSX` | **365-day historical demand dataset**, return rates, ABC-XYZ segmentation matrix, and safety stock ($Min/Max$) calculations. |
| [Product_Master.csv](./Product_Master.csv) | `CSV` | Clean SKU master data mapped with **External IDs**, sales prices, maklon/vendor unit costs, lead times, routes, and skincare shelf life (in days). |
| [Vendor_Master.csv](./Vendor_Master.csv) | `CSV` | Supplier and maklon manufacturer master list for automated Purchase Order generation. |
| [BOM.xls](./BOM.xls) | `XLS` | **Subcontracting Bills of Materials (BoMs)** linking skincare finished goods to packaging components (boxes, labels, bottles). |
| [Minimum Inventory Rule (stock.warehouse.orderpoint).xlsx](./Minimum%20Inventory%20Rule%20(stock.warehouse.orderpoint).xlsx) | `XLSX` | Bulk-importable **Odoo Reordering Rules** calibrated by ABC-XYZ service levels ($Z$-scores) and vendor lead times. |

*(Note: Verify that the exact filename extension of the Minimum Inventory Rule file matches your uploaded file in the repository.)*

---

## ⚙️ Key Technical Highlights

* **ABC-XYZ Segmentation & Removal Policies:**
  * Paired **FEFO (First Expiry, First Out)** for skincare lines to minimize expiration waste and **FIFO (First In, First Out)** for apparel turnover.
  * Calibrated safety stock buffers ($Z = 2.05 / 1.65 / 1.28$) based on revenue contribution and demand volatility.
* **Duplicate-Free Bulk Migration:**
  * Leveraged **External IDs** across CSV/Excel imports (`Product_Master.csv`, `Vendor_Master.csv`, `BOM.xls`, and Reordering Rules) to enable rapid mass updates without duplicate records.
* **Odoo Studio Approval Governance:**
  * Built an automated control gate where newly uploaded SKUs **auto-archive** upon creation, blocking non-admin users from unarchiving until an **Administrator** toggles a custom **`Verified`** field.
* **Subcontracting, Replenishment & MPS:**
  * Configured **Subcontracting BoMs** for skincare maklon vendors (auto-deducting packaging components) alongside direct **Buy** routes for apparel.
  * Combined automated `Min/Max` **Reordering Rules** with a 12-month **Master Production Schedule (MPS)** for high-value **Class AX** items.
* **3-Step Putaway, QC & Barcode Verification:**
  * Implemented a **3-step receipt/putaway workflow (Input → Quality Control → Stock)** with mandatory **product-then-location barcode scans** for both putaway and outbound picking.

---

## 🔗 Connect & Discuss
* **LinkedIn:** [M. Rafly Alviansyah](https://www.linkedin.com/in/raflyalvish/)
* **Email:** muhraflyalviansyah@gmail.com
