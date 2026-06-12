# SharePoint Import Instructions for RiskRadar Demo

## Option A: Import from Excel

1. Open SharePoint and go to your demo site.
2. Select **New > List**.
3. Choose **From Excel**.
4. Upload **RiskRadar SharePoint Lists - Import Workbook.xlsx**.
5. Create one list at a time using the relevant worksheet:
   - Risk Register
   - Project Issues
   - Budget KPIs
   - Vendor Scorecards
6. Check column types using the matching column specification sheet in the same workbook.

## Option B: Import from CSV

Create each SharePoint list manually, then use grid view or import tooling to paste the rows from:

- Risk Register.csv
- Project Issues.csv
- Budget KPIs.csv
- Vendor Scorecards.csv

## Recommended list names

Use these exact names so your Power Automate flows are easier to configure:

```text
Risk Register
Project Issues
Budget KPIs
Vendor Scorecards
```

## Recommended demo users

These are synthetic email addresses used in the data. Replace them with real test accounts in your tenant if you want assignment or notification flows to work.

```text
demo.pm@contoso.com
supplier.manager@contoso.com
finance.partner@contoso.com
test.manager@contoso.com
legal.owner@contoso.com
qa.lead@contoso.com
```
