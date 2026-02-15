# Azure Policy Lab: Tag Governance (Require Tags - Audit vs Deny)

This repository supports my lab walkthrough video on using **Azure Policy** to enforce **tag governance** by comparing **Audit** vs **Deny** effects using built-in tag policies (for example, requiring an `Environment` tag).  
📺 **Watch the lab video on YouTube:** https://youtu.be/QAr06EMfzMA

---

## 🔍 Lab Overview

In this lab, you’ll learn how to:

- Create an Azure Policy assignment at **Resource Group** scope
- Enforce required tags like `Environment` and `Owner` using Azure Policy
- Compare **Audit** vs **Deny** effects in Azure Policy
- Test deployments to validate compliance behavior
- Review compliance results in the **Policy Compliance** dashboard

These tasks are fundamental for governance, cost allocation, and enforcing standards across Azure environments.

---

## 🧪 Lab Scenario

Your organization is implementing tagging standards to improve governance and cost management. You are responsible for ensuring that all resources include required tags (such as `Environment` and `Owner`). You will use Azure Policy to either **audit** missing tags for reporting or **deny** deployments that don’t meet tagging requirements.

---

## 🛠️ Key Tasks

✅ **Task 1: Create the Lab Resource Group**
- Create a resource group named `rg-tag-policy-lab`
- Decide which tags to enforce (example: `Environment`, `Owner`)

✅ **Task 2: Assign Tag Policy in Audit Mode**
- Assign a built-in tag policy at `rg-tag-policy-lab` scope  
  (example: **Require a tag and its value** or **Require a tag on resources**)
- Configure the tag name (example: `Environment`)
- Deploy a resource **without the tag** to confirm:
  - Deployment succeeds
  - Resource becomes **non-compliant** (Audit)

✅ **Task 3: Assign Tag Policy in Deny Mode**
- Assign the same policy again (or update effect) with **Deny**
- Attempt the same deployment **without the tag** to confirm:
  - Deployment fails with a policy violation
- Deploy again **with the required tag(s)** to confirm:
  - Deployment succeeds and is compliant

✅ **Task 4: Review Compliance Results**
- Use **Azure Policy → Compliance** to view compliance state
- Filter by `rg-tag-policy-lab` scope and review non-compliance details

---

## 📁 Suggested Files

- `lab-guide.md`: Full lab steps in markdown format for offline use  
- `screenshots/`: Visuals of policy assignments, compliance results, and deployment errors  
- `notes.md` (optional): Quick “exam takeaways” like Audit vs Deny + tagging best practices  

---

## 🔗 Learn More

- [Azure Policy overview](https://learn.microsoft.com/azure/governance/policy/overview)  
- [Tutorial: Manage tag governance with Azure Policy](https://learn.microsoft.com/azure/governance/policy/tutorials/govern-tags)  
- [Quickstart: Create a policy assignment in the Azure portal](https://learn.microsoft.com/azure/governance/policy/assign-policy-portal)  
- [Use tags to organize Azure resources](https://learn.microsoft.com/azure/azure-resource-manager/management/tag-resources)

---

## 🧵 Tags

`#Azure` `#AzurePolicy` `#Tagging` `#Governance` `#Compliance` `#AZ104` `#AzureLabs`

Created by: **Zion Spearman**  
Use and modify this lab freely for study and practice.
