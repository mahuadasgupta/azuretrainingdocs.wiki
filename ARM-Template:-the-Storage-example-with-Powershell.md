# Create and deploy an azure storage through ARM
In previous session we understood why ARM is needed , skeleton of an ARM . Lets understand with a basic storage creation.
Create a file in local drive<b> AzuretrainingCustomStorage.JSON</b>
<pre>
{
  "$schema": "http://schema.management.azure.com/schemas/2015-01-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
  },
  "variables": {
  },
  "resources": [
    {
      "name": "[concat('storage', uniqueString(resourceGroup().id))]",
      "type": "Microsoft.Storage/storageAccounts",
      "apiVersion": "2016-01-01",
      "sku": {
        "name": "Standard_LRS"
      },
      "kind": "Storage",
      "location": "South Central US",
      "tags": {},
      "properties": {}
    }
  ],
  "outputs": {  }
}</pre>


* > Login-AzureRmAccount
* > New-AzureRmResourceGroupDeployment -ResourceGroupName azuretraining -TemplateFile c:\azuretraining\AzuretrainingCustomStorage.JSON