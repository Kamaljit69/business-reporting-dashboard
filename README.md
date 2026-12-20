# Business reporting dashboard | Excel

[Open the interactive report and download the Excel workbook](https://kamaljit69.github.io/business-reporting-dashboard/)

Which departments contribute the most profit? Online led with ₹10,56,546 of the ₹36,11,536 earned across four departments in this synthetic 2025 dataset. The annual margin was 24.8%, calculated as total profit divided by total revenue.

## Update the workbook

1. Open the download in Excel with XLOOKUP support. Choose a department in Dashboard C5.
2. Replace revenue and expense amounts in Raw E7:F198 for the existing 192 combinations of month, department and region. Enter zero for confirmed zeros and check for missing amounts.
3. Ledger standardises codes with TRIM and UPPER, matches names using XLOOKUP and VLOOKUP against Codes, and calculates profit. Monthly totals and the trend chart recalculate automatically.
4. Choose Data → Refresh All to update both PivotTables and the linked chart. The pivots cover all departments independently of C5.

## Source

index.html contains the interactive JavaScript report, sample rows and the Excel workbook embedded as base64 in the download link. The web report is a snapshot and does not sync with local Excel edits. No build or server is required.
