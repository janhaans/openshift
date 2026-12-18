# OpenShift Container Platform
OCP documentation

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
