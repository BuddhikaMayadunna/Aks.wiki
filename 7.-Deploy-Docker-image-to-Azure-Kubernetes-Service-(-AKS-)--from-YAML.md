We have created our first application using a docker image from the kubernetes portal. Now we are going to do the same thing with the YAML file.

**Note** - You can create a YAML file from vs code. therefore you may need to install kubernetes extension.

[deployment.yaml](https://github.com/BuddhikaMayadunna/Aks/blob/master/deployment.yaml)

In this yaml file, we are having a deployment configuration as well as a service configuration.

## Step 1
Click on 
![Create Button](https://github.com/BuddhikaMayadunna/Aks/blob/master/Images/create%20resource%20button%20kubernates%20dashboard.JPG?raw=true) button and you will be able to see three tabs in your create page. In this scenario, you can use either **CREAT FROM TEXT INPUT** tab or **CREATE FROM FILE** tab.

## Step 2
#### Option 1 
Copy and past yaml code to the text area of the **CREAT FROM TEXT INPUT** tab and Upload then it will run the deployment straightaway.

#### Option 2
Select and upload the [deployment.yaml](https://github.com/BuddhikaMayadunna/Aks/blob/master/deployment.yaml) file from the **CREATE FROM FILE** tab then it will run the deployment straightaway.

![Deploy from yaml](https://github.com/BuddhikaMayadunna/Aks/blob/master/Images/deploy%20from%20yaml.JPG?raw=true)