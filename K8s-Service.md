# Why Service?
## Requirement
* Each Pod gets its own IP in K8s
* Pods are ephemeral -- destroyed frequently -- just relocated for better distribution
* Pod IP cannot be relied on
* A service lifecycle is independent of Pod. 
* A service (Internal Service) has an IP and port

## Service provides 
* Stable IP address for the entire Deployment (replicas of Pods)
* Load balancing across pods
* Inter pod communication -- Pods communicate with each other via service
  * Let's say Service-A is front-ending a replica of 3 Pods (Pod-A1, Pod-A2 and Pod-A3)
  * Let's say Service-B is front-ending to a replica of 2 Pods (Pod-B1 and Pod-B2)
  * Communication : Pod-A1 --> Service-B --> Pod-B1
* External request
  * An external request (from Ingress) reaches the Service and is then routed to a Pod

# Service to Pod routing

## How does service knows the the Pod IP to route requests ?
* Service's `spec.selector` defines one-or-more tags `<tag-name>:<tag-value>` (key-value pairs)
* Deployment defines one-or-more tags `spec.template.metadata.labels` for all the replica Pods
* Note: Service can look for multiple tags. Pods can have multiple tags as well.
* Only Pods having **ALL the tags** mentioned by the Service are registered as target pods.
* In essence consider the following sudo-code
```
List listPodTag =  pod.get("spec.template.metadata.labels")
List listServiceTag = service.get("spec.selector")

if (listPodTag.containsAll(listServiceTag))
   service.registerPodAsEndpoint (pod)
```
## How does service knows the the Pod port to route requests ?
* A pod can contain more than one containers (Eg: A micro service and logging service)
* Each of these containers can have their own containerPort defined in Deployment `spec.template.spec.containers.containerPort`
* Question Again: Which port does the service pick from the multiple containerPort that can be available per Pod
* Answer: The service defines `spec.ports.targetPort`

## End-to-end routing
* Browser sends request to Ingress
* Ingress routes request to Service based on configured routing rules
* Service looks at all its tags `spec.selector`
* Service picks Pods having ALL the tags 
* Service picks a Pod based on load balancing (Service is a built-in load balancer)
* Service sends the request to the Pod at the port configured in `spec.ports.targetPort`
* Service's `spec.ports.targetPort` must match the Deployments `spec.template.spec.containers.containerPort`

# K8s endpoint object
* For every service K8s creates an endpoint object with the same name
* The endpoint object keeps track of the target Pods (IP and port)
* Get details on the endpoints using `kubectl get endpoints`
* When Pod is recreated the object is updated

# Types of K8s Services
* ClusterIP Service   (default)
* Headless Service
* NotePort Service
* LoadBalancer Service



# Cluster IP
* Ingress routing rules will configure the target service name and service port to route the request