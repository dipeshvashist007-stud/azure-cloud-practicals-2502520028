# Microsoft Azure Practicals (Tasks 1 to 5)

Hands-on cloud computing practicals completed on Microsoft Azure, covering web hosting, storage, workflow automation, data recovery and security.

**Name:** Dipesh Vashist  
**Programme:** BBA + MBA (Integrated)  
**Roll No:** 2502520028

## Full Report

All five task reports are combined, in order, in one document:

📄 [Azure_Tasks_1-5_Merged_Report.docx](Azure_Tasks_1-5_Merged_Report.docx)

Each task includes the aim, resources used, step-by-step procedure with screenshots, result and conclusion.

## Tasks at a Glance

| # | Task | Main Azure Services | What was done |
|---|------|--------------------|---------------|
| 1 | GreenCart Market Website on Azure App Service | Resource Group (`rg-task1`), App Service (Free F1), Kudu | Deployed a ready-made grocery website from a ZIP package using ZIP Push Deploy and got a public URL. |
| 2 | Storing Business Files in Azure Blob Storage | Resource Group (`rg-task2`), Storage Account (StorageV2, Standard, LRS), Private Container | Created a private container and uploaded `Supplier_Quotation.pdf` and `Purchase_Request.pdf`. |
| 3 | Purchase Amount Checker Using Azure Logic Apps | Logic Apps (Consumption), Recurrence trigger, Variable, Condition, Compose | Built a workflow that flags purchases above Rs. 5,000 for manager review and tested it with Rs. 4,000, 5,000 and 8,000. |
| 4 | Recovering a Deleted File with Blob Soft Delete | Blob Storage, Soft Delete (7 days), Undelete | Deleted `Supplier_Quotation.pdf` on purpose, found it in the deleted blobs view and restored it. |
| 5 | Securing Azure Storage | Secure transfer (HTTPS), anonymous access disabled, Tags, RBAC | Secured a storage account, added tags, created a private container and identified the Reader, Contributor and Owner roles. |

## Task Details

### Task 1: GreenCart Market Website
- Created a Resource Group and a Web App on the Free F1 plan.
- Opened Kudu and deployed the website ZIP with ZIP Push Deploy.
- Result: the site loads on a public `azurewebsites.net` URL.

### Task 2: Azure Blob Storage
- Structure: Resource Group, then Storage Account, then Private Container, then Blob files.
- Settings: Standard performance, LRS redundancy, StorageV2, anonymous access disabled.
- Both PDFs were uploaded and verified.

### Task 3: Logic App Purchase Checker
- Workflow: Recurrence trigger, then variable, then Condition (greater than 5000), then a Compose message in each branch.
- Rs. 4,000 and Rs. 5,000 take the False branch ("Proceed for routine processing"); Rs. 8,000 takes the True branch ("Manager review required").
- Rs. 5,000 goes False because the rule uses greater than, not greater than or equal to.

### Task 4: Blob Soft Delete Recovery
- Enabled soft delete for blobs with 7-day retention; versioning and point-in-time restore left disabled.
- Deleted one PDF, found it using the deleted blobs filter, and restored it with Undelete.
- Limitation noted: soft delete is not a full backup, and deleting the whole storage account removes everything.

### Task 5: Securing Azure Storage
- Enabled secure transfer (HTTPS only) and disabled anonymous access on containers.
- Added tags: Department = Retail, Environment = Training, Owner.
- Created a private container and reviewed the Reader, Contributor and Owner roles in Access Control (IAM).

## Tools Used
- Microsoft Azure Portal
- Azure App Service and Kudu
- Azure Storage (Blob Storage)
- Azure Logic Apps

## Repository Structure

```
.
├── README.md
└── Azure_Tasks_1-5_Merged_Report.docx
```
