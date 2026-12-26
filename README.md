<img width="1920" height="1080" alt="supply_chain_cover" src="https://github.com/user-attachments/assets/a92cbd51-ae9e-42e3-80ca-707c2ad4d6d6" />

https://github.com/user-attachments/assets/63f5113a-6325-4da1-9d7b-e5a2c38c907f

# 📦 Supply Chain Analytics Dashboard (Power BI PBIP + Interactive Web App)

An end-to-end **Supply Chain Business Intelligence** solution analyzing **100 SKUs, 5 Suppliers, and 5 Cities** across Revenue, Profitability, Cost Structure, Lead Times, Inventory Coverage, and Quality Control — built in **Power BI (PBIP)** with **34 business-driven DAX measures** and mirrored as a **standalone interactive HTML dashboard**.

### 🚀 [👉 Open Live Interactive Dashboard](https://kyrillosmaurice.github.io/supply-chain-analytics-dashboard/)

---

## 🎬 Live Project Demo

<img width="1280" height="720" alt="dashboard_demo" src="https://github.com/user-attachments/assets/fcd99c7e-1149-41cf-8ab6-4b1894b89094" />

---

## 📊 Key Executive Metrics


| KPI | Value | Business Insight |
| :--- | :--- | :--- |
| **Total Revenue** | **$577,605** | Skincare leads category revenue |
| **Total Supply Chain Cost** | **$58,206** | Logistics accounts for **90.9%** ($52,925) |
| **Gross Profit & Margin** | **$519,399 (89.9%)** | **892% Supply Chain ROI** |
| **Revenue at Risk** | **$190,566 (33.0%)** | Driven by OOS & QC Failures |
| **End-to-End Cycle Time** | **37.6 Days** | Supplier Lead Time (**17.1d**) is the #1 bottleneck |
| **Stock Coverage** | **97.1%** | 1 Out-of-Stock (`SKU68`) + 26 Low-Stock SKUs |
| **QC Inspection Pass Rate** | **23%** | 36 Failed, 41 Pending, Avg Defect Rate **2.28%** |

---

## 🧭 Dashboard Architecture (8 Pages)

1. **Welcome & Navigation Guide** — Executive landing page with direct icon-based navigation.
2. **Executive Overview** — High-level KPIs, Revenue/Cost/Profit breakdown, Location vs. Supplier bookmark toggle, and Top SKUs table.
3. **Sales & Marketing** — Units sold, average price, demographic breakdown, and city performance.
4. **Costs & Profitability** — Manufacturing, Shipping, and Logistics cost structure, ROI %, and Supplier profitability.
5. **Operations & Lead Time** — Supplier, Manufacturing, and Shipping lead times, transport modes, and carrier efficiency.
6. **Inventory & Quality Risk** — OOS/Low-stock tracking, Defect Rate vs. Revenue scatter, QC status, and Pareto 80/20.
7. **Diagnostic & Actionable Report** — Quantified problems, root causes, and concrete corrective action plan across all management levels.
8. **SKU Deep-Dive (Drill-Through)** — Granular operational, financial, and quality profile for any selected SKU.

---

## 🛠️ Tech Stack & Features

- **Power BI (PBIP / PBIR / TMDL)** — Star Schema (`Fact_SupplyChain`, `Dim_Product`, `Dim_Supplier`, `_Measures`), 34 DAX Measures + 17 Dynamic Title Measures, Bookmarks, Cross-Filtering, Drill-Through, and Custom White-Mode Theme.
- **Interactive Web Dashboard (`index.html`)** — Standalone HTML5/CSS3/JS + Chart.js 4.4.3 matching the Power BI design 1-to-1 for zero-install client interaction on GitHub Pages.

---

## 📁 Project Structure

```text
├── index.html                  # Standalone interactive web dashboard (GitHub Pages)
├── dashboard_demo.gif          # Animated walkthrough of all pages & interactions
├── data/
│   └── supply_chain_data.csv   # Source dataset (100 SKUs × 24 columns)
└── powerbi/
    └── supplyChainPbip/        # Power BI Project (.pbip, SemanticModel, Report)
```

---

## 👤 Author

**Kyrillos Maurice** — Supply Chain BI Analyst  
🔗 [LinkedIn](https://www.linkedin.com/in/kyrillos-maurice/) • 💻 [GitHub](https://github.com/KyrillosMaurice)
