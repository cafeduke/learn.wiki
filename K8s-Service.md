# Why Service?
* Each Pod gets its own IP in K8s
* Pods are ephemeral -- destroyed frequently -- just relocated for better distribution
* Pod IP cannot be relied on
* A service lifecycle is independent of Pod. 
* A service (Internal Service) has an IP and port

Service provides 
* Stable IP address for the entire Deployment (replicas of Pods)
* Load balancing across pods
* Inter pod communication -- Pods communicate with each other via service
  * Let's say Service-A is attached to a replica of 3 Pods (Pod-A1, Pod-A2 and Pod-A3)
  * Let's say Service-B is attached to a replica of 2 Pods (Pod-B1 and Pod-B2)
  * Communication : Pod-A1 --> Service-A --> Service-B --> Pod-B1
* External request
  * An external request (from Ingress) reaches the Service and is then routed to a Pod

# Types of K8s Services
* ClusterIP Service   (default)
* Headless Service
* NotePort Service
* LoadBalancer Service

# Cluster IP
* Ingress routing rules will configure the target service name and service port to route the request