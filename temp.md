# Azure Storage Account Bicep Template

```bicep
@description('Name of the storage account')
param storageAccountName string

@description('Location for all resources')
param location string = resourceGroup().location

@description('The SKU of the storage account')
param skuName string = 'Standard_LRS'

resource storageAccount 'Microsoft.Storage/storageAccounts@2022-09-01' = {
    name: storageAccountName
    location: location
    sku: {
        name: skuName
    }
    kind: 'StorageV2'
    properties: {}
}

output storageAccountName string = storageAccount.name
```

---

## Breakdown of the Template

### 1. Parameters

**Purpose:**  
Parameters allow you to pass in values when deploying the template, making it reusable and flexible.

**Example Parameters:**
- `storageAccountName`: The name of the storage account (string)
- `location`: The location for resource deployment (defaults to resource group location)
- `skuName`: The SKU (pricing tier) of the storage account (defaults to `Standard_LRS`)

**Syntax:**
```bicep
param storageAccountName string
param location string = resourceGroup().location
param skuName string = 'Standard_LRS'
```

**Explanation:**
- `@description` provides metadata describing the parameter.
- `param` defines a parameter and its type.
- The `location` parameter defaults to the resource group's location.

---

### 2. Resource Declaration

**Purpose:**  
Defines the Azure resource to be deployed.

**Example Resource:**  
A storage account.

```bicep
resource storageAccount 'Microsoft.Storage/storageAccounts@2022-09-01' = {
    name: storageAccountName
    location: location
    sku: {
        name: skuName
    }
    kind: 'StorageV2'
    properties: {}
}
```

**Explanation:**
- `resource`: Declares a new resource.
- `storageAccount`: Reference name within the template.
- `'Microsoft.Storage/storageAccounts@2022-09-01'`: Resource type and API version.
- Properties:
    - `name`: From `storageAccountName` parameter.
    - `location`: From `location` parameter.
    - `sku`: From `skuName` parameter.
    - `kind`: Specifies type (`StorageV2`).
    - `properties`: Empty block (no extra properties).

---

### 3. Outputs

**Purpose:**  
Outputs return values from the deployment for downstream processes.

**Example Output:**  
The name of the deployed storage account.

```bicep
output storageAccountName string = storageAccount.name
```

**Explanation:**
- `output`: Declares an output value.
- `storageAccountName`: Output variable name.
- `string`: Output type.
- Value is set to `storageAccount.name`.
