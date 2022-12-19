# Helm

Helm is used in a couple of ways in K8s

## Helm as package manager

Helm is a package manager for K8s cluster

- Just like `apt` is package manager in Ubuntu and `yum` is package manager in `CentOS`
- Download YAML files from central repository.
- Package, upload and share YAML files for various standard use-cases.

### Helm Charts

- Lets say, we want to use `ElasticStack` for logging. This requires wiring several components such as `Stateful Set`, `ConfigMap`, `Secert`  and `Services`. Since `ElasticStack` is popular and logging is a frequently required use-case, several people will need the same.
- A reusable bundle of YAML files, shared at a centralised repository, that configures `ElasticStack` is useful for many.
- This bundle of YAML files is called **Helm Chart**.
- The repository is called **Helm Repository**.
- Helm charts exists for database Apps like MongoDB, ElasticSearch, MySQL
- Helm charts exists for monitoring Apps like Promotheus
- Look out for helm charts in https://artifacthub.io/

## Helm as templating engine

Consider a K8s cluster running several microservices.

- The YAML config of majority of the services are identical expect for the the values for few parameters like name of the deployment, container name, container image, port numbers etc.
- We could have a **template** YAML file with **placeholders**. The actual YAML can be dynamically generated from a file having values (Data Factory design pattern)
- This is reduce the overhead of user in duplicating YAML files.

### YAML template file

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: {{ .Values.name }}
spec:
  containers:
    - name: {{ .Values.container.name }}
    - image: {{ .Values.contianer.image }}
    - port: {{ .Values.container.port }}
```

### YAML value file

```yaml
##
# values.yml
# ----------
##
name: my-app
container:
  name: my-app-container
  image: my-app-image
  port: 9001
```

> Values is an object created based on the values.yml file.
> Template YAML is especially useful in CI-CD where the build pipeline will only have the template file and values can be replaced on the fly.

## Same App deployed across different environment

Consider a deployment where we have Dev, Stage and Prod K8s clusters using the the same YAML files.

```mermaid
flowchart TB

  subgraph ProdCluster
    direction LR
    c3d1(MicoService-A)
    c3d2(MicoService-B)
    c3d3(MicoService-C)
    c3d4(MicoService-D)
  end

  subgraph StageCluster
    direction LR
    c2d1(MicoService-A)
    c2d2(MicoService-B)
    c2d3(MicoService-C)
    c2d4(MicoService-D)
  end

  subgraph DevCluster
    direction LR
    c1d1(MicoService-A)
    c1d2(MicoService-B)
    c1d3(MicoService-C)
    c1d4(MicoService-D)
  end

  classDef node    fill:#b4dcff,color:black,stroke:#2864dc;
```



**Issue:** Even if we use templating, we will be generating 3 copies of all YAML files from templates and then deploying a copy per cluster.

**Solution:** Generate a custom Helm chart with all YAML files.  Redeploy the same in different clusters.

## Helm Chart Structure

```bash
mychart/             # Name of the chart
  Chart.yml        # Meta data about the chart, name version etc
  values.yml     # Default values for place holders
  charts/          # The dependencies for the current chart. May depend on other charts.
  templates/       # Template files
```

## Install helm chart

### Install with default values

```bash
helm install <chartname>
```

**Working**

- The template files from `/templates` shall be replaced with values in `values.yml`
- This is produce valid K8s YAML ready to be deployed

### Install with custom values

| mychart/values.yml                                | my-values.yml | .Values object                                    |
| ------------------------------------------------- | ------------- | ------------------------------------------------- |
| imageName: myapp<br />port:8080<br />version: 1.0 | version:2.0   | imageName: myapp<br />port:8080<br />version: 2.0 |

```bash
# Placeholders in all template files located in mychart/templates/ will be replaced as per .Values object
helm install --values=my-values.yml mychart
```

## Tiller

Helm version 3.0 **removes Tiller support** due to security concerns. Tiller was a server that had access to cluster where the YAML versions could be stored and rolledback.
