At this point, you already have created kubernetes cluster in your Azure account.
Now we are going to access those clusters from your **dashboard**.

Go to - Azure portal -> All services  -> search for **Kubernetes services** 

![azure portal kubernetes cluster](https://github.com/BuddhikaMayadunna/Aks/blob/master/Images/Azure%20portal%20kubernetes%20service%20clusters.JPG?raw=true)

click on one cluster and you will be able to see a link 

![view dashboard](https://github.com/BuddhikaMayadunna/Aks/blob/master/Images/View%20Kubernetes%20Dashboard.JPG?raw=true)

once you click on **View Kubernetes dashboard** you will see a window as follows. 

![Azure portal dashboard ](https://github.com/BuddhikaMayadunna/Aks/blob/master/Images/Kubernetes%20Dashboard.JPG?raw=true)

**you need to run following commands in your local environment since those are not working in the cloud shell.**

#### 1. If you do not have Azure CLI installed, [Download & Azure CLI for Windows](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-windows?view=azure-cli-latest)

#### 2. if you do not have kubectl installed in your CLI, run following command on your PowerShell.

`az aks install-cli`

#### 3. Then you need to get the credentials to your cluster. run following command on your PowerShell.

`az aks get-credentials --resource-group AKSDemoFromCloudShell --name AKSDemoClusterFromCli`

#### 4. Open your dashboard.

`az aks browse --resource-group AKSDemoFromCloudShell --name AKSDemoClusterFromCli`

### User privilage errors

![user error ](https://github.com/BuddhikaMayadunna/Aks/blob/master/Images/user%20privilage%20issues.png?raw=true)

If you get a user error as follows as the image, Use following PowerShell command to grant permissions to your service account.

`kubectl create clusterrolebinding kubernetes-dashboard -n kube-system --clusterrole=cluster-admin --serviceaccount=kube-system:kubernetes-dashboard`