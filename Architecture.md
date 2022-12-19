# Architecture

## Worker Nodes

Each K8s worker node will have multiple pods running on it. The worker nodes do most of the work and hence the name.

Every worker nodes must have the following **three** processes running

- Container runtime -- The most popular container runtime is Docker.
- Kubelet -- A K8s process that schedules the pods in the nodes. Kubelet is responsible for running the pod inside the node and assigning resources from the node to the pod. So Kubelet manages the node and the container runtime.
- Kube Proxy -- We said a K8s service, with a static IP shall load-balance among pod distributed in multiple nodes. The service actually goes via the kube-proxy. If a source pod is making a request to access another target pod via service. The service prioritises a target  pod running on the same node thus reducing network overhead.

## Master Nodes

Master Nodes take care of the following

- Interacting with the worker nodes
- Adding and removing nodes from the K8s cluster
- Monitor the pods
- Re-order or recreate pods across nodes

Every master node has the following **four** process running

- API Server
  - A user interacts with the API server using some client -- The client could be K8s UI dashboard, kubelet CLI or K8s APIs
  - API server acts as **cluster gateway** -- Gets initial request of any updates or query from the client.
  - API server acts as **gatekeeper** -- Ensure Authenticated requests get through to the cluster.
  - Any request first reaches API Server, gets validated and is then forwarded to other process on the master nodes.
  - Any monitoring request/query regarding **status or health of the deployment** happens via API Server
  - This is good for security as there is only **one entry point** into the cluster.
- Scheduler
  - Say, we want to start a new pod. The request goes to API Server which then forwards the request to Scheduler
  - The Scheduler shall start the pod on the worker node.
  - The Scheduler has the **intelligence** to pick the worker node for a given pod and does not just do it randomly. For example, the scheduler looks at the resources required by the pod, the available resources on each worker node, the type of pods already running on each worker node etc to pick the target worker node.
  - The Scheduler only picks the target node. The process that actually starts the pod is the Kubelet running on that worker node.
- Controller Manager
  - **Detect state changes**  -- For example, pods die on any node
  - After detection, the control manager shall contact the scheduler to schedule the pod creation.
  - The control manager thus detects state changes and ensures state is maintained.
- etcd
  - A key-value store of the K8s cluster state -- It can be considered as the **cluster brain**.
  - All changes of pod's death, recreation etc are all stored in etcd.
  - All this mechanism of scheduler, controller manager **works based on the data** stored in etcd.
    - How does Scheduler know what resources are available on which worker node?
    - How Controller Manager know that the cluster state changed -- pod died or Kubelet restarted a pod etc?
    - How does API Server know about the health/status of a deployment?

A K8s cluster is typically made up of multiple master nodes each running all these processes.

- The API server is load balanced across master nodes
- etcd forms a distributed storage across all the master nodes

## Master Vs worker Nodes

Master nodes require less resources. Worker nodes do the actual work and may need more resources and more instances. A small cluster deployment may have two master and three worker nodes.

A master/worker node is added as follows

- Get a bare metal server
- Install corresponding master/worker processes
- Add the node to the K9s cluster
