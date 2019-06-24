# How is this used?
Service accounts are GCP accounts that you create within your project to automatically perform tasks on your behalf.

# Setting up service accounts for Ouroboros
To run Ouroboros completely on GCP, two service accounts are required: one for Cloud SQL, and one for Google Cloud Storage (GCS).

Make sure you've done the following two tasks before continuing:

- [Setting up Cloud SQL for Ouroboros]()
- [Setting up GCS for Ouroboros]()

## Creating a Cloud SQL Service Account
Ouroboros uses the Cloud SQL proxy to read/write to the Cloud SQL instance in production mode. However, this proxy needs to authenticate with Cloud SQL. We use a service account to authenticate on the developer's behalf. Here's how to create the account.

1. Navigate to the [Service Accounts](https://console.cloud.google.com/iam-admin/serviceaccounts) (direct link) pane of IAM & Admin.
2. Click `CREATE SERVICE ACCOUNT`.
3. Name your service account `cloudsql-proxy` (and let the page fill in the service account ID)
4. Describe the service account. This service account's credentials will allow developers to run their code on the production Cloud SQL database without having to be on Google infrastructure. In other words, this will allow you to run Ouroboros in production mode without having to deploy (to make sure it works).
   1. I chose to put `Allows developers to run their code on the production Cloud SQL database without being on Google infrastructure`.
   2. For more reading, please check out [About the Cloud SQL Proxy](https://cloud.google.com/sql/docs/postgres/sql-proxy). You can switch the docs between MySQL and PostgreSQL to suit your specific DB type.
5. You should now be able to grant permissions to the service account you want to create. Since this service account is going to allow developers to connect to our managed Cloud SQL instance remotely, I chose to give it `Cloud SQL Client` permissions.
6. Before you finish creating this service account, please click the **CREATE KEY** button at the bottom of the page. Read the warning carefully; you won't be able to get this file again, so make sure you stash it somewhere! Download it as JSON. **This file grants permission to anybody who possesses it to use your production Cloud SQL database, so don't push it to GitHub**.
7. Store that file somewhere, we'll need it for [deployment](deployment). I'm going to name it `cloudsql-proxy-creds.json`.

## Creating a Google Cloud Storage Service Account
Ouroboros uses `django-storages` in production to read and write files to Google Cloud Storage. We'll need to give it access to the bucket, and for that, we'll need a service account.

1. Navigate to the [Service Accounts](https://console.cloud.google.com/iam-admin/serviceaccounts) page on Google Cloud Console. 
2. Click the big `CREATE SERVICE ACCOUNT` button.
3. Give the service account a descriptive name. I chose `django-storages`.
4. Give the service account a description. I chose "Gives django-storages permission to read/write to resume bucket".
5. I gave the service account two roles: `Storage Object Creator`, and `Storage Object Viewer`. This enables the service account to create and view objects in a bucket.
6. Before you finish creating this service account, please click the **CREATE KEY** button at the bottom of the page. Read the warning carefully; you won't be able to get this file again, so make sure you stash it somewhere! Download it as JSON. **This file grants permission to anybody who possesses it to this bucket, so don't push it to GitHub**.
7. Store that file somewhere, we'll need it for [deployment](deployment). I'm going to name it `django-storages-creds.json`.
