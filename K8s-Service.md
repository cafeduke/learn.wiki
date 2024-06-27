# Why Service?
## Requirement
* Each Pod gets its own IP in K8s
* Pods are ephemeral -- destroyed frequently -- just relocated for better distribution
* Pod IP cannot be relied on
* A service lifecycle is independent of Pod. While Pod get destroyed and recreated with new IP. Service's IP persists.
* A service (Internal Service) has an IP and one-or-more ports. (At each port the service can handle different types of client)

## Structure
* A service has a name `metadata.name`
* A service has a type `spec.type` which could be one among ClusterIP (default), LoadBalancer, or NodePort
* A service defines attributes (Eg: name,port,targetPort) under `spec.ports` element

```yaml
apiVersion: v1
kind: Service
metadata:
  name: httpd-service
spec:
  selector:
    app: httpd  
  ports:
    - protocol: TCP    
      name: lb-port             # Optional if only one set of ports are defined      
      port: 8080                # Listen port of the service. Ingress is configured to route request to this port
      targetPort: 80            # Origin server port. Service shall send request to a Pod at this port 
      nodePort: 30000           # Port exposed for external browser request (Testing only)
```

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
* Ingress resides inside the K8s cluster and acts as **single point of entry** into the K8s cluster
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

# Multi-port Services
* A Pod can have multiple containers, each providing its own containerPort
* Example 
  * Pod has two containers namely mongo-db-app and mongo-db-exporter
  * mongo-db-app handles database clients
  * mongo-db-exporter handles log clients like Prometheus
  * In essence, the Deployment handles two types of clients -- (1) DB clients (2) Log clients
* For each containerPort, a corresponding Service end point is required
* The service end point is created by adding attributes (name,protocol,port,targetPort) under `spec.ports` array
* In the above example, two array elements shall be configured under `spec.ports`
* When array size of `spec.ports` is more than one, the **name** attribute becomes **mandatory**
* As usual `spec.ports.port` is service's listen port and `spec.ports.targetPort` is service's origin-server port (targeting Deployment's containerPort)

# Types of K8s Services
* ClusterIP Service   (default)
* Headless Service
* NotePort Service
* LoadBalancer Service

# ClusterIP Service
* This is the default type
* The listen port configured in `spec.ports.port` is exposed **only inside** the K8s cluster
* Ingress is the single entry point into the K8s cluster
* Ingress routing rules will configure the target service name and service port to route the request

# Headless Service

## Why is there sometimes a need for pod-to-pod communication?
* In case of Stateful Pods, there arises a need for Pod-to-Pod communication bypassing Service
* Pod replicas are not identical in Stateful Pods 
  * DB pods are example for Stateful pods
  * Each DB pod will have its own persistent storage
  * Only master Stateful pod can write to DB, the worker pod cannot
  * When a new worker pod is created, the data needs to sync from latest created worker pod
* In case of ClusterIP services, a DNS lookup for the service will return the IP of the service
* The service is made Headless by configuring `spec.clusterIP` as `None`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mongodb-service-headless
spec:
  clusterIP: None                  # Note that the ClusterIP is 'None'
  selector: 
    app: mongodb
  ports:
    - protocol: TCP
      port: 27017
      targetPort: 27017
```
* A DNS lookup of the headless service will return IP address of ALL the pods
* A pod can then pick the specific IP address of the Pod it wants to sync with

## ClusterIP service and Headless service can exist together
* The ClusterIP service (Eg: mongodb-service) handles the DB client requests
* The Headless service (Eg: mongodb-service-headless) handles inter-pod requests (like data sync)

# NodePort Service
The default service (ClusterIP) makes the service accessible only within the K8s cluster. The node is not exposed to external traffic directly. External traffic will have to pass through Ingress.

* The NodePort service is defined by configuring `spec.type` as `NodePort`
* Worker node are exposed to to external traffic at `spec.ports.nodePort`. 
* A browser can thus send a request directly to the worker node's IP at the port `spec.ports.nodePort` 
* The `spec.ports.nodePort` value must be in the range 30000-32767

> Exposing worker nodes to external traffic is not secure!

# LoadBalancer Service
* A service becomes accessible externally **only** though a cloud provider's LoadBalancer (LB)
* All cloud providers have their own native LB implementation. 
* This cloud native implementation is used when service type is configured as 'LoadBalancer'

```yaml
apiVersion: v1
kind: Service
metadata:
  name: ms-service-loadbalancer
spec:
  type: LoadBalancer
  selector: 
    app: micoservice-one
  ports:
    - protocol: TCP
      port: 3200      
      targetPort: 3000
      nodePort: 30010
```
* A `spec.type` LoadBalancer automatically creates additional services
  *  ClusterIP service (port 3200) 
  * NodePort service (port 30010)
* The NodePort is exposed for each worker node here as well. However, this port is not opened for all traffic. It is only open for the native LB implementation
* In essence, the native LB implementation becomes the single entry point for external traffic.

> In production, the external traffic is handled by either Ingress or native LB from cloud provider




