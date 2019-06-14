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
Once the file has been filled out run `kubectl apply -f secret.yml`. We can fetch the secret like so:
```
 $ kubectl describe secret ecs-broker
Name:         ecs-broker
Namespace:    default
Labels:       <none>
Annotations:
Type:         Opaque

Data
====
password:  32 bytes
username:  16 bytes
```

With the secret created we can now register the remote service broker like so:
```
svcat register ecs-broker --url http://<remote address> --scope cluster --basic-secret ecs-broker
```
And we can see our available services with:
```
 $ svcat marketplace
       CLASS          PLANS                      DESCRIPTION
+-----------------+-----------+-----------------------------------------------+
  ecs-bucket        unlimited   Dell EMC ECS private object storage bucket
                    5gb
  ecs-file-bucket   5gb         Dell EMC ECS private object storage bucket
                                with file support
                    unlimited
```

Binding Information
Now that we can provision buckets we'll want to do just that with `svcat provision svcat-bucket --class ecs-bucket --plan 5gb`

We can see our bucket with:
```
 $ svcat get instance svcat-bucket -o yaml
metadata:
  creationTimestamp: 2019-06-14T16:38:56Z
  finalizers:
  - kubernetes-incubator/service-catalog
  generation: 1
  name: svcat-bucket
  namespace: default
  resourceVersion: "2562"
  selfLink: /apis/servicecatalog.k8s.io/v1beta1/namespaces/default/serviceinstances/svcat-bucket
  uid: e718139c-8ec2-11e9-acfe-0242ac110005
spec:
  clusterServiceClassExternalName: ecs-bucket
  clusterServiceClassRef:
    name: 56871ea4-0316-46ad-9343-edfc29bfee27
  clusterServicePlanExternalName: 5gb
  clusterServicePlanRef:
    name: d4034aff-224d-4176-8294-877c9affd8d4
  externalID: e7180537-8ec2-11e9-acfe-0242ac110005
  parameters: {}
  updateRequests: 0
  userInfo:
    groups:
    - system:masters
    - system:authenticated
    uid: ""
    username: minikube-user
status:
  asyncOpInProgress: false
  conditions:
  - lastTransitionTime: 2019-06-14T16:39:06Z
    message: The instance was provisioned successfully
    reason: ProvisionedSuccessfully
    status: "True"
    type: Ready
  deprovisionStatus: Required
  externalProperties:
    clusterServicePlanExternalID: d4034aff-224d-4176-8294-877c9affd8d4
    clusterServicePlanExternalName: 5gb
    userInfo:
      groups:
      - system:masters
      - system:authenticated
      uid: ""
      username: minikube-user
  observedGeneration: 1
  orphanMitigationInProgress: false
  provisionStatus: Provisioned
  reconciledGeneration: 1
```



