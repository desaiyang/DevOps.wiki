https://openliberty.io/guides/kubernetes-intro.html#building-and-containerizing-the-microservices

Deploying microservices to Kubernetes
duration 25 minutes
Deploy microservices in Open Liberty Docker containers to Kubernetes and manage them with the Kubernetes CLI, kubectl.

https://stackoverflow.com/questions/38979231/imagepullbackoff-local-repository-with-minikube

Check this great article: How to Run Locally Built Docker Images in Kubernetes

My Environment
OS: Debian
Version: 11 (Bullseye)
Minikube: v1.24.0
Kubectl: v1.22.4
Docker: 20.10.5+dfsg1
It covers all wrong image stages and workarounds.

Stages

ErrImagePull
Edit deployment.yaml and add imagePullPolicy: Never:

apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-local-deployment
spec:
  template:
    metadata:
      name: my-pod
    spec:
      containers:
      - name: my-container
        image: my-local-image    # The one built and tagged locally
        imagePullPolicy: Never   # So it doesn't pull the image from remote registry
ErrImageNeverPull
Run: eval $(minikube -p minikube docker-env)

that outputs environment variables needed to point the local Docker daemon to the minikube internal Docker registry

Finally
Rebuild the image, to install it in minikube registry:

docker build . -t my-image