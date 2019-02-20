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

then you can click **create & Review** button. You can go to the Azure portal and see under **Kubernates Service** your kubernetes service has been created.

***

# 3. Create an Azure Kubernates Cluster from CLI (Windows).
In a windows environment, Azure CLI is installed via an MSI. Once it downloaded and installed you can use it with CMD or Powershell.

once it is installerd, you can start with following powershell command. You  have to use the **Powershell** but not the Powershell ISE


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

