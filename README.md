# Azure Cloud Migration & Transformation Blueprint

[![Azure](https://img.shields.io/badge/Azure-Cloud_Migration-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)
[![CAF](https://img.shields.io/badge/Framework-Microsoft_CAF-00A4EF?style=for-the-badge)](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/)

Structured **Enterprise Cloud Migration & Transformation Framework** covering Management Group & Subscription mapping, workload wave planning, pre/during/post-migration checklists, cutover runbooks, and validation scripts.

---

## Migration & Governance Flow

```mermaid
flowchart LR
    A["1. Discovery & Assessment"] --> B["2. Landing Zone & Entra ID Setup"]
    B --> C["3. Wave Planning (Dev -> QA -> UAT -> Prod)"]
    C --> D["4. Cutover & RBAC Validation"]
    D --> E["5. FinOps Metering & Handover"]
```

---

## Decision Matrix (6R Strategy)

| Workload Type | Strategy | Target Azure Hierarchy |
| :--- | :--- | :--- |
| Legacy HR / Internal Apps | **Rehost / Replatform** | `HR Management Group` -> `Rangoli Subscription` |
| Sales & Customer Portals | **Refactor / Modernize** | `Sales Management Group` -> `Sales Subscription` |
| AdTech / Analytics | **Re-architect** | `Sales Management Group` -> `Ads Subscription` |
| Recruitment Portals | **SaaS / PaaS** | `Recruitment HR Team` -> `Recruitment Sub` |

---

## Cutover Checklist

- [ ] **Pre-Migration:** Verify Entra ID Tenant ID, RBAC roles, and Subscription quotas.
- [ ] **During Migration:** Execute wave cutover (`dev` -> `qa` -> `uat` -> `prod`) with zero-trust token validation.
- [ ] **Post-Migration:** Validate Resource Group tags, cost meters, and sign-off with stakeholders.
