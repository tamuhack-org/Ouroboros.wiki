# How is this used?
Ouroboros uses Google Cloud Storage for two purposes:

#### Hosting Static Files
[In development, Django will serve your static files as a convenience](https://docs.djangoproject.com/en/2.2/howto/static-files/#serving-static-files-during-development). However, according to the docs, in production, Django will not serve those static files for security reasons. However, they provide a number of different solutions to the problem, one of which is [serving static files from a cloud service](https://docs.djangoproject.com/en/2.2/howto/static-files/deployment/#serving-static-files-from-a-cloud-service-or-cdn). The example in their docs is for Amazon's S3, but Google's Cloud Storage can (and often is used to) do the same thing.

#### Hosting Uploaded Files
During the application process, hackers will upload their resumes. We can't store these resumes in our database, so we instead upload them to a private Google Cloud Storage bucket, where we can see them later. This is accomplished through the use of [`django-storages`](https://django-storages.readthedocs.io/en/latest/backends/gcloud.html).

# Setting up GCS for Ouroboros

#### Creating a Bucket for Resumes
1. Navigate to [Google Cloud Storage](https://console.cloud.google.com/storage/browser) and click the `Create bucket` button.
2. Name your bucket. This name is unique across all of Google Cloud, even when deleted. Pick wisely.
3. The storage class impacts how quickly these files are retrieved. `Nearline` and `Coldline` are for infrequently-accessed files, whereas the `Regional`s are for frequently-accessed files. I picked `Regional`.
4. I picked `us-central1` for the bucket location, since it's closest to Texas.
5. Any file in this bucket (which is any hacker's resume) should be treated exactly the same, so choose `Bucket Policy Only`.
6. Choose `Google-managed key` (which requires no configuration)
7. Whether or not you set a retention policy is up to you. I chose to not set one.
8. Create the bucket.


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