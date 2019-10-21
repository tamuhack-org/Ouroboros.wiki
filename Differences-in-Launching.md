The registration system is a little more time-intensive to launch than other TAMUhack apps, so the detailed instructions for launching will be detailed here.  The instructions are quite similar to the [normal instructions for launching a TAMUhack application](https://github.com/tamuhack-org/hoot/wiki/Deploying-a-new-Project/), but require the creation of [Docker Volumes](https://docs.docker.com/v17.09/engine/admin/volumes/volumes/) for persistent storage of student resumes and for the DB.

## VM Specification
What kind of machine do we want to create/pay for?
- **OS**: Latest Ubuntu (at time of writing, 19.04)
- **Machine Type**: `n1-standard-1` (which has 1 vCPU, and 3.75GB of memory)

### Install Dependencies
```bash
sudo snap install docker # Required to run Docker containers
sudo apt-get update # Always a good idea!
sudo apt-get install nginx # A reverse-proxy. See https://www.nginx.com/ for more details
```

### Docker Auth Setup
```bash
# First, we need to set up some environment variables
METADATA=http://metadata.google.internal/computeMetadata/v1
SVC_ACCT=$METADATA/instance/service-accounts/default
ACCESS_TOKEN=$(curl -H 'Metadata-Flavor: Google' $SVC_ACCT/token \
    | cut -d'"' -f 4)
sudo docker login -u oauth2accesstoken -p $ACCESS_TOKEN https://gcr.io
```

### Nginx Port Forwarding Setup
Open `/etc/nginx/sites-enabled/default` in your favorite text-editor (`nano`, `vim`, `vi`, etc.). We're going to change that file to look like the following:

```
server {
    listen 80;
    server_name register.tamuhack.com

    location / {
        proxy_set_header   X-Forwarded-For $remote_addr;
        proxy_set_header   Host $http_host;
        proxy_pass         "http://127.0.0.1:8080";
    }
}
```

### Create Folders for Volumes (NEW)
Create two new folders where we'll store our data:
```bash
mkdir db
mkdir resumes
```

### Boot it up!

```bash
docker run \
-v db:/db -v resumes:/resumes
-e MAILGUN_API_KEY=<MAILGUN_API_KEY> -e SECRET_KEY=<SECRET_KEY> \
-d -p 8080:8080 --rm <CONTAINER_NAME> # You can get CONTAINER_NAME from the GCP Container Registry for the latest version of your project
sudo systemctl restart nginx # Tell the server to start using Nginx
```

You should be done! If your server relies on environment variables, we'll detail those soon.