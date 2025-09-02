# Update: Fields and Automation for New Hybrid Marketing Leads

## Overview

This change request streamlines the management of **Hybrid Marketing Leads and Contacts** by introducing automation for campaign assignment and field updates. The objective is to **automatically add new Hybrid Marketing Leads and Contacts to relevant campaigns** and update both the `Project Tracker` and `Sub Project` fields upon creation in Salesforce.

---

## Implemented Logic by Campaign Type

### 1. Hybrid Marketing – Influ2

**Lead Criteria:**  
- `Influ2 First Impression Date` or `Influ2 Last Impression Date` is not blank  
- `Converted = false`

**Lead Actions:**  
- Add to campaign: **2025 Hybrid Marketing - Influ2**  
- Set:  
  - `Project Tracker = "Marketing Hybrid"`  
  - `Sub Project = "Influ2"`

**Contact Criteria:**  
- `Influ2 First Impression Date` or `Influ2 Last Impression Date` is not blank  
- `Account Status ≠ Active / Green`

**Contact Actions:**  
- Add to campaign: **2025 Hybrid Marketing - Influ2**  
- Set:  
  - `Project Tracker = "Marketing Hybrid"`  
  - `Sub Project = "Influ2"`

---

### 2. Hybrid Marketing – Zoominfo Intent

**Lead Criteria:**  
- `ZoomInfo Workflow = "Intent Leads 2025"`  
- `Converted = false`

**Lead Actions:**  
- Add to campaign: **2025 Hybrid Marketing - Zoominfo Intent**  
- Set:  
  - `Project Tracker = "Marketing Hybrid"`  
  - `Sub Project = "Zoominfo Intent"`

---

### 3. Hybrid Marketing – Zoominfo Websight Visitors

**Lead Criteria:**  
- `ZoomInfo Workflow = "Websight Visitors 2025"`  
- `Converted = false`

**Lead Actions:**  
- Add to campaign: **2025 Hybrid Marketing - Zoominfo Websight Visitors**  
- Set:  
  - `Project Tracker = "Marketing Hybrid"`  
  - `Sub Project = "Zoominfo websights"`

---

## Benefits

- **Accurate campaign attribution**
- **Consistent sub-project classification**
- **Automated and streamlined qualification process** for leads and contacts in Hybrid Marketing

---

## Related Components

- `ContactTrigger`
- `HybridCampaignContactTrigger`
- `HybridCampaignLeadTrigger`
- `UpdateTerritories`
- `HybridCampaignContactTriggerTest`
- `HybridCampaignLeadTriggerTest`

---

_Last updated: 2025-09-02_