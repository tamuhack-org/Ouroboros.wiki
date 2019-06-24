For TAMUhack-specific reasons, this Django application (and all of its static files/uploads) are hosted on Google Cloud Platform (GCP). Here's the breakdown for what specific parts of GCP are used, and why:

| **GCP Service**                                                         | **Used For**                                                                                                                                                 |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [Google Kubernetes Engine](https://cloud.google.com/kubernetes-engine/) | Hosts the live Django application.                                                                                                                           |
| [Google Cloud Storage](https://cloud.google.com/storage/)               | Hosts static (CSS/JS) and hacker-uploaded files.                                                                                                             |
| [Google Cloud SQL](https://cloud.google.com/sql/)                       | Hosts the application database.                                                                                                                              |
| [Google Cloud Build](https://cloud.google.com/build/)                   | [Automatically deploys application code](deployment).                                                                                                        |
| [Google Key Management Service](https://cloud.google.com/kms/)          | Hosts cryptographic keys used to encrypt/decrypt our [machine user account](https://developer.github.com/v3/guides/managing-deploy-keys/)'s SSH credentials. |
| [Google Container Registry](https://cloud.google.com/gcr/)              | Hosts the project's Dockerfiles.                                                                                                                             |

We're going to walk through how to set up a GCP project to deploy Ouroboros on. Get comfortable.

**Please note**: Performing the following instructions will consume a small part of your GCP credit and possibly charge you money.

**Prerequisites**: 
- The [Google Cloud SDK](https://cloud.google.com/sdk/quickstarts) is used for some parts of these instructions. Please follow the instructions on your respective "Quickstart" page. I'll annotate the steps that involve `gcloud` for clarity.


## Creating a GCP Project
Here are [Google's instructions for creating a GCP project](https://console.cloud.google.com/cloud-resource-manager?_ga=2.200335662.-1461260141.1560643952). They can explain the process better than I can, but long story short, just hit the big "CREATE PROJECT" button on your Google Cloud Console.

## Enabling APIs

### What's this?
As a project owner, Google lets you selectively enable which APIs your project is going to use. Depending on the resources your project demands, you'll be billed accordingly. If money's an issue for you, Google provides a [pricing calculator](https://cloud.google.com/products/calculator/) that usually will give you a rough estimate of what you'll be charged.

### Actions To Take
The APIs we'll need to enable are:
- [Cloud Build](https://console.cloud.google.com/flows/enableapi?apiid=cloudbuild.googleapis.com&redirect=https:%2F%2Fcloud.google.com%2Fcloud-build%2Fdocs%2Fquickstart-docker&_ga=2.124921354.-1461260141.1560643952)
- [Cloud SQL](https://console.cloud.google.com/flows/enableapi?apiid=sqladmin&redirect=https:%2F%2Fconsole.cloud.google.com&_ga=2.171058464.-1461260141.1560643952)
- [Cloud KMS](https://console.cloud.google.com/security/kms/)

### Notes
If you navigate to a page on the Cloud Console as part of these instructions, and you are asked to enable an API that I haven't listed above, please open an issue on the application repository.

## Creating a Cloud SQL Instance/Database

### What's this?
In development, the Django application stores hacker data locally in a SQLite table. In production, a local database isn't usually good enough. There are two approaches that people usually take to have a database in production:
- Self-host your own database. This gives you complete control over how your database behaves.
- Use a managed database provided as a service. We chose to do this, because it reduces the need for you to configure your database, basically (knock on wood) guarantees that your DB won't crash, and is usually easier to hand off from year to year.

**If you don't want/need a managed database, you can skip this step, but we assume you know what you're doing.**

### Actions to Take

#### Setting Up the Database
1. Go ahead and navigate to [Cloud SQL](https://console.cloud.google.com/sql/instances) in the GCP Cloud Console (the previous link will take you there directly, just select your project).
2. Create a new instance.
3. Choose the PostgreSQL engine. (This choice is perfectly arbitrary, but our production settings are configured to use PostgreSQL).
4. Pick an instance ID. (I've chosen `ouroboros`)
5. You can choose whether to generate or manually create a password. **Note that if you generate it, you won't be able to see it again, so copy it down!**
6. Pick a location that best suits you. Because TAMUhack is closer to `us-central` than `us-east` or `us-west`, I picked `us-central`. The zone is for even more fine-tuning, but I left it as the default.
7. Use whatever PostgreSQL version you want. Since this is a really important application, I chose to use the latest version that wasn't labeled as beta.
8. Create the instance.

To create a database, our instance needs to be fully constructed, so wait for that to happen. 

9. Go to the `DATABASES` tab of your newly-created instance, and name your database. The name of the database **MUST** be the same as the name of the database listed in the Django settings file. For us, that means the database was named `ouroboros`.

#### Creating a Service Account
You're not done yet! You need to make a service account for your project that can access your database outside of production (so that way you can check that your production settings actually work before you deploy). This service account is also used in the [deployment instructions](deployment), so you DEFINITELY need to do this!

1. Navigate to the [Service Accounts](https://console.cloud.google.com/iam-admin/serviceaccounts) (direct link) pane of IAM & Admin.
2. Click `CREATE SERVICE ACCOUNT`.
3. Name your service account `cloudsql-proxy` (and let the page fill in the service account ID)
4. Describe the service account. This service account's credentials will allow developers to run their code on the production Cloud SQL database without having to be on Google infrastructure. In other words, this will allow you to run Django in production mode without having to deploy (to make sure it works).
   1. I chose to put `Allows developers to run their code on the production Cloud SQL database without being on Google infrastructure`.
   2. For more reading, please check out [About the Cloud SQL Proxy](https://cloud.google.com/sql/docs/postgres/sql-proxy). You can switch the docs between MySQL and PostgreSQL to suit your specific DB type.
5. You should now be able to grant permissions to the service account you want to create. Since this service account is going to allow developers to connect to our managed Cloud SQL instance remotely, I chose to give it `Cloud SQL Client` permissions.
6. Before you finish creating this service account, please click the **CREATE KEY** button at the bottom of the page. Read the warning carefully; you won't be able to get this file again, so make sure you stash it somewhere! Download it as JSON. **This file grants permission to anybody who possesses it to use your production Cloud SQL database, so don't push it to GitHub**.
7. Store that file somewhere, we'll need it for [deployment](deployment). I'm going to name it `cloudsql-proxy-creds.json`.


You're done setting up Cloud SQL! Time to move on to the next step.

## Creating a Cloud Storage Bucket

### What's this?
This Django application uses Cloud Storage for two reasons:

#### Hosting Static Files
[In development, Django will serve your static files as a convenience](https://docs.djangoproject.com/en/2.2/howto/static-files/#serving-static-files-during-development). However, according to the docs, in production, Django will not serve those static files for security reasons. However, they provide a number of different solutions to the problem, one of which is [serving static files from a cloud service](https://docs.djangoproject.com/en/2.2/howto/static-files/deployment/#serving-static-files-from-a-cloud-service-or-cdn). The example in their docs is for Amazon's S3, but Google's Cloud Storage can (and often is used to) do the same thing.

#### Hosting Uploaded Files
During the application process, hackers will upload their resumes. We can't store these resumes in our database, so we instead upload them to a private Google Cloud Storage bucket, where we can see them later. This is accomplished through the use of [`django-storages`](https://django-storages.readthedocs.io/en/latest/backends/gcloud.html).

### Actions to Take

#### Creating a Bucket for Resumes

1. Navigate to [Google Cloud Storage](https://console.cloud.google.com/storage/browser) and click the `Create bucket` button.
2. Name your bucket. This name is unique across all of Google Cloud, even when deleted. Pick wisely.
3. The storage class impacts how quickly these files are retrieved. `Nearline` and `Coldline` are for infrequently-accessed files, whereas the `Regional`s are for frequently-accessed files. I picked `Regional`.
4. I picked `us-central1` for the bucket location, since it's closest to Texas.
5. Any file in this bucket (which is any hacker's resume) should be treated exactly the same, so choose `Bucket Policy Only`.
6. Choose `Google-managed key` (which requires no configuration)
7. Whether or not you set a retention policy is up to you. I chose to not set one.
8. Create the bucket.

#### Giving Django Access to the Bucket
Django uses `django-storages` in production to read and write files to Google Cloud Storage. We'll need to give it access to the bucket, and for that, we'll need a service account.

1. Navigate to the [Service Accounts](https://console.cloud.google.com/iam-admin/serviceaccounts) page on Google Cloud Console. 
2. Click the big `CREATE SERVICE ACCOUNT` button.
3. Give the service account a descriptive name. I chose `django-storages`.
4. Give the service account a description. I chose "Gives django-storages permission to read/write to resume bucket".
5. I gave the service account two roles: `Storage Object Creator`, and `Storage Object Viewer`. This enables the service account to create and view objects in a bucket.
6. Before you finish creating this service account, please click the **CREATE KEY** button at the bottom of the page. Read the warning carefully; you won't be able to get this file again, so make sure you stash it somewhere! Download it as JSON. **This file grants permission to anybody who possesses it to this bucket, so don't push it to GitHub**.
7. Store that file somewhere, we'll need it for [deployment](deployment). I'm going to name it `django-storages-creds.json`.

#### Creating a Bucket for Static Files (Requires `gcloud`)
This bucket will host the CSS/JS required for the Django application, so the bucket needs to be **accessible to the public** and **read-only**.
1. Create a GCS bucket with a name of your choice using the following command. Note that `gsutil` is pre-installed when you install the Google Cloud SDK.
    ```bash
    gsutil mb gs://<YOUR STATIC FILES BUCKET NAME HERE> 
    ```
2. Set the bucket to be accessible by the public, and make sure that it's read-only to them:
   ```bash
   gsutil defacl set public-read gs://<YOUR STATIC FILES BUCKET NAME HERE>
   ```
3. Now collect all of the Django static files into one directory:
   ```bash
   python manage.py collectstatic
   ```
4. Upload the collected static files to our new bucket:
   ```bash
   # The directory after -R will depend on the setting 
   # STATIC_ROOT found in settings/base.py
   gsutil rsync -R public/ gs://<YOUR STATIC FILES BUCKET NAME HERE>
   ```
5. If you now go to [Google Cloud Storage in the Cloud Console](https://console.cloud.google.com/storage/browser), you should see a new bucket for your static files.
6. Lastly, you'll need to change the `STATIC_URL` setting in the Django settings to point to your new bucket:

```python
STATIC_URL = "http://storage.googleapis.com/<YOUR STATIC FILES BUCKET NAME HERE>/"
```

That's it for Google Cloud Storage!