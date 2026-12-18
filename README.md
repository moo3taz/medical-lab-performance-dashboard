# Medical Lab Performance Dashboard

A Power BI dashboard analyzing 3,000 medical lab orders (June–November 2026) for 1,480 patients across 4 branches.

## Key findings
- Net revenue: EGP 757,127; average order value: EGP 252.
- Only 65.3% of results were delivered on time; 34.7% were delayed.
- Patient satisfaction was 4.76/5 for on-time orders vs 2.87/5 for delayed orders.
- Home sample collection was delayed 67.1% of the time, vs 28.6% for walk-ins.
- The two Ismailia branches generated 65.1% of revenue; Biochemistry alone was 47.9%.

## Dashboard pages
1. Cover
2. Executive Overview
3. Revenue & Payment
4. Operations & SLA
5. Patients & Tests
6. Insights & Recommendations

## How to open
Unzip/open `dashboard/MedicalLabDashboard/MedicalLabDashboard.pbip` in Power BI Desktop. The data is embedded in the model (3,000 rows in the `Medical Lab` table), so no file path needs fixing. Use File > Save As to create a `.pbix` file.

## Data
Clean data is included in the dashboard folder as `medical_lab_clean.csv` and `Lab_data_clean.xlsx`.

## Tools
Power BI, Power Query, DAX, Excel.

## Recommendation
Fix the home sample-collection workflow before expanding it: cluster visits by area and measure each stage from collection to result delivery.
