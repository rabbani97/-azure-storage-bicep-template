# Azure Storage Account Bicep Template

## Example: Creating Multiple Storage Accounts with a Loop

The following Bicep code demonstrates how to deploy multiple storage accounts using a loop. This approach is efficient for creating resources with similar properties but unique names.

```bicep
resource storageaccount 'Microsoft.Storage/storageAccounts@2021-02-01' = [for i in range(0, 3): {
    name: '${i}appstore443443'
    location: 'North Europe'
    kind: 'StorageV2'
    sku: {
        name: 'Standard_LRS'
    }
}]
```

### Breakdown of the Loop Example

#### 1. Resource Declaration

- **Resource Type:** `Microsoft.Storage/storageAccounts@2021-02-01`
- **Resource Name:** `storageaccount` (internal reference)

#### 2. Looping Syntax

- `[for i in range(0, 3): {...}]`  
    Iterates from 0 to 2, creating three storage accounts.
- `i` is the loop index, used to generate unique names.

#### 3. Resource Properties

- **name:**  
    Each storage account is named using the pattern `${i}appstore443443`, resulting in `0appstore443443`, `1appstore443443`, and `2appstore443443`.
- **location:**  
    All accounts are deployed in `'North Europe'`.
- **kind:**  
    Set to `'StorageV2'` for general-purpose v2 accounts.
- **sku:**  
    Uses `'Standard_LRS'` for Locally Redundant Storage.

### Key Points

- **Dynamic Naming:** Ensures each resource has a unique name.
- **Scalability:** Easily adjust the number of resources by changing the range.
- **Consistency:** All resources share the same location, kind, and SKU.

This method is ideal for deploying multiple resources with consistent configurations and unique identifiers.
