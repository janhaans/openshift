# `oc` Quick Reference: Essential CLI Commands

## Command list

| # | Purpose | Command |
|---|---|---|
| 1 | Log in to the cluster | `oc login -u <user> -p <password> <api-url>` |
| 2 | Create a new project | `oc new-project <name>` |
| 3 | Status of the current project | `oc status` |
| 4 | Status of another project | `oc status -n <project>` |
| 5 | Status of all namespaces (cluster admin) | `oc status -A` |
| 6 | Deploy a new application | `oc new-app <source>` |
| 7 | View resources with extra details | `oc get pods -o wide` |
| 8 | View logs | `oc logs <pod>` / `oc logs deployment/<name>` |
| 9 | List the available API resources | `oc api-resources` |
| 10 | General help | `oc help` |
| 11 | Help for a specific command | `oc <command> --help` |
| 12 | Advanced cluster management | `oc adm -h` |

---

# Examples with sample output

> The output below is made up but realistic, so names, URLs, IPs and ages will differ in your cluster.

---

## 1. Log in to the cluster: `oc login`

```bash
oc login -u developer -p developer https://api.ocp4.example.com:6443
```
```
Login successful.

You have one project on this server: "default"

Using project "default".
```

```bash
oc whoami
```
```
developer
```

```bash
oc whoami --show-server
```
```
https://api.ocp4.example.com:6443
```

---

## 2. Create a new project: `oc new-project`

```bash
oc new-project my-project
```
```
Now using project "my-project" on server "https://api.ocp4.example.com:6443".

You can add applications to this project with the 'new-app' command. For example, try:

    oc new-app rails-postgresql-example

to build a new example application in Ruby. Or use kubectl to deploy a simple Kubernetes application:

    kubectl create deployment hello-node --image=registry.k8s.io/e2e-test-images/agnhost:2.43 -- /agnhost serve-hostname
```

```bash
oc project
```
```
Using project "my-project" on server "https://api.ocp4.example.com:6443".
```

---

## 3. Status of the current project: `oc status`

```bash
oc status
```
```
In project my-project on server https://api.ocp4.example.com:6443

svc/first-app - 172.30.45.120:8080
  deployment/first-app deploys istag/first-app:latest <-
    bc/first-app source builds https://github.com/example/first-app.git on openshift/nodejs:18-ubi8
    deployment #2 running for 2 days - 2 pods
    deployment #1 deployed 2 days ago

1 info identified, use 'oc status --suggest' to see details.
```

---

## 4. Status of another project: `oc status -n <project>`

```bash
oc status -n openshift-console
```
```
In project openshift-console on server https://api.ocp4.example.com:6443

https://console-openshift-console.apps.ocp4.example.com (reencrypt/redirect) (svc/console)
  deployment/console deploys quay.io/openshift-release-dev/ocp-v4.0-art-dev@sha256:...
    deployment #1 running for 30 days - 2 pods

https://downloads-openshift-console.apps.ocp4.example.com (edge/redirect) (svc/downloads)
  deployment/downloads deploys quay.io/openshift-release-dev/ocp-v4.0-art-dev@sha256:...
    deployment #1 running for 30 days - 2 pods
```

---

## 5. Status of all namespaces: `oc status -A`

```bash
oc status -A
```
```
Showing all projects on server https://api.ocp4.example.com:6443

In project my-project
svc/first-app - 172.30.45.120:8080
  deployment/first-app deploys istag/first-app:latest
    deployment #2 running for 2 days - 2 pods

In project openshift-console
https://console-openshift-console.apps.ocp4.example.com (reencrypt/redirect) (svc/console)
  deployment/console deploys quay.io/openshift-release-dev/...
...
```

> The transcript says "minus a", but the flag is a capital `-A` (the long form is `--all-namespaces`). You need cluster-admin rights for this.

---

## 6. Deploy a new application: `oc new-app`

**From a Git repository:**
```bash
oc new-app https://github.com/example/first-app.git --name first-app
```
```
--> Found image 4a1b2c3 (2 weeks old) in image stream "openshift/nodejs" under tag "18-ubi8" for "nodejs"
...
--> Creating resources ...
    imagestream.image.openshift.io "first-app" created
    buildconfig.build.openshift.io "first-app" created
    deployment.apps "first-app" created
    service "first-app" created
--> Success
    Build scheduled, use 'oc logs -f buildconfig/first-app' to track its progress.
    Application is not exposed. You can expose services to the outside world by executing one or more of the commands below:
     'oc expose service/first-app'
    Run 'oc status' to view your app.
```

**From a container image:**
```bash
oc new-app --image=quay.io/example/hello-world:latest --name hello
```
```
--> Found container image 9f8e7d6 (3 days old) from quay.io for "quay.io/example/hello-world:latest"
--> Creating resources ...
    imagestream.image.openshift.io "hello" created
    deployment.apps "hello" created
    service "hello" created
--> Success
```

**From a template:**
```bash
oc new-app --template=mysql-ephemeral -p MYSQL_USER=user -p MYSQL_PASSWORD=pass
```
```
--> Deploying template "openshift/mysql-ephemeral" to project my-project
...
--> Success
```

**From local source code:**
```bash
oc new-app . --name local-app
```

---

## 7. View resources with extra details: `oc get pods -o wide`

```bash
oc get pods
```
```
NAME                         READY   STATUS    RESTARTS   AGE
first-app-7d9f8c6b5-4xk2p    1/1     Running   0          2d
first-app-7d9f8c6b5-9tqzm    1/1     Running   1          2d
```

```bash
oc get pods -o wide
```
```
NAME                        READY   STATUS    RESTARTS   AGE   IP            NODE       NOMINATED NODE   READINESS GATES
first-app-7d9f8c6b5-4xk2p   1/1     Running   0          2d    10.128.2.15   worker-0   <none>           <none>
first-app-7d9f8c6b5-9tqzm   1/1     Running   1          2d    10.131.0.22   worker-1   <none>           <none>
```

---

## 8. View logs: `oc logs`

**Logs of a deployment:**
```bash
oc logs deployment/first-app
```
```
Found 2 pods, using pod/first-app-7d9f8c6b5-4xk2p
> first-app@1.0.0 start
> node server.js

Server listening on port 8080
GET / 200 3.214 ms - 512
```

**Logs of a specific pod:**
```bash
oc logs first-app-7d9f8c6b5-9tqzm
```
```
Server listening on port 8080
GET /health 200 0.812 ms - 2
```

**Follow logs live:**
```bash
oc logs -f deployment/first-app
```

**Logs of the previous (crashed) container:**
```bash
oc logs first-app-7d9f8c6b5-9tqzm --previous
```
```
Error: Cannot find module 'express'
```

---

## 9. List the available API resources: `oc api-resources`

```bash
oc api-resources
```
```
NAME                    SHORTNAMES   APIVERSION                  NAMESPACED   KIND
configmaps              cm           v1                          true         ConfigMap
nodes                   no           v1                          false        Node
pods                    po           v1                          true         Pod
services                svc          v1                          true         Service
deployments             deploy       apps/v1                     true         Deployment
buildconfigs            bc           build.openshift.io/v1       true         BuildConfig
imagestreams            is           image.openshift.io/v1       true         ImageStream
routes                                route.openshift.io/v1       true         Route
projects                             project.openshift.io/v1     false        Project
...
```

**Only namespaced resources:**
```bash
oc api-resources --namespaced=true
```

**Only resources from one API group:**
```bash
oc api-resources --api-group=route.openshift.io
```
```
NAME     SHORTNAMES   APIVERSION              NAMESPACED   KIND
routes                route.openshift.io/v1   true         Route
```

---

## 10. General help: `oc help`

```bash
oc help
```
```
OpenShift Client

This client helps you develop, build, deploy, and run your applications on any
OpenShift or Kubernetes cluster.

Basic Commands:
  login           Log in to a server
  new-project     Request a new project
  new-app         Create a new application
  status          Show a high level overview of the current project
  project         Switch to another project
  projects        Display existing projects
  explain         Get documentation for a resource

Build and Deploy Commands:
  rollout         Manage a Kubernetes deployment or OpenShift deployment config
  rollback        Revert part of an application back to a previous deployment
  new-build       Create a new build configuration
  start-build     Start a new build
  ...

Application Management Commands:
  create          Create a resource from a file or from stdin
  apply           Apply a configuration to a resource by file name or stdin
  get             Display one or many resources
  set             Commands that help set specific features on objects
  label           Update the labels on a resource
  expose          Expose a replicated application as a service or route
  scale           Set a new size for a deployment, replica set, or replication controller
  ...

Troubleshooting and Debugging Commands:
  logs            Print the logs for a container in a pod
  rsh             Start a shell session in a container
  exec            Execute a command in a container
  debug           Launch a new instance of a pod for debugging
  describe        Show details of a specific resource or group of resources
  ...

Advanced Commands:
  adm             Tools for managing a cluster
  replace         Replace a resource by file name or stdin
  patch           Update fields of a resource
  ...
```

---

## 11. Help for a specific command: `oc <command> --help`

```bash
oc create --help
```
```
Create a resource from a file or from stdin.

 JSON and YAML formats are accepted.

Examples:
  # Create a pod using the data in pod.json
  oc create -f ./pod.json

Available Commands:
  configmap             Create a config map from a local file, directory or literal value
  deployment            Create a deployment with the specified name
  namespace             Create a namespace with the specified name
  route                 Expose containers externally via secured routes
  secret                Create a secret using a specified subcommand
  service               Create a service using a specified subcommand
  ...

Usage:
  oc create -f FILENAME [options]
```

The same help is also available as:
```bash
oc help create
oc create -h
```

To get documentation on a resource's fields:
```bash
oc explain pod.spec.containers
```
```
KIND:       Pod
VERSION:    v1

FIELD: containers <[]Container>

DESCRIPTION:
    List of containers belonging to the pod. Containers cannot currently be
    added or removed. There must be at least one container in a Pod.
...
```

> The transcript says "OC create help". As a command, that is `oc create --help` (or `oc help create`).

---

## 12. Advanced cluster management: `oc adm -h`

```bash
oc adm -h
```
```
Administrative Commands

Actions for administering an OpenShift cluster are exposed here.

Cluster Management:
  upgrade                     Upgrade a cluster or adjust the upgrade channel
  top                         Show usage statistics of resources on the server
  must-gather                 Launch a new instance of a pod for gathering debug information

Node Management:
  drain                       Drain node in preparation for maintenance
  cordon                      Mark node as unschedulable
  uncordon                    Mark node as schedulable
  taint                       Update the taints on one or more nodes
  node-logs                   Display and filter node logs

Security and Policy:
  new-project                 Create a new project
  policy                      Manage cluster authorization and security policy
  groups                      Manage groups
  certificate                 Approve or reject certificate requests
  ...

Maintenance:
  prune                       Remove older versions of resources from the server
  ...
```

Some `oc adm` examples:
```bash
oc adm top nodes
```
```
NAME       CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
master-0   812m         23%    9876Mi          65%
worker-0   1204m        34%    7123Mi          47%
worker-1   976m         27%    6542Mi          43%
```

```bash
oc adm cordon worker-1
```
```
node/worker-1 cordoned
```

```bash
oc adm policy add-role-to-user admin developer -n my-project
```
```
clusterrole.rbac.authorization.k8s.io/admin added: "developer"
```

---

### Exam tip

During the exam, `oc help`, `oc <command> --help` and `oc explain` are your built-in documentation. Use them to check the right flags and syntax quickly.

# `oc` Quick Reference: Querying, Formatting and Filtering Resources

## Command list

| # | Purpose | Command |
|---|---|---|
| 1 | List resources | `oc get <resource>` |
| 2 | Full output in YAML | `oc get <resource> <name> -o yaml` |
| 3 | Full output in JSON | `oc get <resource> <name> -o json` |
| 4 | Readable details and events | `oc describe <resource> <name>` |
| 5 | Find one attribute | `oc get ... -o yaml \| grep <term>` |
| 6 | Pick the columns | `oc get <resource> -o custom-columns=...` |
| 7 | Format with a template | `oc get <resource> -o template --template=...` |
| 8 | Pull out fields with JSONPath | `oc get <resource> -o jsonpath='{...}'` |
| 9 | Filter by label | `oc get <resource> -l key=value` |
| 10 | Filter by field | `oc get <resource> --field-selector key=value` |

---

# Examples with sample output

> The output below is made up but realistic, so pod names, IPs and ages will differ in your cluster.

---

## 1. List resources: `oc get <resource>`

```bash
oc get pods
```
```
NAME                         READY   STATUS    RESTARTS   AGE
first-app-7d9f8c6b5-4xk2p    1/1     Running   0          2d
first-app-7d9f8c6b5-9tqzm    1/1     Running   1          2d
second-app-5c8b7f9d4-lm7rs   0/1     Pending   0          5m
```

```bash
oc get deployments
```
```
NAME         READY   UP-TO-DATE   AVAILABLE   AGE
first-app    2/2     2            2           2d
second-app   0/1     1            0           5m
```

```bash
oc get pods -o wide
```
```
NAME                        READY   STATUS    RESTARTS   AGE   IP            NODE
first-app-7d9f8c6b5-4xk2p   1/1     Running   0          2d    10.128.2.15   worker-0
first-app-7d9f8c6b5-9tqzm   1/1     Running   1          2d    10.131.0.22   worker-1
```

---

## 2. Full output in YAML: `oc get <resource> <name> -o yaml`

```bash
oc get pod first-app-7d9f8c6b5-4xk2p -o yaml
```
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: first-app-7d9f8c6b5-4xk2p
  namespace: my-project
  labels:
    deployment: first-app
    pod-template-hash: 7d9f8c6b5
spec:
  containers:
  - name: first-app
    image: quay.io/example/first-app:latest
    ports:
    - containerPort: 8080
      protocol: TCP
status:
  phase: Running
  podIP: 10.128.2.15
  hostIP: 192.168.10.21
...
```

---

## 3. Full output in JSON: `oc get <resource> <name> -o json`

```bash
oc get pod first-app-7d9f8c6b5-4xk2p -o json
```
```json
{
    "apiVersion": "v1",
    "kind": "Pod",
    "metadata": {
        "name": "first-app-7d9f8c6b5-4xk2p",
        "namespace": "my-project",
        "labels": {
            "deployment": "first-app",
            "pod-template-hash": "7d9f8c6b5"
        }
    },
    "status": {
        "phase": "Running",
        "podIP": "10.128.2.15"
    }
}
```

---

## 4. Readable details and events: `oc describe <resource> <name>`

```bash
oc describe pod first-app-7d9f8c6b5-4xk2p
```
```
Name:         first-app-7d9f8c6b5-4xk2p
Namespace:    my-project
Node:         worker-0/192.168.10.21
Labels:       deployment=first-app
              pod-template-hash=7d9f8c6b5
Status:       Running
IP:           10.128.2.15
Containers:
  first-app:
    Image:          quay.io/example/first-app:latest
    Port:           8080/TCP
    State:          Running
    Ready:          True
    Restart Count:  0
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Scheduled  2d    default-scheduler  Successfully assigned my-project/first-app-7d9f8c6b5-4xk2p to worker-0
  Normal  Pulled     2d    kubelet            Container image "quay.io/example/first-app:latest" already present
  Normal  Started    2d    kubelet            Started container first-app
```

```bash
oc describe deployment first-app
```
```
Name:                   first-app
Namespace:              my-project
Selector:               deployment=first-app
Replicas:               2 desired | 2 updated | 2 total | 2 available | 0 unavailable
StrategyType:           RollingUpdate
...
```

---

## 5. Find one attribute: `oc get ... -o yaml | grep <term>`

```bash
oc get pod first-app-7d9f8c6b5-4xk2p -o yaml | grep -i podip
```
```
  podIP: 10.128.2.15
  podIPs:
```

```bash
oc describe pod first-app-7d9f8c6b5-4xk2p | grep -i image
```
```
    Image:          quay.io/example/first-app:latest
    Image ID:       quay.io/example/first-app@sha256:3f1c...
```

---

## 6. Pick the columns: `oc get <resource> -o custom-columns=...`

```bash
oc get pods -o custom-columns=NAME:.metadata.name,LABELS:.metadata.labels
```
```
NAME                         LABELS
first-app-7d9f8c6b5-4xk2p    map[deployment:first-app pod-template-hash:7d9f8c6b5]
first-app-7d9f8c6b5-9tqzm    map[deployment:first-app pod-template-hash:7d9f8c6b5]
second-app-5c8b7f9d4-lm7rs   map[deployment:second-app pod-template-hash:5c8b7f9d4]
```

```bash
oc get pods -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,IP:.status.podIP,NODE:.spec.nodeName
```
```
NAME                         STATUS    IP            NODE
first-app-7d9f8c6b5-4xk2p    Running   10.128.2.15   worker-0
first-app-7d9f8c6b5-9tqzm    Running   10.131.0.22   worker-1
second-app-5c8b7f9d4-lm7rs   Pending   <none>        <none>
```

---

## 7. Format with a template: `oc get <resource> -o template --template=...`

```bash
oc get pods -o template --template='{{range .items}}{{.metadata.name}}{{"\n"}}{{end}}'
```
```
first-app-7d9f8c6b5-4xk2p
first-app-7d9f8c6b5-9tqzm
second-app-5c8b7f9d4-lm7rs
```

```bash
oc get pods -o template --template='{{range .items}}{{.metadata.name}} -> {{.status.phase}}{{"\n"}}{{end}}'
```
```
first-app-7d9f8c6b5-4xk2p -> Running
first-app-7d9f8c6b5-9tqzm -> Running
second-app-5c8b7f9d4-lm7rs -> Pending
```

---

## 8. Pull out fields with JSONPath: `oc get <resource> -o jsonpath='{...}'`

```bash
oc get pods -o jsonpath='{.items[*].metadata.name}'
```
```
first-app-7d9f8c6b5-4xk2p first-app-7d9f8c6b5-9tqzm second-app-5c8b7f9d4-lm7rs
```

```bash
oc get pod first-app-7d9f8c6b5-4xk2p -o jsonpath='{.status.podIP}'
```
```
10.128.2.15
```

```bash
oc get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.podIP}{"\n"}{end}'
```
```
first-app-7d9f8c6b5-4xk2p    10.128.2.15
first-app-7d9f8c6b5-9tqzm    10.131.0.22
second-app-5c8b7f9d4-lm7rs
```

```bash
oc get pod first-app-7d9f8c6b5-4xk2p -o jsonpath='{.spec.containers[0].image}'
```
```
quay.io/example/first-app:latest
```

---

## 9. Filter by label: `oc get <resource> -l key=value`

```bash
oc get pods -l deployment=first-app
```
```
NAME                        READY   STATUS    RESTARTS   AGE
first-app-7d9f8c6b5-4xk2p   1/1     Running   0          2d
first-app-7d9f8c6b5-9tqzm   1/1     Running   1          2d
```

```bash
oc get pods -l 'deployment!=first-app'
```
```
NAME                         READY   STATUS    RESTARTS   AGE
second-app-5c8b7f9d4-lm7rs   0/1     Pending   0          5m
```

```bash
oc get pods --show-labels
```
```
NAME                         READY   STATUS    RESTARTS   AGE   LABELS
first-app-7d9f8c6b5-4xk2p    1/1     Running   0          2d    deployment=first-app,pod-template-hash=7d9f8c6b5
second-app-5c8b7f9d4-lm7rs   0/1     Pending   0          5m    deployment=second-app,pod-template-hash=5c8b7f9d4
```

---

## 10. Filter by field: `oc get <resource> --field-selector key=value`

```bash
oc get pods --field-selector status.phase=Running
```
```
NAME                        READY   STATUS    RESTARTS   AGE
first-app-7d9f8c6b5-4xk2p   1/1     Running   0          2d
first-app-7d9f8c6b5-9tqzm   1/1     Running   1          2d
```

```bash
oc get pods --field-selector status.phase!=Running
```
```
NAME                         READY   STATUS    RESTARTS   AGE
second-app-5c8b7f9d4-lm7rs   0/1     Pending   0          5m
```

```bash
oc get pods --field-selector spec.nodeName=worker-0
```
```
NAME                        READY   STATUS    RESTARTS   AGE
first-app-7d9f8c6b5-4xk2p   1/1     Running   0          2d
```

---

### Tip: combine filters and formatting

```bash
oc get pods -l deployment=first-app --field-selector status.phase=Running \
  -o custom-columns=NAME:.metadata.name,IP:.status.podIP
```
```
NAME                        IP
first-app-7d9f8c6b5-4xk2p   10.128.2.15
first-app-7d9f8c6b5-9tqzm   10.131.0.22
```

# Importing, Exporting and Configuring Resources in OpenShift

## Summary

This lesson covers how to manage the lifecycle of Kubernetes resources with `oc`:

- **Import:** Use `oc apply -f` with a single YAML/JSON file or a whole directory. OpenShift creates the resources that don't exist yet and updates the ones that do.
- **Export:** Use `oc get <resource> <name> -o yaml > file.yaml` to save resource definitions for backup, to copy a project, or to share with others. For secrets and config maps, `oc extract` writes their data straight to files.
- **Configure:** Edit the exported YAML (for example the replicas, environment variables or ports) and run `oc apply` again. If the resource was created another way (such as with `oc new-app`), you get a one-time warning about a missing annotation, but the change is still applied.
- **Imperative vs. declarative:** `oc create`, `patch`, `replace`, `edit` and `delete` are *imperative*, meaning you tell OpenShift exactly what to do. `oc apply` is *declarative*, meaning you describe the desired state and OpenShift works out the changes. `oc apply --force` deletes and recreates the resource when an immutable field has to change, so use it with care. In general, prefer `oc apply` because it fits infrastructure-as-code practices.

---

## Command list

| # | Purpose | Command |
|---|---|---|
| 1 | Import (create/update) from a directory | `oc apply -f <directory>/` |
| 2 | Import from a single file | `oc apply -f <file>.yaml` |
| 3 | Export one resource to YAML | `oc get <resource> <name> -o yaml > <file>.yaml` |
| 4 | Export multiple resources | `oc get <res1>,<res2> <name> -o yaml > <file>.yaml` |
| 5 | Extract a secret or config map to files | `oc extract secret/<name> [--to=<dir>]` |
| 6 | Re-apply a modified configuration | `oc apply -f <file>.yaml` |
| 7 | Force an update (delete and recreate) | `oc apply -f <file>.yaml --force` |
| 8 | Create a resource (imperative) | `oc create -f <file>.yaml` |
| 9 | Patch specific fields | `oc patch <resource> <name> -p '<json>'` |
| 10 | Replace a resource completely | `oc replace -f <file>.yaml` |
| 11 | Edit a resource live in an editor | `oc edit <resource> <name>` |
| 12 | Delete a resource | `oc delete <resource> <name>` / `oc delete -f <file>.yaml` |
| 13 | Help | `oc -h` / `oc <command> -h` |

---

# Examples with sample output

> The output below is made up but realistic, so names and values will differ in your cluster.

---

## 1. Import from a directory: `oc apply -f <directory>/`

```bash
ls manifests/
```
```
configmap.yaml  deployment.yaml  service.yaml
```

```bash
oc apply -f manifests/
```
```
configmap/app-config created
deployment.apps/web-app created
service/web-app created
```

Running it again with no changes:
```bash
oc apply -f manifests/
```
```
configmap/app-config unchanged
deployment.apps/web-app unchanged
service/web-app unchanged
```

---

## 2. Import from a single file: `oc apply -f <file>.yaml`

```bash
oc apply -f manifests/service.yaml
```
```
service/web-app created
```

---

## 3. Export one resource to YAML: `oc get ... -o yaml > file`

```bash
oc get deployment first-app -o yaml > my-deployment.yaml
```
*(no output: the definition is written to the file)*

```bash
head -n 15 my-deployment.yaml
```
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  annotations:
    deployment.kubernetes.io/revision: "2"
    openshift.io/generated-by: OpenShiftNewApp
  labels:
    app: first-app
  name: first-app
  namespace: my-project
spec:
  replicas: 1
  selector:
    matchLabels:
      deployment: first-app
...
```

> **Tip:** The exported file also contains cluster-specific fields such as `status`, `uid`, `resourceVersion`, `creationTimestamp` and `managedFields`. Remove them before you reuse the file in another project or cluster.

---

## 4. Export multiple resources: `oc get <res1>,<res2> ...`

```bash
oc get deployment,service first-app -o yaml > first-app-all.yaml
```

```bash
grep '^  kind:' first-app-all.yaml
```
```
  kind: Deployment
  kind: Service
```

Export several resource types for a whole app by label:
```bash
oc get deployment,service,route,configmap -l app=first-app -o yaml > first-app-backup.yaml
```

Export other resource types the same way:
```bash
oc get service first-app -o yaml > my-service.yaml
oc get configmap app-config -o yaml > my-configmap.yaml
oc get secret db-credentials -o yaml > my-secret.yaml
```

---

## 5. Extract a secret or config map: `oc extract`

First list the secrets and choose one:
```bash
oc get secrets
```
```
NAME                       TYPE                                  DATA   AGE
builder-dockercfg-x7k2p    kubernetes.io/dockercfg               1      2d
db-credentials             Opaque                                2      1d
default-dockercfg-8mzqv    kubernetes.io/dockercfg               1      2d
```

Extract it to the current directory (one file per key):
```bash
oc extract secret/db-credentials
```
```
username
password
```

```bash
cat username
```
```
dbadmin
```

Extract to another directory:
```bash
oc extract secret/db-credentials --to=/tmp/db-creds
```
```
/tmp/db-creds/username
/tmp/db-creds/password
```

Overwrite files that already exist:
```bash
oc extract secret/db-credentials --to=/tmp/db-creds --confirm
```

Extract a config map:
```bash
oc extract configmap/app-config --to=/tmp/app-config
```
```
/tmp/app-config/app.properties
```

> The transcript says "oak extract" and "Oak get secrets". These are `oc extract` and `oc get secrets`.

---

## 6. Re-apply a modified configuration: `oc apply -f`

Edit the exported file, for example to change the number of replicas:
```yaml
spec:
  replicas: 2   # was 1
```

Apply it:
```bash
oc apply -f my-deployment.yaml
```
```
Warning: resource deployments/first-app is missing the kubectl.kubernetes.io/last-applied-configuration annotation which is required by oc apply. oc apply should only be used on resources created declaratively by either oc create --save-config or oc apply. The missing annotation will be patched automatically.
deployment.apps/first-app configured
```

> This warning appears because `first-app` was created with `oc new-app`, not with `oc apply`. It only appears the first time, and the change is still applied.

Check the result:
```bash
oc get pods
```
```
NAME                        READY   STATUS    RESTARTS   AGE
first-app-7d9f8c6b5-4xk2p   1/1     Running   0          2d
first-app-7d9f8c6b5-r8vnc   1/1     Running   0          10s
```

---

## 7. Force an update: `oc apply --force`

Trying to change an immutable field (for example the deployment's `selector`):
```bash
oc apply -f my-deployment.yaml
```
```
The Deployment "first-app" is invalid: spec.selector: Invalid value: v1.LabelSelector{...}: field is immutable
```

Force it (OpenShift deletes and recreates the resource):
```bash
oc apply -f my-deployment.yaml --force
```
```
deployment.apps/first-app configured
```

> ⚠️ This can cause downtime because the resource is deleted and recreated. Use it with care.

---

## 8. Create a resource (imperative): `oc create`

From a file:
```bash
oc create -f manifests/configmap.yaml
```
```
configmap/app-config created
```

Running it again fails, because `create` doesn't update existing resources:
```bash
oc create -f manifests/configmap.yaml
```
```
Error from server (AlreadyExists): error when creating "manifests/configmap.yaml": configmaps "app-config" already exists
```

Directly from the command line:
```bash
oc create configmap app-settings --from-literal=LOG_LEVEL=debug
```
```
configmap/app-settings created
```

```bash
oc create deployment nginx --image=nginxinc/nginx-unprivileged
```
```
deployment.apps/nginx created
```

Save the configuration so that `oc apply` can be used later without the warning:
```bash
oc create -f manifests/deployment.yaml --save-config
```

---

## 9. Patch specific fields: `oc patch`

```bash
oc patch deployment first-app -p '{"spec":{"replicas":3}}'
```
```
deployment.apps/first-app patched
```

Patch a config map value:
```bash
oc patch configmap app-config -p '{"data":{"LOG_LEVEL":"info"}}'
```
```
configmap/app-config patched
```

---

## 10. Replace a resource completely: `oc replace`

```bash
oc replace -f my-deployment.yaml
```
```
deployment.apps/first-app replaced
```

If the resource doesn't exist:
```bash
oc replace -f new-service.yaml
```
```
Error from server (NotFound): error when replacing "new-service.yaml": services "new-service" not found
```

Delete and recreate:
```bash
oc replace -f my-deployment.yaml --force
```
```
deployment.apps "first-app" deleted
deployment.apps/first-app replaced
```

---

## 11. Edit a resource live: `oc edit`

```bash
oc edit deployment first-app
```
*(opens the resource YAML in your default editor, such as vi; save and close to apply)*
```
deployment.apps/first-app edited
```

Use another editor:
```bash
OC_EDITOR=nano oc edit deployment first-app
```

---

## 12. Delete a resource: `oc delete`

By name:
```bash
oc delete deployment nginx
```
```
deployment.apps "nginx" deleted
```

Using the same file(s) you applied:
```bash
oc delete -f manifests/
```
```
configmap "app-config" deleted
deployment.apps "web-app" deleted
service "web-app" deleted
```

By label:
```bash
oc delete all -l app=first-app
```
```
pod "first-app-7d9f8c6b5-4xk2p" deleted
service "first-app" deleted
deployment.apps "first-app" deleted
imagestream.image.openshift.io "first-app" deleted
```

---

## 13. Help: `oc -h`

```bash
oc apply -h
```
```
Apply a configuration to a resource by file name or stdin. The resource name must be specified. This resource will be
created if it doesn't exist yet. To use 'apply', always create the resource initially with either 'apply' or 'create
--save-config'.

Examples:
  # Apply the configuration in pod.json to a pod
  oc apply -f ./pod.json
...
Options:
    --dry-run='none':
    --force=false:
    -f, --filename=[]:
...
```

---

### Imperative vs. declarative at a glance

| | Imperative (`create`, `patch`, `replace`, `edit`, `delete`) | Declarative (`apply`) |
|---|---|---|
| You describe | *What to do* | *The desired end state* |
| Resource exists already | `create` fails | Updated with only the differences |
| Resource doesn't exist | `replace`/`patch` fail | Created |
| Best for | Quick one-off changes | Version-controlled config (infrastructure as code) |

### Exam tip

Add `--dry-run=client -o yaml` to an imperative `create` command to generate a YAML file quickly without creating anything:
```bash
oc create deployment web --image=nginxinc/nginx-unprivileged --dry-run=client -o yaml > web.yaml
```
# Locating and Examining Container Images in OpenShift

## Summary

This lesson covers how to find and inspect the container images that run your pods:

- **Images and image streams:** Every pod runs from a container image. Kubernetes has no built-in image management and depends on an image registry. OpenShift adds **image streams**, which are named pointers (tags) to images. Deployments can reference an image stream instead of a raw image address.
- **Registries:** Images are stored in the internal OpenShift registry or in an external one such as Quay.io, registry.redhat.io or Docker Hub.
- **The `openshift` project:** During installation, OpenShift creates a set of Red Hat image streams in the global `openshift` project. All users can view this project.
- **Inspecting:**
  - `oc get imagestreams -n openshift` lists the available image streams.
  - `oc describe imagestream` shows the tags, the source registry and the image ID for each tag.
  - `oc get image` and `oc describe image` show the image metadata, such as size, creation date, exposed ports and environment variables.
  - `oc image extract` downloads the image's file system to a local directory so you can explore it.

---

## Command list

| # | Purpose | Command |
|---|---|---|
| 1 | List image streams in the `openshift` project | `oc get imagestreams -n openshift` |
| 2 | Show details of an image stream | `oc describe imagestream <name> -n openshift` |
| 3 | List or show image stream tags | `oc get istag -n openshift` / `oc describe istag <name>:<tag> -n openshift` |
| 4 | Show an image object | `oc get image <sha256:...>` |
| 5 | Show detailed image metadata | `oc describe image <sha256:...>` |
| 6 | Show image info from a registry | `oc image info <registry>/<image>:<tag>` |
| 7 | Extract an image's file system locally | `oc image extract <registry>/<image>:<tag> --path /:<local-dir> --confirm` |
| 8 | Find which image a pod is running | `oc get pod <name> -o jsonpath='{.spec.containers[*].image}'` |

---

# Examples with sample output

> The output below is made up but realistic, so names, tags, digests and sizes will differ in your cluster.

---

## 1. List image streams: `oc get imagestreams -n openshift`

```bash
oc get imagestreams -n openshift
```
```
NAME                 IMAGE REPOSITORY                                                         TAGS                         UPDATED
dotnet               image-registry.openshift-image-registry.svc:5000/openshift/dotnet        8.0-ubi8,6.0-ubi8,latest     2 weeks ago
golang               image-registry.openshift-image-registry.svc:5000/openshift/golang        1.20-ubi8,1.18-ubi8,latest   2 weeks ago
httpd                image-registry.openshift-image-registry.svc:5000/openshift/httpd         2.4-ubi9,2.4-ubi8,latest     2 weeks ago
mysql                image-registry.openshift-image-registry.svc:5000/openshift/mysql         8.0-el8,8.0-el9,latest       2 weeks ago
nginx                image-registry.openshift-image-registry.svc:5000/openshift/nginx         1.22-ubi9,1.20-ubi8,latest   2 weeks ago
nodejs               image-registry.openshift-image-registry.svc:5000/openshift/nodejs        20-ubi9,18-ubi8,latest       2 weeks ago
python               image-registry.openshift-image-registry.svc:5000/openshift/python        3.11-ubi9,3.9-ubi8,latest    2 weeks ago
...
```

The short name works too:
```bash
oc get is -n openshift
```

Image streams in your own project:
```bash
oc get is
```
```
NAME        IMAGE REPOSITORY                                                          TAGS     UPDATED
first-app   image-registry.openshift-image-registry.svc:5000/my-project/first-app     latest   2 days ago
```

> The transcript says "OC get image streams". The command is `oc get imagestreams` (written as one word), or `oc get is` for short.

---

## 2. Show details of an image stream: `oc describe imagestream`

```bash
oc describe imagestream nginx -n openshift
```
```
Name:                   nginx
Namespace:              openshift
Created:                30 days ago
Labels:                 samples.operator.openshift.io/managed=true
Annotations:            openshift.io/display-name=Nginx HTTP server and a reverse proxy
                        openshift.io/image.dockerRepositoryCheck=2026-11-20T10:12:44Z
                        samples.operator.openshift.io/version=4.16.0
Image Repository:       image-registry.openshift-image-registry.svc:5000/openshift/nginx
Image Lookup:           local=false
Unique Images:          5
Tags:                   5

1.22-ubi9 (latest)
  tagged from registry.access.redhat.com/ubi9/nginx-122:latest

  Build and serve static content via Nginx HTTP server and a reverse proxy.
  Tags: builder, nginx

  * registry.access.redhat.com/ubi9/nginx-122@sha256:4f6c3a8e1b2d...
      2 weeks ago

1.20-ubi8
  tagged from registry.access.redhat.com/ubi8/nginx-120:latest

  * registry.access.redhat.com/ubi8/nginx-120@sha256:9a1b7e2c5d3f...
      2 weeks ago
...
```

What to look for:
- **Labels and Annotations:** metadata about the image stream
- **Unique Images and Tags:** how many images the stream points to
- **tagged from:** the source registry of each tag
- **`@sha256:...`:** the image ID (digest), which you can use in the next steps

---

## 3. Image stream tags: `oc get istag` / `oc describe istag`

```bash
oc get istag -n openshift | grep nginx
```
```
nginx:1.20-ubi8   image-registry.openshift-image-registry.svc:5000/openshift/nginx@sha256:9a1b7e2c5d3f...   2 weeks ago
nginx:1.22-ubi9   image-registry.openshift-image-registry.svc:5000/openshift/nginx@sha256:4f6c3a8e1b2d...   2 weeks ago
nginx:latest      image-registry.openshift-image-registry.svc:5000/openshift/nginx@sha256:4f6c3a8e1b2d...   2 weeks ago
```

```bash
oc describe istag nginx:1.22-ubi9 -n openshift
```
```
Image Name:     sha256:4f6c3a8e1b2d...
Docker Image:   registry.access.redhat.com/ubi9/nginx-122@sha256:4f6c3a8e1b2d...
Name:           sha256:4f6c3a8e1b2d...
Created:        2 weeks ago
Image Size:     118.4MB in 3 layers
Image Created:  3 weeks ago
Author:         <none>
Arch:           amd64
Command:        /bin/sh -c $STI_SCRIPTS_PATH/usage
Working Dir:    /opt/app-root/src
User:           1001
Exposes Ports:  8080/tcp, 8443/tcp
Environment:    NGINX_VERSION=1.22
                NGINX_CONF_PATH=/etc/nginx/nginx.conf
                ...
```

> `oc describe istag` is the quickest way to see an image's metadata, and it doesn't need cluster-admin rights.

---

## 4. Show an image object: `oc get image`

```bash
oc get image sha256:4f6c3a8e1b2d...
```
```
NAME                       IMAGE REFERENCE
sha256:4f6c3a8e1b2d...     registry.access.redhat.com/ubi9/nginx-122@sha256:4f6c3a8e1b2d...
```

> `image` objects are cluster-scoped, so you usually need cluster-admin rights to read them.

---

## 5. Detailed image metadata: `oc describe image`

```bash
oc describe image sha256:4f6c3a8e1b2d...
```
```
Docker Image:   registry.access.redhat.com/ubi9/nginx-122@sha256:4f6c3a8e1b2d...
Name:           sha256:4f6c3a8e1b2d...
Created:        2 weeks ago
Annotations:    image.openshift.io/dockerLayersOrder=ascending
Image Size:     118.4MB in 3 layers
Layers:         39.3MB  sha256:a1b2c3...
                71.8MB  sha256:d4e5f6...
                7.3MB   sha256:0718f9...
Image Created:  3 weeks ago
Author:         <none>
Arch:           amd64
Command:        /bin/sh -c $STI_SCRIPTS_PATH/usage
Working Dir:    /opt/app-root/src
User:           1001
Exposes Ports:  8080/tcp, 8443/tcp
Docker Labels:  io.k8s.description=Nginx is a web server and a reverse proxy server...
                io.openshift.s2i.scripts-url=image:///usr/libexec/s2i
                name=ubi9/nginx-122
                version=1
Environment:    PATH=/opt/app-root/src/bin:/opt/app-root/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
                NGINX_VERSION=1.22
                NGINX_CONF_PATH=/etc/nginx/nginx.conf
                NGINX_APP_ROOT=/opt/app-root
                ...
```

Key fields: **Docker Image** (ID/digest), **Image Size**, **Image Created**, **Exposes Ports**, **User**, **Environment** and **Docker Labels**.

---

## 6. Image info from a registry: `oc image info`

```bash
oc image info registry.access.redhat.com/ubi9/nginx-122:latest
```
```
Name:          registry.access.redhat.com/ubi9/nginx-122:latest
Digest:        sha256:4f6c3a8e1b2d...
Media Type:    application/vnd.docker.distribution.manifest.v2+json
Created:       3w ago
Image Size:    118.4MB in 3 layers
OS:            linux
Arch:          amd64
Entrypoint:    container-entrypoint
Command:       /bin/sh -c $STI_SCRIPTS_PATH/usage
Working Dir:   /opt/app-root/src
User:          1001
Exposes Ports: 8080/tcp, 8443/tcp
Environment:   NGINX_VERSION=1.22
               ...
```

For multi-architecture images, choose a platform:
```bash
oc image info registry.access.redhat.com/ubi9/nginx-122:latest --filter-by-os=linux/amd64
```

---

## 7. Extract an image's file system: `oc image extract`

```bash
mkdir -p /tmp/nginx-image
oc image extract registry.access.redhat.com/ubi9/nginx-122:latest \
  --path /:/tmp/nginx-image --confirm
```
*(no output on success)*

Explore the extracted file system:
```bash
ls /tmp/nginx-image
```
```
bin  boot  dev  etc  home  lib  lib64  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
```

```bash
cat /tmp/nginx-image/etc/nginx/nginx.conf | head -n 10
```
```
# For more information on configuration, see:
#   * Official English Documentation: http://nginx.org/en/docs/

worker_processes auto;
error_log /dev/stderr;
pid /run/nginx.pid;
...
```

Extract only one directory:
```bash
oc image extract registry.access.redhat.com/ubi9/nginx-122:latest \
  --path /etc/nginx/:/tmp/nginx-conf --confirm
```

Extract from a registry that needs a sign-in (such as registry.redhat.io), using a pull secret:
```bash
oc extract secret/pull-secret -n openshift-config --to=/tmp --confirm
oc image extract registry.redhat.io/ubi9/nginx-122:latest \
  --path /:/tmp/nginx-image --confirm -a /tmp/.dockerconfigjson
```

> - `--path <image-path>:<local-dir>` sets what to extract and where to put it.
> - `--confirm` is needed when the target directory is not empty.
> - Add `--filter-by-os=linux/amd64` for multi-architecture images.

---

## 8. Find which image a pod is running

```bash
oc get pod first-app-7d9f8c6b5-4xk2p -o jsonpath='{.spec.containers[*].image}'
```
```
image-registry.openshift-image-registry.svc:5000/my-project/first-app@sha256:7c3e9a1f...
```

For all pods in the project:
```bash
oc get pods -o custom-columns=POD:.metadata.name,IMAGE:.spec.containers[*].image
```
```
POD                         IMAGE
first-app-7d9f8c6b5-4xk2p   image-registry.openshift-image-registry.svc:5000/my-project/first-app@sha256:7c3e9a1f...
nginx-6b8d9f7c4-p2xqs       nginxinc/nginx-unprivileged
```

---

### Exam tip

To trace where an image comes from, follow this chain: **pod → `.spec.containers[].image` → image stream tag (`oc describe istag`) → source registry and digest.** For a quick look at an image's metadata, `oc describe istag <stream>:<tag>` is often enough, and it doesn't need cluster-admin rights.

# Creating and Deleting Projects in OpenShift

## Summary

This lesson covers how to manage projects, the basic unit for organizing and isolating resources in OpenShift:

- **Project = namespace:** A project is a Kubernetes namespace with extra annotations and metadata. The two terms are used interchangeably.
- **Purpose:** Each project holds its own resources (deployments, services, pods) and is the boundary for **access control** and **resource allocation** (quotas).
- **CLI workflow:**
  1. Log in as `developer`.
  2. Create a project with `oc new-project`. It becomes your current project automatically.
  3. Deploy an app with `oc new-app`.
  4. Inspect it with `oc get pods`, `oc get all` and `oc describe project`.
  5. Delete it with `oc delete project`.
- **Web console:** You can also create a project from the project list (**Create Project**) and delete it with **Actions → Delete Project**, typing the project name to confirm.
- ⚠️ **Deleting a project deletes everything in it**, so be careful.

---

## Command list

| # | Purpose | Command |
|---|---|---|
| 1 | Log in as a user | `oc login -u <user> -p <password> <api-url>` |
| 2 | Create a new project | `oc new-project <name> [--display-name=...] [--description=...]` |
| 3 | Show the current project | `oc project` |
| 4 | List all projects you can access | `oc projects` / `oc get projects` |
| 5 | Switch to another project | `oc project <name>` |
| 6 | Deploy an application | `oc new-app --image=<image> --name=<name>` |
| 7 | Check pod status | `oc get pods` |
| 8 | Overview of all resources in the project | `oc get all` |
| 9 | Describe the project | `oc describe project <name>` |
| 10 | Delete the project | `oc delete project <name>` |

---

# Examples with sample output

> The output below is made up but realistic, so names, URLs, IPs and ages will differ in your cluster.

---

## 1. Log in as a user: `oc login`

```bash
oc login -u developer -p developer https://api.crc.testing:6443
```
```
Login successful.

You don't have any projects. You can try to create a new project, by running

    oc new-project <projectname>
```

---

## 2. Create a new project: `oc new-project`

```bash
oc new-project my-demo-project
```
```
Now using project "my-demo-project" on server "https://api.crc.testing:6443".

You can add applications to this project with the 'new-app' command. For example, try:

    oc new-app rails-postgresql-example

to build a new example application in Ruby. Or use kubectl to deploy a simple Kubernetes application:

    kubectl create deployment hello-node --image=registry.k8s.io/e2e-test-images/agnhost:2.43 -- /agnhost serve-hostname
```

With a display name and a description:
```bash
oc new-project my-demo-project \
  --display-name="My Demo Project" \
  --description="Demo project for the EX280 course"
```

> Project names must be lowercase and can only contain letters, numbers and hyphens. So "My Demo Project" becomes `my-demo-project`, and the readable name goes in `--display-name`.

Trying to use a name that's already taken:
```bash
oc new-project my-demo-project
```
```
Error from server (AlreadyExists): project.project.openshift.io "my-demo-project" already exists
```

---

## 3. Show the current project: `oc project`

```bash
oc project
```
```
Using project "my-demo-project" on server "https://api.crc.testing:6443".
```

Print only the name:
```bash
oc project -q
```
```
my-demo-project
```

---

## 4. List all projects: `oc projects` / `oc get projects`

```bash
oc projects
```
```
You have one project on this server: "my-demo-project".

Using project "my-demo-project" on server "https://api.crc.testing:6443".
```

```bash
oc get projects
```
```
NAME              DISPLAY NAME      STATUS
my-demo-project   My Demo Project   Active
```

---

## 5. Switch to another project: `oc project <name>`

```bash
oc project default
```
```
Now using project "default" on server "https://api.crc.testing:6443".
```

---

## 6. Deploy an application: `oc new-app`

```bash
oc new-app --image=docker.io/openshift/hello-openshift --name=myapp
```
```
--> Found container image 7af3297 (7 years old) from docker.io for "docker.io/openshift/hello-openshift"

    * An image stream tag will be created as "myapp:latest" that will track this image

--> Creating resources ...
    imagestream.image.openshift.io "myapp" created
    deployment.apps "myapp" created
    service "myapp" created
--> Success
    Application is not exposed. You can expose services to the outside world by executing one or more of the commands below:
     'oc expose service/myapp'
    Run 'oc status' to view your app.
```

---

## 7. Check pod status: `oc get pods`

Right after deploying:
```bash
oc get pods
```
```
NAME                     READY   STATUS              RESTARTS   AGE
myapp-6d4b8c9f7d-x2vkq   0/1     ContainerCreating   0          5s
```

A little later:
```bash
oc get pods
```
```
NAME                     READY   STATUS    RESTARTS   AGE
myapp-6d4b8c9f7d-x2vkq   1/1     Running   0          40s
```

Watch the pods until they are running (press Ctrl+C to stop):
```bash
oc get pods -w
```

---

## 8. Overview of all resources: `oc get all`

```bash
oc get all
```
```
NAME                         READY   STATUS    RESTARTS   AGE
pod/myapp-6d4b8c9f7d-x2vkq   1/1     Running   0          2m

NAME            TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)             AGE
service/myapp   ClusterIP   10.217.4.183   <none>        8080/TCP,8888/TCP   2m

NAME                    READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/myapp   1/1     1            1           2m

NAME                               DESIRED   CURRENT   READY   AGE
replicaset.apps/myapp-6d4b8c9f7d   1         1         1       2m

NAME                                   IMAGE REPOSITORY                                                     TAGS     UPDATED
imagestream.image.openshift.io/myapp   default-route-openshift-image-registry.apps-crc.testing/my-demo-project/myapp   latest   2 minutes ago
```

> `oc get all` doesn't really show *all* resource types. For example, config maps, secrets, routes (in some versions) and PVCs are missing. To include them, list them yourself:
> ```bash
> oc get all,configmaps,secrets,pvc,routes
> ```

---

## 9. Describe the project: `oc describe project`

```bash
oc describe project my-demo-project
```
```
Name:           my-demo-project
Created:        5 minutes ago
Labels:         kubernetes.io/metadata.name=my-demo-project
                pod-security.kubernetes.io/audit=restricted
                pod-security.kubernetes.io/warn=restricted
Annotations:    openshift.io/description=Demo project for the EX280 course
                openshift.io/display-name=My Demo Project
                openshift.io/requester=developer
                openshift.io/sa.scc.mcs=s0:c26,c15
                openshift.io/sa.scc.supplemental-groups=1000680000/10000
                openshift.io/sa.scc.uid-range=1000680000/10000
Display Name:   My Demo Project
Description:    Demo project for the EX280 course
Status:         Active
Node Selector:  <none>
Quota:          <none>
Resource limits: <none>
```

What to look for:
- **openshift.io/requester:** who created the project
- **sa.scc.uid-range:** the range of user IDs that pods in this project run as
- **Quota and Resource limits:** any resource restrictions on the project

---

## 10. Delete the project: `oc delete project`

```bash
oc delete project my-demo-project
```
```
project.project.openshift.io "my-demo-project" deleted
```

Deletion runs in the background, so the project may show as `Terminating` for a short while:
```bash
oc get projects
```
```
NAME              DISPLAY NAME      STATUS
my-demo-project   My Demo Project   Terminating
```

Check that it's gone:
```bash
oc projects
```
```
You are not a member of any projects. You can request a project to be created with the 'new-project' command.
```

> The message "not a member of any projects" appears because you are logged in as `developer`, who only sees their own projects. As `kubeadmin`, you would see all the projects in the cluster. (The transcript says "cube admin", which means `kubeadmin`.)

---

## Web console (no commands)

**Create a project**
1. Log in to the web console as `developer`.
2. Open the **Project** drop-down (or **Home → Projects**) and click **Create Project**.
3. Enter a **Name** (for example `my-demo-project`) and, if you like, a **Display name** and **Description**.
4. Click **Create**.

**Delete a project**
1. Open the project (**Home → Projects → my-demo-project**).
2. Click **Actions → Delete Project**.
3. Type the project name to confirm, then click **Delete**.

---

### Exam tip

`oc new-project` switches you to the new project straight away. Before you run any other command, check where you are with `oc project`, or add `-n <project>` to the command, so you don't create resources in the wrong namespace.

# Examining Resources and Cluster Status in OpenShift

## Summary

This lesson covers how to check the resources in your cluster and its overall health:

- **Examine resources:** Use `oc get` and `oc describe` for any resource type (deployments, services, routes and so on).
  - Add `-n <namespace>` to look in another namespace.
  - Add `--all-namespaces` (`-A`) to look across the whole cluster.
- **Cluster status:**
  - `oc status` gives an overview of the current project.
  - `oc get nodes` shows each node's status, roles, age and version.
  - `oc get componentstatuses` shows the health of control plane components (scheduler, etcd, controller manager).
- **`oc adm`, the admin "Swiss Army knife":**
  - `oc adm top nodes` shows CPU and memory per node, and can be sorted with `--sort-by=cpu`.
  - `oc adm top pods` shows usage per pod, filtered by namespace or label.
  - These need the monitoring stack, which is **not installed on OpenShift Local**.
- **Web console dashboard (Home → Overview, as kubeadmin):**
  - **Details:** cluster ID, provider and version
  - **Inventory:** nodes, pods, storage classes and PVCs
  - **Status:** control plane and operators, including degraded ones
  - **Utilization:** usage over time, linked to Prometheus
  - **Activity:** recent events and alerts. You can pause the feed.

---

## Command list

| # | Purpose | Command |
|---|---|---|
| 1 | Log in as cluster admin | `oc login -u kubeadmin -p <password> <api-url>` |
| 2 | List resources in the current namespace | `oc get deployments` |
| 3 | List resources in another namespace | `oc get pods -n <namespace>` |
| 4 | List resources in all namespaces | `oc get pods --all-namespaces` / `oc get pods -A` |
| 5 | Describe a resource | `oc describe <resource> <name>` |
| 6 | Overview of the current project | `oc status` |
| 7 | List cluster nodes | `oc get nodes` |
| 8 | Health of control plane components | `oc get componentstatuses` |
| 9 | Node CPU and memory usage | `oc adm top nodes` |
| 10 | Node usage sorted by CPU | `oc adm top nodes --sort-by=cpu` |
| 11 | Pod usage in all namespaces | `oc adm top pods -A` |
| 12 | Pod usage in one namespace or by label | `oc adm top pods -n <namespace>` / `oc adm top pods -l <key>=<value>` |

---

# Examples with sample output

> The output below is made up but realistic, so names, versions and numbers will differ in your cluster.

---

## 1. Log in as cluster admin: `oc login -u kubeadmin`

```bash
oc login -u kubeadmin -p <password> https://api.crc.testing:6443
```
```
Login successful.

You have access to 67 projects, the list has been suppressed. You can list all projects with 'oc projects'

Using project "default".
```

```bash
oc whoami
```
```
kube:admin
```

> The transcript says "cube admin", which means the `kubeadmin` user. On OpenShift Local, you can see its password with `crc console --credentials`.

---

## 2. List resources in the current namespace: `oc get deployments`

```bash
oc get deployments
```
```
No resources found in default namespace.
```

In a project with an app:
```bash
oc get deployments -n my-project
```
```
NAME        READY   UP-TO-DATE   AVAILABLE   AGE
first-app   2/2     2            2           3d
```

Other resource types work the same way:
```bash
oc get services
oc get routes
```

---

## 3. List resources in another namespace: `oc get pods -n <namespace>`

```bash
oc get pods -n openshift-apiserver
```
```
NAME                         READY   STATUS    RESTARTS   AGE
apiserver-6f9b7c8d4c-hx7lm   2/2     Running   0          12d
```

---

## 4. List resources in all namespaces: `oc get pods -A`

```bash
oc get pods --all-namespaces
```
```
NAMESPACE                                  NAME                                        READY   STATUS      RESTARTS   AGE
openshift-apiserver                        apiserver-6f9b7c8d4c-hx7lm                  2/2     Running     0          12d
openshift-authentication                   oauth-openshift-5c7d8b9f6-q2wzr             1/1     Running     0          12d
openshift-console                          console-7b9d6f8c5-k4mnp                     1/1     Running     0          12d
openshift-dns                              dns-default-t8xvb                           2/2     Running     0          12d
openshift-etcd                             etcd-crc                                    4/4     Running     0          12d
openshift-image-registry                   image-registry-6c8f9d7b5-r2plk              1/1     Running     0          12d
openshift-ingress                          router-default-5f8c9d7b6-z9wqs              1/1     Running     0          12d
openshift-kube-apiserver                   kube-apiserver-crc                          5/5     Running     0          12d
...
```

The short form is `-A`. You can combine it with a filter, for example to find pods that are not running:
```bash
oc get pods -A --field-selector status.phase!=Running
```
```
NAMESPACE                  NAME                                  READY   STATUS      RESTARTS   AGE
openshift-kube-apiserver   installer-9-crc                       0/1     Completed   0          12d
openshift-etcd             revision-pruner-6-crc                 0/1     Completed   0          12d
```

---

## 5. Describe a resource: `oc describe`

```bash
oc describe pod apiserver-6f9b7c8d4c-hx7lm -n openshift-apiserver
```
```
Name:                 apiserver-6f9b7c8d4c-hx7lm
Namespace:            openshift-apiserver
Priority Class Name:  system-node-critical
Node:                 crc/192.168.126.11
Status:               Running
IP:                   10.217.0.41
Containers:
  openshift-apiserver:
    Image:          quay.io/openshift-release-dev/ocp-v4.0-art-dev@sha256:...
    State:          Running
    Ready:          True
    Restart Count:  0
...
Events:               <none>
```

---

## 6. Overview of the current project: `oc status`

```bash
oc status -n my-project
```
```
In project my-project on server https://api.crc.testing:6443

svc/first-app - 10.217.4.120:8080
  deployment/first-app deploys istag/first-app:latest
    deployment #2 running for 3 days - 2 pods

1 info identified, use 'oc status --suggest' to see details.
```

Show suggestions and warnings:
```bash
oc status --suggest
```
```
...
Info:
  * deployment/first-app has no liveness probe to verify pods are still running.
    try: oc set probe deployment/first-app --liveness ...
```

---

## 7. List cluster nodes: `oc get nodes`

```bash
oc get nodes
```
```
NAME   STATUS   ROLES                         AGE   VERSION
crc    Ready    control-plane,master,worker   45d   v1.29.5+29c95f3
```

On a full cluster:
```
NAME       STATUS   ROLES                  AGE   VERSION
master-0   Ready    control-plane,master   90d   v1.29.5+29c95f3
master-1   Ready    control-plane,master   90d   v1.29.5+29c95f3
master-2   Ready    control-plane,master   90d   v1.29.5+29c95f3
worker-0   Ready    worker                 90d   v1.29.5+29c95f3
worker-1   Ready    worker                 90d   v1.29.5+29c95f3
```

With more detail (IP addresses, OS, container runtime):
```bash
oc get nodes -o wide
```
```
NAME   STATUS   ROLES                         AGE   VERSION           INTERNAL-IP      EXTERNAL-IP   OS-IMAGE                                                KERNEL-VERSION                 CONTAINER-RUNTIME
crc    Ready    control-plane,master,worker   45d   v1.29.5+29c95f3   192.168.126.11   <none>        Red Hat Enterprise Linux CoreOS 416.94.202406172220-0   5.14.0-427.22.1.el9_4.x86_64   cri-o://1.29.5-5.rhaos4.16.git7032128.el9
```

```bash
oc describe node crc
```
*(shows capacity, allocatable resources, conditions such as MemoryPressure and DiskPressure, and the pods running on the node)*

---

## 8. Health of control plane components: `oc get componentstatuses`

```bash
oc get componentstatuses
```
```
Warning: v1 ComponentStatus is deprecated in v1.19+
NAME                 STATUS    MESSAGE   ERROR
controller-manager   Healthy   ok
scheduler            Healthy   ok
etcd-0               Healthy   ok
```

The short form is `oc get cs`.

> ⚠️ `componentstatuses` is **deprecated** and may not give reliable results on OpenShift 4. The OpenShift way to check control plane health is through the **cluster operators**:
> ```bash
> oc get clusteroperators
> ```
> ```
> NAME                     VERSION   AVAILABLE   PROGRESSING   DEGRADED   SINCE
> authentication           4.16.0    True        False         False      12d
> console                  4.16.0    True        False         False      12d
> etcd                     4.16.0    True        False         False      45d
> kube-apiserver           4.16.0    True        False         False      45d
> kube-controller-manager  4.16.0    True        False         False      45d
> kube-scheduler           4.16.0    True        False         False      45d
> ...
> ```
> ```bash
> oc get clusterversion
> ```
> ```
> NAME      VERSION   AVAILABLE   PROGRESSING   SINCE   STATUS
> version   4.16.0    True        False         45d     Cluster version is 4.16.0
> ```

---

## 9. Node CPU and memory usage: `oc adm top nodes`

```bash
oc adm top nodes
```
```
NAME       CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
master-0   812m         23%    9876Mi          65%
worker-0   1204m        34%    7123Mi          47%
worker-1   976m         27%    6542Mi          43%
```

On OpenShift Local, where monitoring is not installed:
```
error: metrics not available yet
```

---

## 10. Node usage sorted by CPU: `oc adm top nodes --sort-by=cpu`

```bash
oc adm top nodes --sort-by=cpu
```
```
NAME       CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
worker-0   1204m        34%    7123Mi          47%
worker-1   976m         27%    6542Mi          43%
master-0   812m         23%    9876Mi          65%
```

Sort by memory:
```bash
oc adm top nodes --sort-by=memory
```

---

## 11. Pod usage in all namespaces: `oc adm top pods -A`

```bash
oc adm top pods -A
```
```
NAMESPACE                  NAME                                CPU(cores)   MEMORY(bytes)
openshift-apiserver        apiserver-6f9b7c8d4c-hx7lm          45m          312Mi
openshift-etcd             etcd-crc                            98m          487Mi
openshift-kube-apiserver   kube-apiserver-crc                  210m         1342Mi
openshift-monitoring       prometheus-k8s-0                    120m         1105Mi
my-project                 first-app-7d9f8c6b5-4xk2p           2m           38Mi
...
```

> Without `-A`, `oc adm top pods` only shows pods in the **current** namespace.

Find the pods that use the most memory:
```bash
oc adm top pods -A --sort-by=memory | head -n 6
```

---

## 12. Pod usage in one namespace or by label

By namespace:
```bash
oc adm top pods -n my-project
```
```
NAME                        CPU(cores)   MEMORY(bytes)
first-app-7d9f8c6b5-4xk2p   2m           38Mi
first-app-7d9f8c6b5-9tqzm   1m           36Mi
```

By label:
```bash
oc adm top pods -n my-project -l deployment=first-app
```
```
NAME                        CPU(cores)   MEMORY(bytes)
first-app-7d9f8c6b5-4xk2p   2m           38Mi
first-app-7d9f8c6b5-9tqzm   1m           36Mi
```

Per container:
```bash
oc adm top pods -n my-project --containers
```
```
POD                         NAME        CPU(cores)   MEMORY(bytes)
first-app-7d9f8c6b5-4xk2p   first-app   2m           38Mi
```

---

## Web console dashboard (no commands)

Log in as **kubeadmin** and go to **Home → Overview**.

| Section | What it shows |
|---|---|
| **Details** | Cluster ID, infrastructure provider and OpenShift version |
| **Cluster inventory** | Number of nodes, pods, storage classes and PVCs |
| **Status** | Health of the control plane and operators (for example, degraded operators) |
| **Cluster utilization** | CPU, memory, file system and network usage over time. Links to Prometheus, which is not available on OpenShift Local |
| **Activity** | Live feed of recent events and alerts. You can pause it, or open **Home → Events** for the full list |

The CLI equivalent of the activity feed:
```bash
oc get events -A --sort-by=.lastTimestamp | tail -n 10
```
```
NAMESPACE    LAST SEEN   TYPE     REASON              OBJECT                          MESSAGE
my-project   2m          Normal   Scheduled           pod/first-app-7d9f8c6b5-r8vnc   Successfully assigned my-project/first-app-7d9f8c6b5-r8vnc to crc
my-project   2m          Normal   Pulled              pod/first-app-7d9f8c6b5-r8vnc   Container image "..." already present on machine
my-project   2m          Normal   Started             pod/first-app-7d9f8c6b5-r8vnc   Started container first-app
...
```

---

### Exam tip

For a quick cluster health check, run these three commands:
```bash
oc get nodes                 # are all nodes Ready?
oc get clusteroperators      # is anything Degraded or not Available?
oc get pods -A | grep -vE 'Running|Completed'   # are any pods failing?
```

# Viewing Logs in OpenShift

## Summary

This lesson covers how to use logs to troubleshoot applications and nodes:

- **`oc logs`** gets logs for pods, deployments, build configs and deployment configs.
  - `-f` follows the log in real time.
  - `--tail=<n>` shows only the last *n* lines.
  - `--version=<n>` shows the logs of a specific build or deployment version.
  - `-c <container>` picks one container in a pod.
  - `oc logs -h` shows all the options.
- **`oc adm node-logs`** (cluster admin only) shows the logs of system services on a node. Filter by role with `--role=master` or by service with `-u kubelet`.
- **`oc describe pod`** shows the pod's details, its container names and its **events**, which is often the first clue to a problem.
- **Practical scenario:** Deploying the standard `nginx` image fails with `CrashLoopBackOff`. OpenShift runs containers as a **random non-root user**, and nginx tries to write to directories that need root. `oc logs` shows the `Permission denied` errors. To fix it, use an image that doesn't need root (such as `nginx-unprivileged`) or give the pod extra privileges (covered in a later lesson).
- **Web console:** Project → **Inventory → Pods** → pod → **Logs** tab. Here you can switch between containers and download the log.

---

## Command list

| # | Purpose | Command |
|---|---|---|
| 1 | Help for `oc logs` | `oc logs -h` |
| 2 | Follow the logs of the latest build | `oc logs -f bc/<buildconfig>` |
| 3 | Logs of a specific build version | `oc logs --version=<n> bc/<buildconfig>` |
| 4 | Follow the logs of the latest deployment | `oc logs -f dc/<deploymentconfig>` / `oc logs -f deployment/<name>` |
| 5 | Logs of a specific deployment version | `oc logs --version=<n> dc/<deploymentconfig>` |
| 6 | Follow the logs of a pod | `oc logs -f <pod>` |
| 7 | Last lines of a pod log | `oc logs <pod> --tail=10` |
| 8 | Logs of a specific container | `oc logs <pod> -c <container>` |
| 9 | Logs of the previous (crashed) container | `oc logs <pod> --previous` |
| 10 | Node system logs | `oc adm node-logs <node>` |
| 11 | Node logs of master nodes only | `oc adm node-logs --role=master` |
| 12 | Node logs of one service | `oc adm node-logs <node> -u kubelet` |
| 13 | Pod details and events | `oc describe pod <pod>` |

---

# Examples with sample output

> The output below is made up but realistic, so names, timestamps and versions will differ in your cluster.

---

## 1. Help: `oc logs -h`

```bash
oc logs -h
```
```
Print the logs for a container in a pod.

 If the pod has only one container, the container name is optional.

Examples:
  # Start streaming the logs of the most recent build of the openldap build config
  oc logs -f bc/openldap

  # Start streaming the logs of the latest deployment of the mysql deployment config
  oc logs -f dc/mysql

  # Get the logs of the first deployment for the mysql deployment config
  oc logs --version=1 dc/mysql

  # Return a snapshot of ruby-container logs from pod backend
  oc logs backend -c ruby-container

Options:
    -c, --container='':
    -f, --follow=false:
    -p, --previous=false:
    --since=0s:
    --tail=-1:
    --timestamps=false:
    --version=0:
...
```

---

## 2. Follow the logs of the latest build: `oc logs -f bc/<name>`

```bash
oc logs -f bc/first-app
```
```
Cloning "https://github.com/example/first-app.git" ...
	Commit:	3f9a2c1 (Update server.js)
	Author:	Jane Doe <jane@example.com>
Caching blobs under "/var/cache/blobs".
Getting image source signatures
Copying blob sha256:a1b2c3...
STEP 1/9: FROM image-registry.openshift-image-registry.svc:5000/openshift/nodejs@sha256:...
...
---> Installing application source ...
---> Installing all dependencies
added 57 packages in 3s
...
Successfully pushed image-registry.openshift-image-registry.svc:5000/my-project/first-app@sha256:7c3e9a1f...
Push successful
```

---

## 3. Logs of a specific build version: `oc logs --version=<n> bc/<name>`

```bash
oc get builds
```
```
NAME          TYPE     FROM          STATUS     STARTED       DURATION
first-app-1   Source   Git@3f9a2c1   Complete   3 days ago    1m12s
first-app-2   Source   Git@8b7d4e2   Failed     2 hours ago   24s
```

```bash
oc logs --version=2 bc/first-app
```
```
Cloning "https://github.com/example/first-app.git" ...
	Commit:	8b7d4e2 (Add new dependency)
...
npm ERR! 404 Not Found - GET https://registry.npmjs.org/non-existing-package
error: build error: error building at STEP "RUN /usr/libexec/s2i/assemble": exit status 1
```

This does the same thing:
```bash
oc logs build/first-app-2
```

---

## 4. Follow the logs of the latest deployment: `oc logs -f dc/<name>` or `deployment/<name>`

For a **DeploymentConfig**:
```bash
oc logs -f dc/mysql
```
```
2026-12-21T16:02:11.123456Z 0 [System] [MY-010116] [Server] /usr/libexec/mysqld (mysqld 8.0.36) starting as process 1
2026-12-21T16:02:12.456789Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
2026-12-21T16:02:14.789012Z 0 [System] [MY-010931] [Server] /usr/libexec/mysqld: ready for connections. Version: '8.0.36'  port: 3306
```

For a **Deployment** (what `oc new-app` creates in OpenShift 4.x):
```bash
oc logs -f deployment/first-app
```
```
Found 2 pods, using pod/first-app-7d9f8c6b5-4xk2p
Server listening on port 8080
GET / 200 3.214 ms - 512
```

> DeploymentConfigs (`dc`) are **deprecated since OpenShift 4.14**. Newer apps use Deployments. `--version` only works with `dc` and `bc`.

---

## 5. Logs of a specific deployment version: `oc logs --version=<n> dc/<name>`

```bash
oc rollout history dc/mysql
```
```
deploymentconfigs "mysql"
REVISION	STATUS		CAUSE
1		Complete	config change
2		Complete	config change
```

```bash
oc logs --version=1 dc/mysql
```
```
--> Scaling mysql-1 to 1
--> Success
```

---

## 6. Follow the logs of a pod: `oc logs -f <pod>`

```bash
oc logs -f first-app-7d9f8c6b5-4xk2p
```
```
Server listening on port 8080
GET / 200 3.214 ms - 512
GET /health 200 0.812 ms - 2
GET /health 200 0.790 ms - 2
...
```
*(press Ctrl+C to stop following)*

With timestamps:
```bash
oc logs -f first-app-7d9f8c6b5-4xk2p --timestamps
```
```
2026-12-21T16:05:01.112233Z Server listening on port 8080
2026-12-21T16:05:12.445566Z GET / 200 3.214 ms - 512
```

---

## 7. Last lines of a pod log: `oc logs --tail=<n>`

```bash
oc logs first-app-7d9f8c6b5-4xk2p --tail=10
```
```
GET /health 200 0.801 ms - 2
GET /health 200 0.799 ms - 2
GET /api/items 200 12.442 ms - 1834
...
```

Only the logs from the last 5 minutes:
```bash
oc logs first-app-7d9f8c6b5-4xk2p --since=5m
```

---

## 8. Logs of a specific container: `oc logs <pod> -c <container>`

```bash
oc logs log-demo-5f7c9b8d6-zt4wq -c log-demo
```
```
/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
/docker-entrypoint.sh: Launching /docker-entrypoint.d/10-listen-on-ipv6-by-default.sh
10-listen-on-ipv6-by-default.sh: info: can not modify /etc/nginx/conf.d/default.conf (read-only file system?)
/docker-entrypoint.sh: Configuration complete; ready for start up
2026/12/21 16:10:02 [emerg] 1#1: mkdir() "/var/cache/nginx/client_temp" failed (13: Permission denied)
nginx: [emerg] mkdir() "/var/cache/nginx/client_temp" failed (13: Permission denied)
```

All containers in the pod:
```bash
oc logs log-demo-5f7c9b8d6-zt4wq --all-containers
```

---

## 9. Logs of the previous (crashed) container: `oc logs --previous`

When a container keeps restarting, the current one may not have logged anything yet. The previous one has:
```bash
oc logs log-demo-5f7c9b8d6-zt4wq --previous
```
```
2026/12/21 16:09:31 [emerg] 1#1: mkdir() "/var/cache/nginx/client_temp" failed (13: Permission denied)
nginx: [emerg] mkdir() "/var/cache/nginx/client_temp" failed (13: Permission denied)
```

---

## 10. Node system logs: `oc adm node-logs <node>`

```bash
oc get nodes
```
```
NAME   STATUS   ROLES                         AGE   VERSION
crc    Ready    control-plane,master,worker   45d   v1.29.5+29c95f3
```

```bash
oc adm node-logs crc --tail=5
```
```
Dec 21 16:12:01 crc systemd[1]: Started crio-conmon-4f3a...scope.
Dec 21 16:12:01 crc kubenswrapper[2345]: I1221 16:12:01.223344    2345 kubelet.go:2431] "SyncLoop (PLEG): event for pod" pod="log-demo/log-demo-5f7c9b8d6-zt4wq"
Dec 21 16:12:02 crc crio[2101]: time="2026-12-21 16:12:02" level=info msg="Started container" id=4f3a...
Dec 21 16:12:03 crc kubenswrapper[2345]: E1221 16:12:03.556677    2345 pod_workers.go:1298] "Error syncing pod, skipping" err="failed to \"StartContainer\" for \"log-demo\" with CrashLoopBackOff"
Dec 21 16:12:05 crc systemd[1]: crio-conmon-4f3a...scope: Deactivated successfully.
```

> This needs **cluster-admin** rights. As `developer` you get:
> ```
> Error from server (Forbidden): nodes "crc" is forbidden: User "developer" cannot get resource "nodes/proxy" ...
> ```

---

## 11. Node logs of master nodes only: `--role=master`

```bash
oc adm node-logs --role=master --tail=3
```
```
master-0 Dec 21 16:14:01 master-0 kubenswrapper[2210]: I1221 16:14:01.101010    2210 kubelet_getters.go:182] "Pod status updated" ...
master-1 Dec 21 16:14:02 master-1 crio[1987]: time="2026-12-21 16:14:02" level=info msg="Checking image status" ...
master-2 Dec 21 16:14:02 master-2 kubenswrapper[2198]: I1221 16:14:02.303030    2198 prober.go:107] "Probe succeeded" ...
```

> The transcript says "roll master". The flag is `--role=master`.

---

## 12. Node logs of one service: `-u <unit>`

**Kubelet** logs only:
```bash
oc adm node-logs crc -u kubelet --tail=5
```
```
Dec 21 16:15:01 crc kubenswrapper[2345]: I1221 16:15:01.112233    2345 kubelet.go:2431] "SyncLoop (PLEG): event for pod" ...
Dec 21 16:15:03 crc kubenswrapper[2345]: E1221 16:15:03.445566    2345 pod_workers.go:1298] "Error syncing pod, skipping" err="... CrashLoopBackOff ..."
...
```

**CRI-O** (container runtime) logs:
```bash
oc adm node-logs crc -u crio --tail=5
```

Combine with a role:
```bash
oc adm node-logs --role=master -u kubelet --since=-10m
```

---

## 13. Pod details and events: `oc describe pod`

```bash
oc describe pod log-demo-5f7c9b8d6-zt4wq
```
```
Name:             log-demo-5f7c9b8d6-zt4wq
Namespace:        log-demo
Node:             crc/192.168.126.11
Labels:           deployment=log-demo
Status:           Running
IP:               10.217.0.87
Containers:
  log-demo:
    Image:          nginx
    Port:           80/TCP
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       Error
      Exit Code:    1
    Ready:          False
    Restart Count:  5
Events:
  Type     Reason     Age                From               Message
  ----     ------     ----               ----               -------
  Normal   Scheduled  4m                 default-scheduler  Successfully assigned log-demo/log-demo-5f7c9b8d6-zt4wq to crc
  Normal   Pulled     4m                 kubelet            Successfully pulled image "nginx" in 3.2s
  Normal   Created    2m (x5 over 4m)    kubelet            Created container log-demo
  Normal   Started    2m (x5 over 4m)    kubelet            Started container log-demo
  Warning  BackOff    30s (x15 over 4m)  kubelet            Back-off restarting failed container log-demo in pod log-demo-5f7c9b8d6-zt4wq
```

What to look for:
- **Containers:** the container name (here `log-demo`), its **State**, **Exit Code** and **Restart Count**
- **Events:** what happened and when, for example `BackOff`

> The transcript says that `oc describe` includes the logs. That's not quite right: it shows the **events** and container status, not the application logs. For the logs, use `oc logs`.

---

## Practical scenario: nginx in `CrashLoopBackOff`

```bash
# 1. Log in as developer and create the project
oc login -u developer -p developer https://api.crc.testing:6443
oc new-project log-demo
```
```
Now using project "log-demo" on server "https://api.crc.testing:6443".
```

```bash
# 2. Deploy nginx (the standard image expects root)
oc new-app --name=log-demo --image=docker.io/library/nginx
```
```
--> Found container image 3b25b68 (2 weeks old) from docker.io for "docker.io/library/nginx"
...
    deployment.apps "log-demo" created
    service "log-demo" created
--> Success
```

```bash
# 3. Check the pod
oc get pods
```
```
NAME                       READY   STATUS             RESTARTS      AGE
log-demo-5f7c9b8d6-zt4wq   0/1     CrashLoopBackOff   4 (30s ago)   2m
```

```bash
# 4. Check the logs
oc logs log-demo-5f7c9b8d6-zt4wq
```
```
nginx: [emerg] mkdir() "/var/cache/nginx/client_temp" failed (13: Permission denied)
```

```bash
# 5. Find the container name, then get its logs
oc describe pod log-demo-5f7c9b8d6-zt4wq | grep -A1 '^Containers:'
```
```
Containers:
  log-demo:
```
```bash
oc logs log-demo-5f7c9b8d6-zt4wq -c log-demo
```

**Cause:** OpenShift runs the container as a random, non-root user ID (from the project's `sa.scc.uid-range`), so nginx can't write to `/var/cache/nginx`.

**Possible fixes** (covered in later lessons):

Option A uses an image that doesn't need root and works with the default security settings:
```bash
oc set image deployment/log-demo log-demo=docker.io/nginxinc/nginx-unprivileged
```
```
deployment.apps/log-demo image updated
```

Option B (as cluster admin) lets the service account run as any user ID:
```bash
oc create sa nginx-sa
oc adm policy add-scc-to-user anyuid -z nginx-sa
oc set serviceaccount deployment/log-demo nginx-sa
```

---

## Web console (no commands)

1. Log in as **developer** and open the **log-demo** project.
2. Go to **Inventory → Pods** (or **Workloads → Pods**) and click the pod.
3. Open the **Logs** tab, where you can:
   - read and filter the log
   - switch containers with the container drop-down (if the pod has more than one)
   - click **Download** to save the log

The **Events** tab on the same page shows the same events as `oc describe pod`.

---

### Exam tip

The standard troubleshooting order for a failing pod:
```bash
oc get pods                       # what's the status? (CrashLoopBackOff, ImagePullBackOff, Pending...)
oc describe pod <pod>             # what do the events say?
oc logs <pod> [--previous]        # what does the application say?
```

# Assessing the Health of an OpenShift Cluster

## Summary

This lesson covers the main parts of a cluster to check during a health assessment:

- **Nodes:** These run your containers.
  - `oc get nodes` shows whether every node is `Ready`.
  - `oc adm top nodes` shows CPU and memory usage. It needs the metrics server.
  - `oc describe node` shows the conditions, capacity, allocated resources, running pods and events.
- **etcd:** The cluster's key-value store, the "brain" holding all configuration and state. A problem here affects the whole cluster.
  - Check its health with `etcdctl` inside an etcd pod (through `oc rsh`).
  - Read its logs with `oc logs`.
  - Establish a performance baseline and set up alerts.
- **Operators:** They manage the lifecycle of cluster services. `oc get clusteroperators` shows their status:
  - `PROGRESSING=True` means an update is in progress.
  - `DEGRADED=True` means there is a problem. Investigate the operator's namespace, pods and logs.
- **Versions:**
  - `oc describe clusterversion` shows the cluster version, update history and conditions.
  - `oc version` shows the client, OpenShift and Kubernetes versions. Keep the client and server versions matched.

---

## Command list

| # | Purpose | Command |
|---|---|---|
| 1 | Node overview and status | `oc get nodes` |
| 2 | Node resource usage | `oc adm top nodes` |
| 3 | Check that the metrics API is available | `oc get apiservice v1beta1.metrics.k8s.io` |
| 4 | Node details | `oc describe node <node>` |
| 5 | Find the etcd pods | `oc get pods -n openshift-etcd -l app=etcd` |
| 6 | etcd health check | `oc rsh -n openshift-etcd <etcd-pod> etcdctl endpoint health` |
| 7 | etcd members and status | `oc rsh -n openshift-etcd <etcd-pod> etcdctl member list -w table` / `etcdctl endpoint status -w table` |
| 8 | etcd logs | `oc logs -n openshift-etcd <etcd-pod> -c etcd` |
| 9 | Status of all cluster operators | `oc get clusteroperators` |
| 10 | Investigate a degraded operator | `oc describe clusteroperator <name>` + `oc get pods -n openshift-<name>` + `oc logs` |
| 11 | Cluster version details | `oc get clusterversion` / `oc describe clusterversion` |
| 12 | Client and server versions | `oc version` |

---

# Examples with sample output

> The output below is made up but realistic, so names, versions and numbers will differ in your cluster.

---

## 1. Node overview: `oc get nodes`

```bash
oc get nodes
```
```
NAME       STATUS   ROLES                  AGE   VERSION
master-0   Ready    control-plane,master   90d   v1.29.5+29c95f3
master-1   Ready    control-plane,master   90d   v1.29.5+29c95f3
master-2   Ready    control-plane,master   90d   v1.29.5+29c95f3
worker-0   Ready    worker                 90d   v1.29.5+29c95f3
worker-1   NotReady worker                 90d   v1.29.5+29c95f3
```

> `worker-1` is `NotReady`, so investigate it with `oc describe node worker-1`. Other states to watch for are `SchedulingDisabled` (the node is cordoned) and `Unknown` (the kubelet isn't reporting).

---

## 2. Node resource usage: `oc adm top nodes`

```bash
oc adm top nodes
```
```
NAME       CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
master-0   812m         23%    9876Mi          65%
master-1   745m         21%    9512Mi          62%
master-2   790m         22%    9634Mi          63%
worker-0   1204m        34%    7123Mi          47%
```

If metrics are not available (for example on OpenShift Local):
```
error: metrics not available yet
```

---

## 3. Check that the metrics API is available

```bash
oc get apiservice v1beta1.metrics.k8s.io
```
```
NAME                     SERVICE                                  AVAILABLE   AGE
v1beta1.metrics.k8s.io   openshift-monitoring/metrics-server      True        90d
```

If `AVAILABLE` is `False`, check the monitoring pods:
```bash
oc get pods -n openshift-monitoring | grep -E 'metrics-server|prometheus-adapter'
```
```
metrics-server-6b8f7c9d5-2xkpl   1/1     Running   0          12d
metrics-server-6b8f7c9d5-9qwzt   1/1     Running   0          12d
```

> The transcript mentions the "metrics server". In OpenShift, the metrics come from the monitoring stack in `openshift-monitoring` (`metrics-server` in newer versions, `prometheus-adapter` in older ones).

---

## 4. Node details: `oc describe node`

```bash
oc describe node worker-0
```
```
Name:               worker-0
Roles:              worker
Labels:             kubernetes.io/hostname=worker-0
                    node-role.kubernetes.io/worker=
                    node.openshift.io/os_id=rhcos
Taints:             <none>
Unschedulable:      false
Conditions:
  Type             Status  LastHeartbeatTime   Reason                       Message
  ----             ------  -----------------   ------                       -------
  MemoryPressure   False   2m ago              KubeletHasSufficientMemory   kubelet has sufficient memory available
  DiskPressure     False   2m ago              KubeletHasNoDiskPressure     kubelet has no disk pressure
  PIDPressure      False   2m ago              KubeletHasSufficientPID      kubelet has sufficient PID available
  Ready            True    2m ago              KubeletReady                 kubelet is posting ready status
Capacity:
  cpu:                4
  memory:             16364588Ki
  pods:               250
Allocatable:
  cpu:                3500m
  memory:             15213612Ki
  pods:               250
Non-terminated Pods:  (24 in total)
  Namespace          Name                         CPU Requests  CPU Limits  Memory Requests  Memory Limits  Age
  ---------          ----                         ------------  ----------  ---------------  -------------  ---
  my-project         first-app-7d9f8c6b5-4xk2p    10m (0%)      0 (0%)      50Mi (0%)        0 (0%)         3d
  openshift-dns      dns-default-t8xvb            60m (1%)      0 (0%)      110Mi (0%)       0 (0%)         90d
  ...
Allocated resources:
  Resource           Requests      Limits
  --------           --------      ------
  cpu                1520m (43%)   400m (11%)
  memory             5832Mi (39%)  1024Mi (6%)
Events:
  Type    Reason                   Age   From     Message
  ----    ------                   ----  ----     -------
  Normal  NodeHasSufficientMemory  12d   kubelet  Node worker-0 status is now: NodeHasSufficientMemory
```

What to look for:
- **Conditions:** `MemoryPressure`, `DiskPressure` and `PIDPressure` should be `False`, and `Ready` should be `True`.
- **Allocated resources:** how much of the node's capacity has been requested.
- **Non-terminated Pods:** which pods are running on the node.
- **Events:** recent problems.

Show only the conditions:
```bash
oc describe node worker-0 | grep -A6 Conditions
```

---

## 5. Find the etcd pods

```bash
oc get pods -n openshift-etcd -l app=etcd
```
```
NAME            READY   STATUS    RESTARTS   AGE
etcd-master-0   4/4     Running   0          90d
etcd-master-1   4/4     Running   0          90d
etcd-master-2   4/4     Running   0          90d
```

On OpenShift Local (a single node):
```
NAME       READY   STATUS    RESTARTS   AGE
etcd-crc   4/4     Running   0          45d
```

---

## 6. etcd health check: `etcdctl endpoint health`

```bash
oc rsh -n openshift-etcd etcd-master-0 etcdctl endpoint health
```
```
https://192.168.10.11:2379 is healthy: successfully committed proposal: took = 9.234ms
https://192.168.10.12:2379 is healthy: successfully committed proposal: took = 8.876ms
https://192.168.10.13:2379 is healthy: successfully committed proposal: took = 10.112ms
```

Or open a shell first:
```bash
oc rsh -n openshift-etcd etcd-master-0
```
```
Defaulted container "etcdctl" out of: etcdctl, etcd, etcd-metrics, etcd-readyz, ...
sh-5.1# etcdctl endpoint health
https://192.168.10.11:2379 is healthy: successfully committed proposal: took = 9.234ms
...
sh-5.1# exit
```

> `oc rsh` opens the `etcdctl` container by default. The certificates and endpoints are already set there, so `etcdctl` works without extra flags.

---

## 7. etcd members and status

```bash
oc rsh -n openshift-etcd etcd-master-0 etcdctl member list -w table
```
```
+------------------+---------+----------+----------------------------+----------------------------+------------+
|        ID        | STATUS  |   NAME   |         PEER ADDRS         |        CLIENT ADDRS        | IS LEARNER |
+------------------+---------+----------+----------------------------+----------------------------+------------+
| 3a5f8c2e1b9d4a71 | started | master-0 | https://192.168.10.11:2380 | https://192.168.10.11:2379 |      false |
| 7c1d9e4b2f8a6c35 | started | master-1 | https://192.168.10.12:2380 | https://192.168.10.12:2379 |      false |
| b2e8f6a3d1c97e54 | started | master-2 | https://192.168.10.13:2380 | https://192.168.10.13:2379 |      false |
+------------------+---------+----------+----------------------------+----------------------------+------------+
```

```bash
oc rsh -n openshift-etcd etcd-master-0 etcdctl endpoint status -w table
```
```
+----------------------------+------------------+---------+---------+-----------+------------+-----------+------------+--------------------+--------+
|          ENDPOINT          |        ID        | VERSION | DB SIZE | IS LEADER | IS LEARNER | RAFT TERM | RAFT INDEX | RAFT APPLIED INDEX | ERRORS |
+----------------------------+------------------+---------+---------+-----------+------------+-----------+------------+--------------------+--------+
| https://192.168.10.11:2379 | 3a5f8c2e1b9d4a71 |  3.5.14 |  142 MB |      true |      false |        12 |   18234567 |           18234567 |        |
| https://192.168.10.12:2379 | 7c1d9e4b2f8a6c35 |  3.5.14 |  141 MB |     false |      false |        12 |   18234567 |           18234567 |        |
| https://192.168.10.13:2379 | b2e8f6a3d1c97e54 |  3.5.14 |  142 MB |     false |      false |        12 |   18234567 |           18234567 |        |
+----------------------------+------------------+---------+---------+-----------+------------+-----------+------------+--------------------+--------+
```

What to look for:
- **Exactly one leader** (`IS LEADER = true`).
- **Similar DB SIZE** on every member.
- **Matching RAFT INDEX** values. If one member lags behind, it has a problem.
- **No ERRORS.**

---

## 8. etcd logs: `oc logs -c etcd`

```bash
oc logs -n openshift-etcd etcd-master-0 -c etcd --tail=5
```
```
{"level":"info","ts":"2026-12-21T16:20:01.123Z","caller":"etcdserver/server.go:1395","msg":"triggering snapshot","local-member-id":"3a5f8c2e1b9d4a71","applied-index":18230000}
{"level":"info","ts":"2026-12-21T16:20:01.456Z","caller":"mvcc/index.go:214","msg":"compact tree index","revision":15234567}
{"level":"info","ts":"2026-12-21T16:20:01.789Z","caller":"mvcc/kvstore_compaction.go:66","msg":"finished scheduled compaction","compact-revision":15234567,"took":"98.2ms"}
{"level":"warn","ts":"2026-12-21T16:21:12.345Z","caller":"etcdserver/util.go:170","msg":"apply request took too long","took":"215.4ms","expected-duration":"200ms"}
{"level":"info","ts":"2026-12-21T16:22:01.111Z","caller":"etcdserver/server.go:1395","msg":"triggering snapshot","local-member-id":"3a5f8c2e1b9d4a71"}
```

Show only the warnings and errors:
```bash
oc logs -n openshift-etcd etcd-master-0 -c etcd | grep -E '"level":"(warn|error)"'
```

> Warnings such as `apply request took too long` usually mean **slow disks** or high load. etcd needs fast storage.

---

## 9. Status of all cluster operators: `oc get clusteroperators`

```bash
oc get clusteroperators
```
```
NAME                                       VERSION   AVAILABLE   PROGRESSING   DEGRADED   SINCE   MESSAGE
authentication                             4.16.0    True        False         False      12d
console                                    4.16.0    True        False         False      12d
dns                                        4.16.0    True        False         False      90d
etcd                                       4.16.0    True        False         False      90d
image-registry                             4.16.0    True        False         True       2h      Degraded: The registry is removed
ingress                                    4.16.0    True        True          False      5m      ingresscontroller "default" is progressing
kube-apiserver                             4.16.0    True        False         False      90d
kube-controller-manager                    4.16.0    True        False         False      90d
kube-scheduler                             4.16.0    True        False         False      90d
monitoring                                 4.16.0    True        False         False      12d
network                                    4.16.0    True        False         False      90d
...
```

How to read the columns:

| Column | Healthy value | Meaning when it's not |
|---|---|---|
| **AVAILABLE** | `True` | The operator's service is down |
| **PROGRESSING** | `False` | An update or rollout is in progress (usually temporary) |
| **DEGRADED** | `False` | Something is wrong and needs to be investigated |

The short form is `oc get co`.

Show only the operators with problems:
```bash
oc get co | grep -v 'True        False         False'
```

---

## 10. Investigate a degraded operator

**Step 1: Read the operator's conditions**
```bash
oc describe clusteroperator image-registry
```
```
Name:         image-registry
...
Status:
  Conditions:
    Last Transition Time:  2026-12-21T14:20:11Z
    Message:               Available: The registry is removed
    Reason:                Removed
    Status:                True
    Type:                  Available
    Last Transition Time:  2026-12-21T14:20:11Z
    Message:               Degraded: The registry is removed
    Reason:                Removed
    Status:                True
    Type:                  Degraded
  Related Objects:
    Group:      imageregistry.operator.openshift.io
    Name:       cluster
    Resource:   configs
    Namespace:  openshift-image-registry
    Resource:   namespaces
  Versions:
    Name:     operator
    Version:  4.16.0
```

**Step 2: Check the pods in the operator's namespace**
```bash
oc get pods -n openshift-image-registry
```
```
NAME                                               READY   STATUS             RESTARTS   AGE
cluster-image-registry-operator-7f9c8d6b5-mx2pq    1/1     Running            0          90d
image-registry-6c8f9d7b5-r2plk                     0/1     CrashLoopBackOff   12         2h
node-ca-4kx8z                                      1/1     Running            0          90d
```

**Step 3: Read the logs**
```bash
oc logs -n openshift-image-registry deployment/cluster-image-registry-operator --tail=5
```
```
I1221 14:20:11.123456       1 controller.go:291] object changed: *v1.Config, Name=cluster
E1221 14:20:11.456789       1 controller.go:330] unable to sync: storage backend not configured, requeuing
...
```

```bash
oc logs -n openshift-image-registry image-registry-6c8f9d7b5-r2plk --previous
```

> The operator's namespace usually has the same name with an `openshift-` prefix, for example `openshift-image-registry`, `openshift-ingress-operator` or `openshift-authentication`. The **Related Objects** section of `oc describe co` tells you exactly which namespaces to look in.

---

## 11. Cluster version details: `oc get/describe clusterversion`

```bash
oc get clusterversion
```
```
NAME      VERSION   AVAILABLE   PROGRESSING   SINCE   STATUS
version   4.16.0    True        False         45d     Cluster version is 4.16.0
```

```bash
oc describe clusterversion
```
```
Name:         version
...
Spec:
  Channel:     stable-4.16
  Cluster ID:  a1b2c3d4-e5f6-7890-abcd-ef1234567890
Status:
  Conditions:
    Message:  Done applying 4.16.0
    Status:   True
    Type:     Available
    Status:   False
    Type:     Failing
    Message:  Cluster version is 4.16.0
    Status:   False
    Type:     Progressing
    Status:   True
    Type:     RetrievedUpdates
  Desired:
    Image:    quay.io/openshift-release-dev/ocp-release@sha256:...
    Version:  4.16.0
  History:
    Completion Time:  2026-11-06T10:42:17Z
    Started Time:     2026-11-06T09:15:03Z
    State:            Completed
    Version:          4.16.0
    Completion Time:  2026-08-14T11:20:45Z
    State:            Completed
    Version:          4.15.18
```

What to look for:
- **Channel:** the update channel the cluster follows
- **Conditions:** `Available=True`, `Failing=False`, `Progressing=False`
- **History:** previous upgrades and whether they finished

Show available updates:
```bash
oc adm upgrade
```
```
Cluster version is 4.16.0

Upstream is unset, so the cluster will use an appropriate default.
Channel: stable-4.16 (available channels: candidate-4.16, eus-4.16, fast-4.16, stable-4.16)

Recommended updates:

  VERSION     IMAGE
  4.16.3      quay.io/openshift-release-dev/ocp-release@sha256:...
  4.16.2      quay.io/openshift-release-dev/ocp-release@sha256:...
```

---

## 12. Client and server versions: `oc version`

```bash
oc version
```
```
Client Version: 4.16.0
Kustomize Version: v5.0.4-0.20230601165947-6ce0bf390ce3
Server Version: 4.16.0
Kubernetes Version: v1.29.5+29c95f3
```

Client and server out of step:
```
Client Version: 4.12.0
Kustomize Version: v4.5.7
Server Version: 4.16.0
Kubernetes Version: v1.29.5+29c95f3
```

> Here the client is several minor versions behind the server, so some commands or flags may not work. Download a matching `oc` from the web console (**? → Command Line Tools**).

---

### Exam tip

A quick health check of the cluster, from top to bottom:
```bash
oc get clusterversion                 # is the cluster available and not failing?
oc get co                             # is any operator degraded or unavailable?
oc get nodes                          # are all nodes Ready?
oc adm top nodes                      # is any node overloaded?
oc get pods -A | grep -vE 'Running|Completed'   # are any pods failing?
```

# Troubleshooting Container, Pod and Cluster Events and Alerts

## Summary

This lesson covers common problems and how to diagnose them using events, logs and other tools:

**Container issues**
- **Crashes or failure to start** (bad code, missing dependencies, resource limits): check `oc logs <pod> -c <container>`, then the **Events** section of `oc describe pod`. Pay attention to **exit codes** and error messages.
- **Image pull failures** (`ErrImagePull` / `ImagePullBackOff`): check the image name, tag and that the registry is reachable.
- **Hitting resource limits:** a container that reaches its memory limit is killed (`OOMKilled`), and one that reaches its CPU limit is slowed down. Check usage with `oc adm top pods` and adjust the requests and limits.

**Pod issues**
- **Pending (can't be scheduled):** not enough resources, taints without matching tolerations, or node selector or affinity rules that no node meets. The events in `oc describe pod` give the reason (for example `Insufficient cpu`).
- **Evicted or terminated repeatedly:** filter the events for the pod and look for `Evicted` or `NodeLost`, then investigate the node.
- **Stuck in Terminating:** force delete the pod with `--grace-period=0 --force`. Be careful, because this can cause data loss. Find the root cause too.

**Cluster issues**
- **etcd** (latency, disk I/O, network): check it with `etcdctl endpoint health`.
- **Network connectivity** (network policies, firewall, network plugin): test from inside a pod with `oc exec` and `curl`, `ping` and similar tools, and review the network policies.

**Demo:** A deployment with the node selector `node-name=crc` stays `Pending` because no node has that label. Adding the label with `oc label node` fixes it. The other option is to remove the node selector.

---

## Command list

| # | Purpose | Command |
|---|---|---|
| 1 | Logs of a specific container | `oc logs <pod> -c <container>` |
| 2 | Pod events, status and exit codes | `oc describe pod <pod>` |
| 3 | Events in the project (sorted) | `oc get events --sort-by=.lastTimestamp` |
| 4 | Events for one pod | `oc get events --field-selector involvedObject.name=<pod>` |
| 5 | Warning events only | `oc get events --field-selector type=Warning` |
| 6 | Resource usage of pods and containers | `oc adm top pods [--containers]` |
| 7 | Adjust resource requests and limits | `oc set resources deployment/<name> --requests=... --limits=...` |
| 8 | Force delete a stuck pod | `oc delete pod <pod> --grace-period=0 --force` |
| 9 | etcd health | `oc rsh -n openshift-etcd <etcd-pod> etcdctl endpoint health` |
| 10 | Test connectivity from a pod | `oc exec <pod> -- curl -s <host>:<port>` |
| 11 | Check network policies | `oc get networkpolicy` / `oc describe networkpolicy <name>` |
| 12 | Show node labels | `oc get nodes --show-labels` |
| 13 | Add or remove a node label | `oc label node <node> <key>=<value>` / `oc label node <node> <key>-` |
| 14 | Set a node selector on a deployment | `oc patch deployment <name> -p '{"spec":{"template":{"spec":{"nodeSelector":{...}}}}}'` |

---

# Examples with sample output

> The output below is made up but realistic, so names, IPs and timestamps will differ in your cluster.

---

## 1. Logs of a specific container: `oc logs -c`

```bash
oc logs api-5d8f7b6c9-kq2xm -c api
```
```
Starting API server...
Error: Cannot find module 'express'
Require stack:
- /opt/app-root/src/server.js
    at Module._resolveFilename (node:internal/modules/cjs/loader:1145:15)
```

Logs of the container before it restarted:
```bash
oc logs api-5d8f7b6c9-kq2xm -c api --previous
```

---

## 2. Pod events, status and exit codes: `oc describe pod`

**Example A: image pull failure**
```bash
oc get pods
```
```
NAME                     READY   STATUS             RESTARTS   AGE
web-7c9d8b6f5-p4xzt      0/1     ImagePullBackOff   0          3m
```

```bash
oc describe pod web-7c9d8b6f5-p4xzt
```
```
...
Containers:
  web:
    Image:          quay.io/example/web:v2.0-typo
    State:          Waiting
      Reason:       ImagePullBackOff
...
Events:
  Type     Reason     Age                From               Message
  ----     ------     ----               ----               -------
  Normal   Scheduled  3m                 default-scheduler  Successfully assigned my-project/web-7c9d8b6f5-p4xzt to worker-0
  Normal   Pulling    2m (x4 over 3m)    kubelet            Pulling image "quay.io/example/web:v2.0-typo"
  Warning  Failed     2m (x4 over 3m)    kubelet            Failed to pull image "quay.io/example/web:v2.0-typo": reading manifest v2.0-typo in quay.io/example/web: manifest unknown
  Warning  Failed     2m (x4 over 3m)    kubelet            Error: ErrImagePull
  Normal   BackOff    60s (x6 over 3m)   kubelet            Back-off pulling image "quay.io/example/web:v2.0-typo"
  Warning  Failed     60s (x6 over 3m)   kubelet            Error: ImagePullBackOff
```

> `manifest unknown` means the tag doesn't exist. Other common messages:
> - `unauthorized` or `authentication required`: a pull secret is missing
> - `no such host` or `i/o timeout`: the registry can't be reached

**Example B: container killed for using too much memory**
```bash
oc describe pod api-5d8f7b6c9-kq2xm
```
```
Containers:
  api:
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137
    Restart Count:  6
    Limits:
      memory:  128Mi
    Requests:
      memory:  64Mi
```

**Common exit codes**

| Exit code | Meaning |
|---|---|
| `0` | Ended normally |
| `1` | General application error |
| `126` | Command can't be executed (permissions) |
| `127` | Command not found |
| `137` | Killed (SIGKILL), often `OOMKilled` |
| `143` | Terminated (SIGTERM), for example during a normal shutdown |

---

## 3. Events in the project: `oc get events`

```bash
oc get events --sort-by=.lastTimestamp
```
```
LAST SEEN   TYPE      REASON             OBJECT                         MESSAGE
5m          Normal    ScalingReplicaSet  deployment/api                 Scaled up replica set api-5d8f7b6c9 to 1
5m          Normal    Scheduled          pod/api-5d8f7b6c9-kq2xm        Successfully assigned my-project/api-5d8f7b6c9-kq2xm to worker-0
4m          Normal    Pulled             pod/api-5d8f7b6c9-kq2xm        Container image "quay.io/example/api:1.0" already present on machine
2m          Warning   BackOff            pod/api-5d8f7b6c9-kq2xm        Back-off restarting failed container api in pod api-5d8f7b6c9-kq2xm
```

In all namespaces:
```bash
oc get events -A --sort-by=.lastTimestamp | tail -n 20
```

---

## 4. Events for one pod: `--field-selector involvedObject.name`

```bash
oc get events --field-selector involvedObject.name=worker-app-6b9c7d8f4-h2kxn
```
```
LAST SEEN   TYPE      REASON     OBJECT                           MESSAGE
12m         Warning   Evicted    pod/worker-app-6b9c7d8f4-h2kxn   The node was low on resource: memory. Threshold quantity: 100Mi, available: 87Mi. Container worker-app was using 1.2Gi, request is 256Mi.
12m         Normal    Killing    pod/worker-app-6b9c7d8f4-h2kxn   Stopping container worker-app
```

Find all evicted pods:
```bash
oc get pods -A | grep Evicted
```
```
my-project   worker-app-6b9c7d8f4-h2kxn   0/1     Evicted   0          45m
```

> `Evicted` with "low on resource" means the **node was under pressure**. Check it with `oc describe node <node>` (look at the Conditions) and `oc adm top nodes`. `NodeLost` means the node became unreachable.

---

## 5. Warning events only: `--field-selector type=Warning`

```bash
oc get events -A --field-selector type=Warning
```
```
NAMESPACE    LAST SEEN   TYPE      REASON             OBJECT                          MESSAGE
my-project   2m          Warning   FailedScheduling   pod/batch-job-8c7d6-xk9pq       0/3 nodes are available: 3 Insufficient cpu. preemption: 0/3 nodes are available: 3 No preemption victims found for incoming pod.
my-project   5m          Warning   BackOff            pod/api-5d8f7b6c9-kq2xm         Back-off restarting failed container api
my-project   8m          Warning   Failed             pod/web-7c9d8b6f5-p4xzt         Error: ImagePullBackOff
```

> Alerts from the monitoring stack (such as `KubePodCrashLooping` or `KubeNodeNotReady`) are shown in the web console under **Observe → Alerting**. On OpenShift Local this is not available by default.

---

## 6. Resource usage of pods and containers: `oc adm top pods`

```bash
oc adm top pods -n my-project
```
```
NAME                         CPU(cores)   MEMORY(bytes)
api-5d8f7b6c9-kq2xm          480m         126Mi
web-6f8c9d7b5-tz8wq          12m          45Mi
```

Per container:
```bash
oc adm top pods -n my-project --containers
```
```
POD                     NAME     CPU(cores)   MEMORY(bytes)
api-5d8f7b6c9-kq2xm     api      480m         126Mi
web-6f8c9d7b5-tz8wq     web      12m          45Mi
```

Compare this with the configured limits:
```bash
oc get pod api-5d8f7b6c9-kq2xm -o jsonpath='{.spec.containers[*].resources}'
```
```
{"limits":{"cpu":"500m","memory":"128Mi"},"requests":{"cpu":"100m","memory":"64Mi"}}
```

> Here `api` uses 126Mi of its 128Mi memory limit and 480m of its 500m CPU limit, so it is running into both limits.

---

## 7. Adjust resource requests and limits: `oc set resources`

```bash
oc set resources deployment/api \
  --requests=cpu=200m,memory=128Mi \
  --limits=cpu=1,memory=512Mi
```
```
deployment.apps/api resource requirements updated
```

Check the change:
```bash
oc get deployment api -o jsonpath='{.spec.template.spec.containers[0].resources}'
```
```
{"limits":{"cpu":"1","memory":"512Mi"},"requests":{"cpu":"200m","memory":"128Mi"}}
```

**Pod stuck in Pending because the CPU request is too high:**
```bash
oc describe pod batch-job-8c7d6-xk9pq | grep -A5 Events
```
```
Events:
  Type     Reason            Age   From               Message
  ----     ------            ----  ----               -------
  Warning  FailedScheduling  2m    default-scheduler  0/3 nodes are available: 3 Insufficient cpu. preemption: 0/3 nodes are available: 3 No preemption victims found for incoming pod.
```

Lower the request (or add nodes):
```bash
oc set resources deployment/batch-job --requests=cpu=500m
```

---

## 8. Force delete a stuck pod: `oc delete pod --force`

```bash
oc get pods
```
```
NAME                     READY   STATUS        RESTARTS   AGE
db-0                     1/1     Terminating   0          5d
```

```bash
oc delete pod db-0 --grace-period=0 --force
```
```
Warning: Immediate deletion does not wait for confirmation that the running resource has been terminated. The resource may continue to run on the cluster indefinitely.
pod "db-0" force deleted
```

> ⚠️ Be careful, especially with **stateful** workloads, because this can cause data loss or two copies running at once. First find the cause with `oc describe pod`, checking for a node that isn't Ready or for **finalizers**:
> ```bash
> oc get pod db-0 -o jsonpath='{.metadata.finalizers}'
> ```

---

## 9. etcd health: `etcdctl endpoint health`

```bash
oc rsh -n openshift-etcd etcd-crc etcdctl endpoint health
```
```
https://192.168.126.11:2379 is healthy: successfully committed proposal: took = 7.812ms
```

An unhealthy member:
```
https://192.168.10.13:2379 is unhealthy: failed to commit proposal: context deadline exceeded
Error: unhealthy cluster
```

Check for slow disks or long latency in the logs:
```bash
oc logs -n openshift-etcd etcd-crc -c etcd | grep -E 'took too long|slow fdatasync'
```
```
{"level":"warn","ts":"2026-12-21T17:41:12.345Z","msg":"apply request took too long","took":"412.3ms","expected-duration":"200ms"}
{"level":"warn","ts":"2026-12-21T17:41:15.678Z","msg":"slow fdatasync","took":"1.204s","expected-duration":"1s"}
```

> `slow fdatasync` points to slow **disk I/O**, the most common cause of etcd problems.

---

## 10. Test connectivity from a pod: `oc exec`

Find the IP of the target pod or service:
```bash
oc get pods -o wide
oc get svc
```
```
NAME   TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
api    ClusterIP   172.30.88.14   <none>        8080/TCP   2d
```

Test through the service name (DNS):
```bash
oc exec web-6f8c9d7b5-tz8wq -- curl -s -o /dev/null -w '%{http_code}\n' http://api:8080/health
```
```
200
```

A failed connection:
```bash
oc exec web-6f8c9d7b5-tz8wq -- curl -s -m 5 http://api:8080/health
```
```
command terminated with exit code 28
```
*(exit code 28 means a timeout, often caused by a network policy)*

Test DNS and an external endpoint:
```bash
oc exec web-6f8c9d7b5-tz8wq -- getent hosts api.my-project.svc.cluster.local
```
```
172.30.88.14    api.my-project.svc.cluster.local
```
```bash
oc exec web-6f8c9d7b5-tz8wq -- curl -sI https://quay.io | head -n 1
```
```
HTTP/2 200
```

> Many images don't include `ping`, `traceroute` or `telnet`. In that case, start a temporary debug pod that has the tools:
> ```bash
> oc debug deployment/web
> ```
> or test from a node:
> ```bash
> oc debug node/worker-0
> ```

---

## 11. Check network policies: `oc get networkpolicy`

```bash
oc get networkpolicy
```
```
NAME               POD-SELECTOR     AGE
deny-all           <none>           1h
allow-from-web     app=api          1h
```

```bash
oc describe networkpolicy allow-from-web
```
```
Name:         allow-from-web
Namespace:    my-project
Spec:
  PodSelector:     app=api
  Allowing ingress traffic:
    To Port: 8080/TCP
    From:
      PodSelector: app=frontend
  Not affecting egress traffic
  Policy Types: Ingress
```

> Traffic is only allowed from pods labeled `app=frontend`. If the `web` pod has the label `app=web`, it is blocked, which explains the timeout in step 10. Check the labels with `oc get pods --show-labels`.

---

## Demo: pod stuck in Pending because of a node selector

### 12. Show node labels: `oc get nodes --show-labels`

```bash
oc get nodes --show-labels
```
```
NAME   STATUS   ROLES                         AGE   VERSION           LABELS
crc    Ready    control-plane,master,worker   45d   v1.29.5+29c95f3   beta.kubernetes.io/arch=amd64,kubernetes.io/hostname=crc,kubernetes.io/os=linux,node-role.kubernetes.io/master=,node-role.kubernetes.io/worker=,...
```

Check for a specific label:
```bash
oc get nodes -l node-name=crc
```
```
No resources found
```

### 14. Set a node selector on a deployment: `oc patch`

```bash
oc new-project scheduling-demo
oc new-app --name=selector-demo --image=docker.io/nginxinc/nginx-unprivileged
```
```
...
    deployment.apps "selector-demo" created
    service "selector-demo" created
--> Success
```

```bash
oc patch deployment selector-demo \
  -p '{"spec":{"template":{"spec":{"nodeSelector":{"node-name":"crc"}}}}}'
```
```
deployment.apps/selector-demo patched
```

Check the pods:
```bash
oc get pods
```
```
NAME                             READY   STATUS    RESTARTS   AGE
selector-demo-7b8c9d6f5-wq2zl    0/1     Pending   0          20s
```

Find the reason:
```bash
oc describe pod selector-demo-7b8c9d6f5-wq2zl
```
```
...
Node-Selectors:              node-name=crc
...
Events:
  Type     Reason            Age   From               Message
  ----     ------            ----  ----               -------
  Warning  FailedScheduling  20s   default-scheduler  0/1 nodes are available: 1 node(s) didn't match Pod's node affinity/selector. preemption: 0/1 nodes are available: 1 Preemption is not helpful for scheduling.
```

### 13. Fix it by adding the node label: `oc label node`

```bash
oc login -u kubeadmin -p <password> https://api.crc.testing:6443
oc label node crc node-name=crc
```
```
node/crc labeled
```

```bash
oc get pods -n scheduling-demo
```
```
NAME                             READY   STATUS    RESTARTS   AGE
selector-demo-7b8c9d6f5-wq2zl    1/1     Running   0          2m
```

**Other fix: remove the node selector from the deployment**
```bash
oc patch deployment selector-demo --type=json \
  -p '[{"op":"remove","path":"/spec/template/spec/nodeSelector"}]'
```
```
deployment.apps/selector-demo patched
```

**Clean up: remove the label from the node again**
```bash
oc label node crc node-name-
```
```
node/crc unlabeled
```

> Labeling nodes needs **cluster-admin** rights. As `developer`, you can only change the deployment.

---

## Common pod states and where to look

| Status | Likely cause | First command |
|---|---|---|
| `Pending` | Not enough resources, node selector or affinity, taints, PVC not bound | `oc describe pod` → Events |
| `ErrImagePull` / `ImagePullBackOff` | Wrong image name or tag, missing pull secret, registry can't be reached | `oc describe pod` → Events |
| `CrashLoopBackOff` | Application error, missing configuration, permissions | `oc logs <pod> --previous` |
| `OOMKilled` (exit code 137) | Memory limit too low | `oc describe pod` + `oc adm top pods` |
| `Evicted` | Node under pressure (memory or disk) | `oc get events` + `oc describe node` |
| `Terminating` (stuck) | Node not Ready, finalizers, runtime problem | `oc describe pod`; as a last resort `--force` |

---

### Exam tip

For any failing pod, use the same three steps: **status → events → logs**.
```bash
oc get pods
oc describe pod <pod>        # read the Events at the bottom
oc logs <pod> [--previous]
```
If the pod is `Pending`, the answer is almost always in the `FailedScheduling` event.
