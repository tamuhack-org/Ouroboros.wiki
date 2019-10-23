The registration system is a little more time-intensive to launch than other TAMUhack apps, so the detailed instructions for launching will be detailed here.  The instructions are quite similar to the [normal instructions for launching a TAMUhack application](https://github.com/tamuhack-org/hoot/wiki/Deploying-a-new-Project/), but require the creation of [Docker Volumes](https://docs.docker.com/v17.09/engine/admin/volumes/volumes/) and [Docker bind mounts](https://docs.docker.com/storage/bind-mounts/) for persistent storage of student resumes and for the DB.

All of TAMUhack runs on Google Cloud Platform (GCP), specifically on Google Compute Engine (GCE), which, from a high-level, allows us to create Ubuntu machines that we can then configure into servers. This guide assumes that your project is containerized using Docker. If you don't already have access, you'll need to be granted access to the GCP by somebody who has administrative privileges on it. Ask an existing dev lead.

## VM Specification (Same)
What kind of machine do we want to create/pay for?
- **OS**: Latest Ubuntu (at time of writing, 19.04)
- **Machine Type**: `n1-standard-1` (which has 1 vCPU, and 3.75GB of memory)

### Create the VM
Using Google Cloud Console, create the GCE VM according to the specifications above. **If you're ready to release your new app to the public, you'll need to [reserve a static external IP address](https://cloud.google.com/compute/docs/ip-addresses/reserve-static-external-ip-address) for your VM. Keep note of this IP address, we'll need to point to it using DNS!

## SSH in
SSH into the newly-created VM using one of their provided methods (using the `gcloud` command is recommended).

### Install Dependencies (Same)
```bash
sudo snap install docker # Required to run Docker containers
sudo apt-get update # Always a good idea!
sudo apt-get install nginx # A reverse-proxy. See https://www.nginx.com/ for more details
```

### Docker Auth Setup (Same)
```bash
# First, we need to set up some environment variables
METADATA=http://metadata.google.internal/computeMetadata/v1
SVC_ACCT=$METADATA/instance/service-accounts/default
ACCESS_TOKEN=$(curl -H 'Metadata-Flavor: Google' $SVC_ACCT/token \
    | cut -d'"' -f 4)
sudo docker login -u oauth2accesstoken -p $ACCESS_TOKEN https://gcr.io
```

### Copy Static Assets (NEW)
Production Django does not [like to serve static files](https://docs.djangoproject.com/en/dev/howto/static-files/), so we need to copy Django's static assets so they can be served by Nginx. Here's how it works (this uses the [`gcloud compute scp`](https://cloud.google.com/sdk/gcloud/reference/compute/scp) command, no other known way exists to do this):

1. Collect all of the static files into one directory using the [`collectstatic`](https://docs.djangoproject.com/en/dev/ref/contrib/staticfiles/#django-admin-collectstatic) management command:
```bash
python3 manage.py collectstatic
```
2. Copy the newly-created directory onto the Compute Engine VM at a specified point (I chose /www/public)
```bash
gcloud compute scp --recurse \                                                              
--project "<GCP_PROJECT_NAME>" public root@<VM_NAME>:/www/public
```
3. You're done! You'll serve these static files when [port forwarding](#nginx-port-forwarding-setup-new).

### Set Up Resume Serving (NEW)
We need to serve resumes so that administrators can export them and save them for later. Make a directory to hold resumes wherever you'd like. We'll create a [Docker bind mount](https://docs.docker.com/storage/bind-mounts/) so that admins can view these later, referring to this new directory as `<PATH_TO_RESUMES_DIR>`.

### Nginx Port Forwarding Setup (NEW)
Open `/etc/nginx/sites-enabled/default` in your favorite text-editor (`nano`, `vim`, `vi`, etc.). We're going to change that file to look like the following:

```
server {
    listen 80; # For HTTP traffic on the default port (port 80)...
    server_name <example.com>; # ...That's looking for a website named <example.com>...

    location / {
        proxy_set_header   X-Forwarded-For $remote_addr; # ...Mark that traffic as being forwarded to a different server...
        proxy_set_header   Host $http_host;
        proxy_pass         "http://127.0.0.1:<EXPOSED_PORT>"; # ...Which can be found here.
    }

    # Serving static content
    location /public/ { # For any requests that are looking for <example.com>/public/ ...
        alias /www/public/; # ... give them the contents of the folder /www/public/
    }

    # Serving resume content
    location /resumes/ { # For any requests that are looking for <example.com>/resumes/ ...
        alias <PATH_TO_RESUMES_DIR>; # ... give them the contents of the resumes directory

}
```

### Boot it up!

```bash
docker run -d -v db:/db --mount type=bind,source="<PATH_TO_RESUMES_DIR>",target=/resumes -e MAILGUN_API_KEY=<MAILGUN_API_KEY> -e SECRET_KEY=<SECRET_KEY> -p 8080:8080 <CONTAINER_NAME> # You can get CONTAINER_NAME from the GCP Container Registry for the latest version of your project
sudo systemctl start nginx # Tell the server to start using Nginx
```
