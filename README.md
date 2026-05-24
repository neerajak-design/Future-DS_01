# Smartphone Market Intelligence Tracker (2024-2025)

A professional data analytics project tracking global smartphone market dynamics, bridging raw shipment volumes with corporate financial revenue metrics. 

---

## 🛠️ Tools Used

* **Excel / WPS Office:** * Built the underlying data modeling engine.
    * Utilized complex text formatting masks to convert negative percentages into custom strings (`22.0% Loss`).
    * Applied absolute locking (`$`) to run cross-table matrix evaluations (Market Share & Contribution to Growth).
* **Tableau Desktop:** * Designed and engineered an executive-ready interactive dashboard tracking 6 distinct sheets simultaneously on a $1600 \times 900$ grid.
    * Implemented cross-sheet filter actions ("Use as Filter") to make the canvas dynamically click-responsive.
    * Structured a custom, padded header block aligned to the top-left corner with highlighted dark banding for corporate presentation deployment.

---

## 📊 Core Data Fields & Formulas

The source data tracks major global players (**vivo, Samsung, OPPO, realme, Apple, Xiaomi, Motorola, Poco, OnePlus, iQOO**). The calculations are driven by these core methodologies:

* **Market Share Engine:** `=D2/$D$13` (Evaluates individual brand footprint against the total locked volume).
* **YoY Growth/Loss Display:** `0.0%" Gain";[Red]0.0%" Loss"` (Forced number formatting that drops mathematical negative signs to display pristine text status values).
* **Contribution to Growth:** `=(F2-D2)/($F$13-$D$13)` (Calculates exactly how much a single brand's expansion or contraction drove the entire industry's shift).
* **Financial Revenue Pipeline:** `=(F2 * H2) / 1000` (Converts millions of physical units multiplied by Average Selling Price into Billions of USD).

---

## 💡 Key Insights

* **The Volume vs. Value Paradox:** Volume dominance does not equal cash dominance. **vivo** leads heavily in unit volumes at **182.5 Million units** sold, but their \$260 ASP caps their revenue at **\$47.45 Billion**. Conversely, **Apple** ranks lower in total unit shipments (118.75 Million), but their premium \$980 ASP generates a staggering **\$116.3 Billion**, capturing the lion's share of global smartphone value.
* **Visualizing Market Deceleration:** By plotting a Red-Green Diverging Bar Chart in Tableau, the dashboard instantly reveals that while secondary brands are expanding their footprint, major volume corrections in legacy brands are dragging down the overall market growth contribution.
* **Interactive Discovery:** By grouping 3 macro KPI text cards side-by-side with localized deep-dive charts, viewers can instantly filter the entire global supply chain data down to a single brand's operational timeline with a single mouse click.

---

## 📁 Repository Structure

* `📁 data/` : Contains the raw and processed Excel/WPS Office analytics spreadsheets.
* `📁 tableau/` : Contains the packed Tableau Workbook (`.twbx`) file.
* `README.md` : Project documentation.
