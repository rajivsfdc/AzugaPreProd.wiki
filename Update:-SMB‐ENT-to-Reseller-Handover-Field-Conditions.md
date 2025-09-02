# Update: SMB-ENT to Reseller Handover Field Conditions

## Overview

This change request focuses on enhancing the **lead handover process from SMB-ENT to Reseller**. Previously, the process included updating the 'Territory Category' field and notifying certain users via email when a task with the subject “Handover to Reseller” was created.

Following new business requirements, the process has been improved as detailed below.

---

## 1. Field Updates

- The `Territory Category` field **will no longer be updated**.
- The `Channel` field will now be set to **Indirect**.
- The `Segment` field will be set to **Resellers**.
- The `Handover Date` field will be set to the **Current Date**.
- The `Handover` field will be set to **Reseller**.

---

## 2. Notification Changes

- **Email alert recipients have been updated to:**
  - tylambert@azuga.com
  - mattc@azuga.com

**Below is the email template that recipients will receive:**

> _Update SMB-ENT to Reseller handover field conditions_

---

## 3. Campaign Assignment

- Leads meeting the criteria will **now be added to the Salesforce Campaign:**
  - [https://azuga.my.salesforce.com/701OW00000KRXu7](https://azuga.my.salesforce.com/701OW00000KRXu7)

---

## Purpose

These updates are intended to:
- Align the lead handover process with the updated reseller engagement strategy.
- Enhance targeting accuracy.
- Ensure appropriate team members receive timely notifications for follow-up.

---

_Last updated: 2025-09-02_