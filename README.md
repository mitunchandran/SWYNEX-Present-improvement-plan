# SWYNEX-Present-improvement-plan
# SWYNEX TASK 4 – INVENTORY IMPROVEMENT PLAN

## 1. Project Overview
This project develops a data-driven inventory improvement plan for the SWYNEX Supply Chain Operations Internship. The objective is to compare stockout exposure and inventory holding costs under alternative replenishment strategies and recommend an appropriate inventory policy.

## 2. Dataset Description
The analysis uses the supplied synthetic practice dataset containing 160 inventory records, 8 SKUs and 6 input fields:
- SKU
- Week
- Demand
- On-hand inventory
- Lead time in days
- Unit cost

The original dataset is preserved in the Raw_Data worksheet.

## 3. Workbook Structure
- Raw_Data: Original supplied inventory records.
- Baseline_Analysis: Existing inventory and demand metrics.
- Scenario_Analysis: Lean, Balanced and Conservative replenishment scenarios.
- Improvement_Plan: SKU-specific inventory recommendations.
- Impact_Analysis: Comparison of baseline and proposed inventory policies.
- Validation_Tests: Formula and input validation.
- Executive_Dashboard: KPI cards, charts and management insights.
- README: Documentation and reproduction instructions.

## 4. Calculation Methodology
Daily Demand = Average Weekly Demand / 7

Lead-Time Demand = Average Daily Demand × Lead Time

Reorder Point = Lead-Time Demand + Safety Stock

Inventory Investment = Target Inventory × Unit Cost

Estimated Annual Holding Cost = Average Inventory Investment × 20%

Shortage Exposure = Estimated shortage units under each replenishment scenario.

## 5. Scenario Methodology
Three inventory policies are compared:

Lean Inventory: Lower safety stock and lower inventory investment, with greater potential shortage exposure.

Balanced Inventory: Moderate safety stock and inventory investment, aiming to balance inventory availability and carrying costs.

Conservative Inventory: Higher safety stock and inventory investment, offering greater protection against demand uncertainty.

Scenario assumptions are illustrative and adjustable.

## 6. Key Assumptions
- Seven operating days per week.
- Annual inventory holding-cost rate of 20%.
- Safety-stock multipliers are documented and adjustable.
- Shortage exposure is measured in units.
- Missing observations are not automatically treated as zero demand.
- Original supplied data is preserved.
- Synthetic planning assumptions are distinguished from historical observations.

## 7. Validation
At least five validation cases are performed, covering normal inputs, missing inputs, negative demand, negative inventory and replenishment formula consistency.

Expected and actual results are documented with supporting evidence.

## 8. Limitations
The practice dataset does not contain actual supplier contracts, historical stockout records, backorders, lost sales, actual holding-cost rates or service-level targets.

Therefore, scenario results are planning estimates rather than guaranteed operational outcomes.

## 9. Reproduction Instructions
1. Review the Raw_Data worksheet.
2. Inspect Baseline_Analysis calculations.
3. Review the editable assumptions.
4. Compare the three replenishment scenarios.
5. Examine SKU-level recommendations.
6. Review the impact analysis and dashboard.
7. Verify all validation results.

## 10. Conclusion
The project provides a structured approach to inventory improvement by balancing stock availability, inventory investment and holding costs. The recommended replenishment policy should be selected based on the calculated trade-offs and documented assumptions.
