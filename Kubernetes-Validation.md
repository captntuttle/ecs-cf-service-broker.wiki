Provisioning ECS Buckets via a Cloud Foundry hosted broker utilizing Kubernetes Service Catalog

This process demonstrates the ability of the ECS Service Broker to provision buckets using Kubernetes’ Service Catalog offering. This guide does not demonstrate deploying the ECS Service Broker on Kubernetes as that is still a work in progress. The purpose of this demonstration is to validate that the broker’s code base can correctly interface with Kubernetes and is OSB API compliant. 

As mentioned before, the Kubernetes deployment configuration for the broker is not yet complete. Therefore, for the sake of this guide, we will be using the same ECS Broker code base, running on a publicly accessible Cloud Foundry. As such, broker deployment is not necessary. 

Prerequisites: 
Minikube (https://kubernetes.io/docs/tasks/tools/install-minikube/)
Service Catalog (https://svc-cat.io/docs/install/)

Once the prerequisites have been installed we need to create a file we'll call `secret.yaml` that looks like this:
```
apiVersion: v1
kind: Secret
metadata:
  name: ecs-broker
type: Opaque
stringData:
  username: 
  password: 
```
where `username` and `password` are values that we can pull from running `cf env ecs-broker-1.2.3` which returns output that includes: 
```
...
ROOT: $HOME
SCHEME: https
SECURITY_USER_NAME: 2e7xxxxxxcbd8ac52
SECURITY_USER_PASSWORD: QR-9xxxxxxxxxxxxxxxxxxhU
...
```
Once the file has been filled out run `kubectl apply -f secret.yml`

