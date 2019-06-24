# How is this used?
Google Cloud Build is what we use as our continuous integration/delivery (CI/CD) pipeline. When application developers push their code to the master branch of Ouroboros, Cloud Build will automatically perform the steps involved in deploying the code changes so that they're visible to the user, including:

- Running unit tests
- Building a Docker image
- Generating a Kubernetes manifest that uses the new Docker image
- Updating the Kubernetes cluster using the new manifest
- Updating [Snakeskin](https://github.com/tamuhack-org/snakeskin) with the new Kubernetes manifest, for record-keeping.

# Setting up Cloud Build for Ouroboros

TODO