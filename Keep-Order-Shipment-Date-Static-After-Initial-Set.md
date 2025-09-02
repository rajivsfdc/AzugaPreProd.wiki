# SOP: Keep Order Shipment Date Static After Initial Set

## Overview
This SOP details a change to the Order object's Shipment Date logic in Salesforce. The goal is to ensure that, once set, the Shipment Date remains static and is not automatically overwritten by workflow changes—except by explicit user action. This addresses issues in expedited shipping scenarios, where internal order status transitions currently cause inaccurate shipment records.

---

## Current Workflow Issue

### Scenario

1. **Order set to "Shipped"** to initiate fulfillment.
2. **Status reverted to "Draft"** to adjust shipping costs prior to subscription creation.
3. **Status changed back to "Shipped"** after syncing and confirming charges.

**Problem:**  
Every time the Status is changed to "Shipped", the system overwrites the Shipment Date—even though the shipment has not changed. This results in a loss of the original shipment date and causes audit/data inconsistencies.

---

## Proposed Logic Update

### Trigger Condition
- **When:** Order Status transitions to "Shipped".

### New Logic

- **IF** Shipment Date is **blank**:
  - Set Shipment Date to the **current date** (today).
- **IF** Shipment Date is **already populated**:
  - **Do not** overwrite the existing value.
- **Manual Edits:**  
  - Allow users to manually update the Shipment Date if corrections are needed.

**Summary:**  
Shipment Date is set automatically only once. It remains unchanged during subsequent internal workflow changes unless a user explicitly edits it.

---

## Implementation Details

### Flow/Automation
- **Order Before Flow** (recommended for this logic)
  - **Entry Condition:** [Order].Status changes to "Shipped".
  - **Decision:**  
    - If [Order].Shipment_Date__c is BLANK, set [Order].Shipment_Date__c = TODAY().
    - If [Order].Shipment_Date__c is NOT BLANK, DO NOTHING (do not update).
- **Manual Override:**  
  - Users retain the ability to edit Shipment Date on the Order record as needed.

### Example Flow Logic (Pseudocode)

```pseudocode
On Order BEFORE SAVE Flow:
  If [Order].Status == 'Shipped' THEN
    If IsBlank([Order].Shipment_Date__c) THEN
      [Order].Shipment_Date__c = TODAY()
    ELSE
      // Do nothing, retain existing value
    ENDIF
  ENDIF
// Allow manual user updates outside of this logic
```

---

## Benefits

- Maintains shipment record accuracy.
- Prevents unintended date changes during order reprocessing.
- Reduces manual data corrections.
- Improves audit reliability.

---

## Related Components

- **Order Object**
- **Order Before Flow** (for implementation)
- **UI:** Manual edit of Shipment Date field

---

## Additional Notes

- Communicate this change to all Order Management users.
- Update documentation and training materials.
- Review and adjust any integrations or automations that reference Shipment Date logic.
