# 1. Create an Azure account
https://azure.microsoft.com/en-us/free/?WT.mc_id=A261C142F

***

# 2. Create an Azure Kubernates Cluster from the portal.

1. Login to your Azure subscription
2. Home -> Create Resource -> find "**Kubernates Service**" -> click "**Create**" button -> It will open up a create AKS blade in Azure portal.

![Create](https://github.com/BuddhikaMayadunna/Aks/blob/master/Images/Create%20Azure%20Kubernetes%20Cluster.JPG?raw=true)

3. Select your Subscription. _Example_ - `" Visual Studio Enterprise – MPN"`
4. Select a **Resource Group**. if there is no just create a one. `"AKSDemoFromPortal"`
5. Provide a **Kubernates Cluster Name**. `"AKSDemoFromPortal"`
6. Select **Kubernates Version**. `"1.12.5"`
7. Provide **DNS Prefix**. `"AKSDemoFromPortal"`
8. Select **Node Size**  `Standard DS2 v2`
9. Select **Node Count** `3`

then you can click **create & Review** button. You can go to the Azure portal and see under **Kubernates Service** your Kubernetes service has been created.

***
# 3. Create a Kubernetes Cluster from Azure Cloud Shell
Click on  ![Cloud Shell icon](https://github.com/BuddhikaMayadunna/Aks/blob/master/Images/Cloud%20Shell%20Icon.JPG?raw=true)  which is in your Azure portal and it will bring you up the cloud shell.

![cloud Shell](https://github.com/BuddhikaMayadunna/Aks/blob/master/Images/Cloud%20Shell.JPG?raw=true)

1. First of all we need to have create a Resource Group
`az group create --name AKSDemoFromPortal --location eastus`

Output -

`{`
  `"id": "/subscriptions/30e2e629-f4fb-45f3-aef0-2bedb6f9cbf3/resourceGroups/AKSDemoFromPortal",`
  `"location": "southeastasia",`
  `"managedBy": null,`
  `"name": "AKSDemoFromPortal",`
  `"properties": {`
    `"provisioningState": "Succeeded"`
  `},`
  `"tags": null,`
  `"type": null`
`}`

2. if you want to see all the resource groups 

`az group list`

Output -

`{`
    `"id": "/subscriptions/30e2e629-f4fb-45f3-aef0-2bedb6f9cbf3/resourceGroups/AKSDemoFromPortal",`
    `"location": "southeastasia",`
    `"managedBy": null,`
    `"name": "AKSDemoFromPortal",`
    `"properties": {`
    `},`
    `"tags": null,`
  `},`
  `{`
    `"id": "/subscriptions/30e2e629-f4fb-45f3-aef0-2bedb6f9cbf3/resourceGroups/DefaultResourceGroup-SEA",`
    `"location": "southeastasia",`
    `"managedBy": null,`
    `"name": "DefaultResourceGroup-SEA",`
    `"properties": {`
      `"provisioningState": "Succeeded"`
    `"tags": null,`
    `"type": null`
  `},`
  `{`
    `"id": "/subscriptions/30e2e629-f4fb-45f3-aef0-2bedb6f9cbf3/resourceGroups/MC_AKSDemoFromPortal_AKSDemoFromPortal_southeastasia",`
    `"location": "southeastasia",`
    `"name": "MC_AKSDemoFromPortal_AKSDemoFromPortal_southeastasia",`
    `"properties": {`
      `"provisioningState": "Succeeded"`
    `},`
    `"tags": null,`
    `"type": null`
  `{`
    `"id": "/subscriptions/30e2e629-f4fb-45f3-aef0-2bedb6f9cbf3/resourceGroups/NetworkWatcherRG",`
    `"location": "southeastasia",`
    `"managedBy": null,`
    `"name": "NetworkWatcherRG",`
    `"properties": {`
      `"provisioningState": "Succeeded"`
    `},`
    `"tags": null,`
    `"type": null`
  `}`

3. To delete a resource group

`az group delete --name DefaultResourceGroup-SEA`

output -



# 3. Create an Azure Kubernates Cluster from CLI (Windows).
In a windows environment, Azure CLI is installed via an MSI. Once it downloaded and installed you can use it with CMD or Powershell.

once it is installed, you can start with following PowerShell command. You  have to use the **Powershell** but not the Powershell ISE


`az login`

`az --version` 

***

# 4. Azure Resource Manager files(ARM).

## Command-Line Interface (CLI) 
### Local Environment 
#### Install Azure CLI on Windows
In a windows environment, Azure CLI is installed via an MSI. Once it downloaded and installed you can use it with CMD or Powershell.

![ ](https://drive.google.com/file/d/1pE5kiDfLT-VmveBOHb0iPX7yzTQXndop/view?usp=sharing)

once it is done, you can start with
`az login`
`az --version` 

### Azure Cloud shell

#### Create Azure Cloud shell
[Create cloud shell](https://azure.microsoft.com/en-us/features/cloud-shell/)
## Dashboard
![create a kubernetes cluster](https://drive.google.com/file/d/1H9N6WggMx7U779hLfcuXivZCLrNuyuCD/view?usp=sharing)

