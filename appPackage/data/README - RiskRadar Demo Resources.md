# RiskRadar Copilot Demo Resources

This package contains synthetic hackathon demo resources for building the **Enterprise Risk Radar** agent in Microsoft Copilot Studio.

## Contents

### Phase 1: Project documents
Upload these files to a SharePoint site such as **RiskRadar Demo Hub** under a folder named **Project Phoenix**:

- Project Phoenix - Steering Committee Notes - Week 1.docx
- Project Phoenix - Steering Committee Notes - Week 2.docx
- Project Phoenix - Status Report - May.docx
- Project Phoenix - Supplier Update - Contoso Logistics.docx
- Enterprise Risk Management Policy.docx
- Project Delivery Governance Playbook.docx
- Vendor Escalation Procedure.docx
- Budget Variance Management Policy.docx

### Phase 2: SharePoint list seed data
Use the Excel workbook or CSV files to create/import these SharePoint lists:

- Risk Register
- Project Issues
- Budget KPIs
- Vendor Scorecards

The workbook also includes column specification sheets to help you create each SharePoint list manually if needed.

## Suggested SharePoint folder structure

```text
RiskRadar Demo Hub
└── Project Phoenix
    ├── Meeting Notes
    ├── Steering Committee Packs
    ├── Supplier Updates
    ├── Policies and Playbooks
    └── Status Reports
```

## Suggested Copilot Studio use

1. Add the SharePoint Project Phoenix folder as an agent knowledge source.
2. Add the Risk Register, Project Issues, Budget KPIs, and Vendor Scorecards as SharePoint lists or connect them through Power Automate flows.
3. Use the seeded data to demo prompts such as:
   - What risks have emerged since last week’s steering committee for Project Phoenix?
   - Compare this week’s steering committee notes with the risk register and flag anything missing.
   - Create a new risk for the privacy review delay and assign it to legal.owner@contoso.com.
   - Show me a heatmap of delivery, budget, compliance, and vendor risks for Project Phoenix.

## Security note

All content in this package is synthetic. It contains no real customer data, no tenant details, no access tokens, and no production credentials.
