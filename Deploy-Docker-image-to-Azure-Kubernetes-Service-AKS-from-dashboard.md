Great job, you have made so far. Now we are going to deploy a simple docker image to Azure kubernetes services (aks) from your dashboard.

## 1. Create an App
 Click on 
![Create Button](https://github.com/BuddhikaMayadunna/Aks/blob/master/Images/create%20resource%20button%20kubernates%20dashboard.JPG?raw=true) bitton and you will be able to see three tabs in your create page. In this scenario, you need to go to **Create an App** tab.

![Create App](https://github.com/BuddhikaMayadunna/Aks/blob/master/Images/create%20resource%20and%20host%20a%20docker%20image.JPG?raw=true)

## 2. Provide information.

I found a simple hello world angular app in docker hub. we are just going to use that image.

* App Name          - myfirstsampleaksapp
* Container image   - houssemdocker/angular-app:v1 
* Number of Nodes   - 3
* Service           -  Port - 80 / target port - 80 / protocol - TCP

## 3. Deploy.

Now, Click **Deploy ** and wait few minutes until its getting created. This will create a few things for you.

* Deployment
* 3 pods
* Service

you may need to wait until **service external endpoint** appears. once you click on that, Congratulations!, you will have an application which is running on Azure kubernetes service (aks).

![sample app created](https://github.com/BuddhikaMayadunna/Aks/blob/master/Images/sample%20angular%20app%20created.JPG?raw=true)
