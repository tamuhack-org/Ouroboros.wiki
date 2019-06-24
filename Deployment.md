Ouroboros deployment is automated, which is fantastic for development! All you need to do is push the code, and it should eventually make its way to the end-user with no intermediate help!



**Why is this important?**

When deployments happen infrequently, they're big, scary events. In addition, a lot of code changes instantly, so something is likely to break. In contrast, when deployments happen really often (say... on every single push), they become normal and routine. When small changes occur, it's easy to pinpoint when code breaks, rather than having to dig through one, giant deployment to find the issue. So ideally, deployments should happen as frequently as possible! To accomplish that, we've automated the deployment process so that when anybody pushes to the `master` branch, their code should instantly begin the deployment process.

**Prerequisites**
- A [correctly-configured GCP project](production) is required to follow this tutorial. 
  - Most likely, you or somebody on your team has already set up the project. If not, then please follow the [production instructions](production), and ensure that you've made your service account keys!

## Creating an Encryption Key
1. Navigate to the [KMS page](https://console.cloud.google.com/security/kms) in Google Cloud Console. 
2. Click the `Create Key Ring` button.
3. Choose a key ring name, and a location in which the key is available (for most intents and purposes, `global` is fine).
4. Next, you should be asked to create a key to put on your new key ring.
   1. **Ensure that your key's purpose is `Symmetric encrypt/decrypt`**, if it's not the default. The other defaults will work fine.

## Giving Google Cloud Build KMS Permissions
By default, Google Cloud Build doesn't have access to access cryptographic keys. However, we'd like for Cloud Build to decrypt our service account's SSH key (which we created earlier), and use it to make GitHub requests. After creating and encrypting out service account's SSH key, we want to run:

```
gcloud kms keys add-iam-policy-binding \
    [KEY-NAME] --location=global --keyring=[KEYRING-NAME] \
    --member=serviceAccount:[SERVICE-ACCOUNT]@cloudbuild.gserviceaccount.com \
    --role=roles/cloudkms.cryptoKeyDecrypter
```
This will give Cloud Build permission to **exclusively** decrypt using the key and key ring that we specify.