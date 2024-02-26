To deploy the Docker Image, we will be making use of a Cloud Provider since it is free to host services on these platforms. We have previously used Google Cloud to deploy the server, however you should be able to host on other platforms like AWS or Azure and such. Below are the instructions to host on Google Cloud

Before start these steps make sure to create a GCP account, preferably linked to a **DS3 Developer Email**

[GCP Price Calculator](https://cloud.google.com/products/calculator-legacy/#id=90a658a4-808f-448f-a909-57fe8805a847)

## MongoDB Atlas

1. Sign in to the DS3 Developers [MongoDB Atlas](https://account.mongodb.com/account/login), and check to see if the `azure-datathon` cluster is active, if it not activate it

2. Go to `Database Access` and edit the user `gcp` password 

3. Autogenerate and Save the PASSWORD for later use

## Setup GCP Project

1. Once a GCP Account has been setup, go [here](https://console.cloud.google.com/projectcreate) to Create a Project

2. Enter the Project Name as: `DS3 Datathon <YEAR> Leaderboard`

3. Create the Project, and wait for the resources to be provisioned

4. Navigate over to the Billing and complete the setup there

5. Under setup a Budget and Alert to ensure that an alert is sent if you are billed for resources

6. Once Billing is setup, navigate to **APIs & Services** to initiate the following services:
   -  Secret Manager API 
   -  Cloud Run API
   -  Cloud Scheduler API

## gcloud cli

Much of the below guide will make use of the cli, so start here and then proceed:

1. Follow the step-by-step quick start guide on the official [docs](https://cloud.google.com/sdk/docs/install-sdk) to install `gcloud` SDK

2. After running `gcloud init`, select the above project from the list

## Google IAM

Before, you deploy any services it is crucially that you create a GCP Service Account its role is manage the deployment and ensure you are following the Least Privileges Principal.

1. Create the Service Account called: `DS3 Leaderboard Runner`

   ```bash
   gcloud iam service-accounts create ds3-leaderboard-runner --display-name "DS3 Leaderboard Runner"
   ```

2. After creating the Service Account, provide it the permission for *Secret Manager Secret Accessor*

   ```bash
   gcloud projects add-iam-policy-binding ds3-2025-datathon-leaderboard 
     --member='serviceAccount:--member=serviceAccount:SERVICE_ACCOUNT_NAME@PROJECT_ID.iam.gserviceaccount.com' 
     --role='roles/secretmanager.secretAccessor'
   ```

3. After creating the Service Account, provide it the permission for *Cloud Run Invoker*

   ```bash
   gcloud projects add-iam-policy-binding ds3-2025-datathon-leaderboard 
     --member='serviceAccount:SERVICE_ACCOUNT_NAME@PROJECT_ID.iam.gserviceaccount.com' 
     --role='roles/run.invoker'
   ```

## Google Secrets Manager

Before we can deploy the Docker Image, we configure secrets to setup the environment variables

1. Create secret `KAGGLE_KEY`:

   ```bash
   echo -n <KAGGLE_KEY> | gcloud secrets create KAGGLE_KEY --data-file='-'
   ```

2. Create secret `KAGGLE_USERNAME`:

   ```bash
   echo -n <KAGGLE_USERNAME> | gcloud secrets create KAGGLE_USERNAME --data-file='-'
   ```

3. Create secret `MONGO_DB`:


   ```bash
   echo -n prod | gcloud secrets create MONGO_DB --data-file='-'
   ```

4. Create secret `MONGO_URI`:


   ```bash
   echo -n 'mongodb+srv://gcp:<PASSWORD>@azure-datathon.qzzfe1n.mongodb.net/?retryWrites=true&w=majority' | 
   gcloud secrets create MONGO_URI --data-file='-'
   ```

## Google Cloud Run

```bash
gcloud run deploy leaderboard \
 --max-instances=1 \
 --service-account='SERVICE_ACCOUNT_NAME@PROJECT_ID.iam.gserviceaccount.com' \
 --timeout=300 \
 --memory=512Mi \
 --port=8000 \
 --set-secrets=KAGGLE_KEY=KAGGLE_KEY:latest,KAGGLE_USERNAME=KAGGLE_USERNAME:latest,MONGO_DB=MONGO_DB:latest,MONGO_URI=MONGO_URI:latest \
 --image='docker.io/devds3/leaderboard:<TAG_NAME>' \
 --cpu-boost \
 --allow-unauthenticated \
 --description='DS3 Datathon Leaderboard Server' \
 --region='us-central1'
```

## Google Cloud Scheduler

