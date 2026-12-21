# Using the OpenShift Product Documentation

## Summary

This lesson covers where to find information about OpenShift, both on the web and in the CLI:

- **Web documentation:** The official Red Hat OpenShift Container Platform documentation is at **docs.openshift.com** (it may now redirect to **docs.redhat.com**). Choose your **OCP version** from the drop-down first. The menu on the left is organized by topic:
  - Getting started, architecture, installation and post-installation configuration
  - Applications, operators, images, networking and storage
  - Monitoring, logging, security, and backup and restore
- **Example workflow, deploying an app:** Go to **Developer activities**. Open **Working with projects** to create a project (web console or CLI), then open **Creating applications using the Developer perspective** (quick starts, importing code, or deploying from a container image). Reuse and adapt the sample YAML. Make a note of best practices and pitfalls as you read.
- **Documentation in the CLI:**
  - `oc help <command>`, `oc <command> --help` and `oc <command> -h` show the usage, options and examples of a command.
  - `oc version` shows the client and cluster versions, so you can pick the matching documentation.
  - `oc explain <resource>` documents the fields of a resource type, such as pods or services.

---

## Command list

| # | Purpose | Command |
|---|---|---|
| 1 | General help (all commands by category) | `oc help` |
| 2 | Help for a specific command | `oc help <command>` |
| 3 | Same help, as a flag | `oc <command> --help` / `oc <command> -h` |
| 4 | Help for a subcommand | `oc <command> <subcommand> -h` |
| 5 | Client and cluster versions | `oc version` |
| 6 | Documentation for a resource type | `oc explain <resource>` |
| 7 | Documentation for a specific field | `oc explain <resource>.<field>.<field>` |
| 8 | All fields of a resource as a tree | `oc explain <resource> --recursive` |
| 9 | List the resource types you can explain | `oc api-resources` |

---

# Examples with sample output

> The output below is shortened and its details depend on your `oc` version.

---

## 1. General help: `oc help`

```bash
oc help
```
```
OpenShift Client

This client helps you develop, build, deploy, and run your applications on any
OpenShift or Kubernetes cluster. It also includes the administrative
commands for managing a cluster under the 'adm' subcommand.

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
  new-build       Create a new build configuration
  start-build     Start a new build
  ...

Application Management Commands:
  create          Create a resource from a file or from stdin
  apply           Apply a configuration to a resource by file name or stdin
  get             Display one or many resources
  set             Commands that help set specific features on objects
  ...

Troubleshooting and Debugging Commands:
  logs            Print the logs for a container in a pod
  rsh             Start a shell session in a container
  debug           Launch a new instance of a pod for debugging
  describe        Show details of a specific resource or group of resources
  ...

Advanced Commands:
  adm             Tools for managing a cluster
  ...

Use "oc <command> --help" for more information about a given command.
```

---

## 2. Help for a specific command: `oc help <command>`

```bash
oc help create
```
```
Create a resource from a file or from stdin.

 JSON and YAML formats are accepted.

Examples:
  # Create a pod using the data in pod.json
  oc create -f ./pod.json

  # Create a pod based on the JSON passed into stdin
  cat pod.json | oc create -f -

  # Edit the data in registry.yaml in JSON then create the resource using the edited data
  oc create -f registry.yaml --edit -o json

Available Commands:
  build                 Create a new build
  clusterresourcequota  Create a cluster resource quota
  clusterrole           Create a cluster role
  clusterrolebinding    Create a cluster role binding for a particular cluster role
  configmap             Create a config map from a local file, directory or literal value
  cronjob               Create a cron job with the specified name
  deployment            Create a deployment with the specified name
  ...

Options:
    --dry-run='none':
    -f, --filename=[]:
    -o, --output='':
    --save-config=false:
...

Usage:
  oc create -f FILENAME [options]
```

---

## 3. The same help, as a flag: `--help` / `-h`

```bash
oc new-app -h
```
```
Create a new application by specifying source code, templates, and/or images.

 This command will try to build up the components of an application using images, templates, or code that has a public
repository. It will look up the images on the local container storage (if available), a container image registry, an
integrated image stream, or stored templates.

Examples:
  # List all local templates and image streams that can be used to create an app
  oc new-app --list

  # Create an application based on the source code in the current git repository (with a public remote) and a container image
  oc new-app . --image=registry/repo/langimage

  # Create an application myapp with Docker based build strategy expecting binary input
  oc new-app --strategy=docker --binary --name myapp

  # Use the public container registry MySQL image to create an app. Generated artifacts will be labeled with db=mysql
  oc new-app mysql MYSQL_USER=user MYSQL_PASSWORD=pass MYSQL_DATABASE=testdb -l db=mysql

  # Create an application from a remote repository using its beta4 branch
  oc new-app https://github.com/openshift/ruby-hello-world#beta4
  ...

Options:
    --as-deployment-config=false:
    -e, --env=[]:
    --image=[]:
    -l, --labels='':
    --name='':
    -p, --param=[]:
    --strategy=:
    --template=[]:
...
```

`oc help new-app`, `oc new-app --help` and `oc new-app -h` all print the same text.

> **Tip:** Every help page has an **Examples** section near the top, which is often the quickest way to get the syntax right:
> ```bash
> oc new-app -h | grep -A30 Examples
> ```

---

## 4. Help for a subcommand: `oc <command> <subcommand> -h`

```bash
oc create configmap -h
```
```
Create a config map based on a file, directory, or specified literal value.

Examples:
  # Create a new config map named my-config based on folder bar
  oc create configmap my-config --from-file=path/to/bar

  # Create a new config map named my-config with specified keys instead of file basenames on disk
  oc create configmap my-config --from-file=key1=/path/to/bar/file1.txt --from-file=key2=/path/to/bar/file2.txt

  # Create a new config map named my-config with key1=config1 and key2=config2
  oc create configmap my-config --from-literal=key1=config1 --from-literal=key2=config2
...
Usage:
  oc create configmap NAME [--from-file=[key=]source] [--from-literal=key1=value1] [--dry-run=server|client|none] [options]
```

```bash
oc adm policy add-role-to-user -h
```
```
Add a role to users or service accounts for the current project.
...
Examples:
  # Add the 'view' role to user1 for the current project
  oc adm policy add-role-to-user view user1

  # Add the 'edit' role to serviceaccount1 for the current project
  oc adm policy add-role-to-user edit -z serviceaccount1
...
```

---

## 5. Client and cluster versions: `oc version`

```bash
oc version
```
```
Client Version: 4.16.0
Kustomize Version: v5.0.4-0.20230601165947-6ce0bf390ce3
Server Version: 4.16.0
Kubernetes Version: v1.29.5+29c95f3
```

Client version only (works without a cluster connection):
```bash
oc version --client
```
```
Client Version: 4.16.0
Kustomize Version: v5.0.4-0.20230601165947-6ce0bf390ce3
```

> Use the **Server Version** to choose the right version in the documentation drop-down.

---

## 6. Documentation for a resource type: `oc explain <resource>`

```bash
oc explain pod
```
```
KIND:       Pod
VERSION:    v1

DESCRIPTION:
    Pod is a collection of containers that can run on a host. This resource is
    created by clients and scheduled onto hosts.

FIELDS:
  apiVersion	<string>
    APIVersion defines the versioned schema of this representation of an
    object.

  kind	<string>
    Kind is a string value representing the REST resource this object
    represents.

  metadata	<ObjectMeta>
    Standard object's metadata.

  spec	<PodSpec>
    Specification of the desired behavior of the pod.

  status	<PodStatus>
    Most recently observed status of the pod.
```

```bash
oc explain route
```
```
GROUP:      route.openshift.io
KIND:       Route
VERSION:    v1

DESCRIPTION:
    A route allows developers to expose services through an HTTP(S) aware load
    balancing and proxy layer via a public DNS entry. ...
```

---

## 7. Documentation for a specific field: `oc explain <resource>.<field>`

```bash
oc explain pod.spec.containers.resources
```
```
KIND:       Pod
VERSION:    v1

FIELD: resources <ResourceRequirements>

DESCRIPTION:
    Compute Resources required by this container. Cannot be updated.

FIELDS:
  claims	<[]ResourceClaim>
    Claims lists the names of resources, defined in spec.resourceClaims, that
    are used by this container.

  limits	<map[string]Quantity>
    Limits describes the maximum amount of compute resources allowed.

  requests	<map[string]Quantity>
    Requests describes the minimum amount of compute resources required.
```

```bash
oc explain deployment.spec.template.spec.nodeSelector
```
```
GROUP:      apps
KIND:       Deployment
VERSION:    v1

FIELD: nodeSelector <map[string]string>

DESCRIPTION:
    NodeSelector is a selector which must be true for the pod to fit on a node.
    Selector which must match a node's labels for the pod to be scheduled on
    that node.
```

---

## 8. All fields as a tree: `oc explain --recursive`

```bash
oc explain deployment.spec.strategy --recursive
```
```
GROUP:      apps
KIND:       Deployment
VERSION:    v1

FIELD: strategy <DeploymentStrategy>

DESCRIPTION:
    The deployment strategy to use to replace existing pods with new ones.

FIELDS:
  rollingUpdate	<RollingUpdateDeployment>
    maxSurge	<IntOrString>
    maxUnavailable	<IntOrString>
  type	<string>
```

> **Tip:** This is useful when you are writing YAML and need the exact field names and indentation:
> ```bash
> oc explain pod.spec --recursive | grep -i toleration -A6
> ```

---

## 9. List the resource types you can explain: `oc api-resources`

```bash
oc api-resources | grep -iE '^NAME|route|quota'
```
```
NAME                     SHORTNAMES   APIVERSION                      NAMESPACED   KIND
resourcequotas           quota        v1                              true         ResourceQuota
appliedclusterresourcequotas          quota.openshift.io/v1           true         AppliedClusterResourceQuota
clusterresourcequotas    clusterquota quota.openshift.io/v1           false        ClusterResourceQuota
routes                                route.openshift.io/v1           true         Route
```

Then explain one of them:
```bash
oc explain resourcequota.spec
```

---

## Web documentation: where to find things

| Need | Where to look |
|---|---|
| New to OpenShift | **Getting started** |
| How the platform works | **Architecture** |
| Installing or configuring the cluster | **Installing**, **Postinstallation configuration** |
| Projects and deploying apps | **Building applications** → *Working with projects*, *Creating applications using the Developer perspective* |
| Users, roles, SCCs, certificates | **Authentication and authorization**, **Security and compliance** |
| Routes, network policies, ingress | **Networking** |
| PVs, PVCs, storage classes | **Storage** |
| Cluster or app metrics and alerts | **Monitoring** |
| Logs | **Logging** |
| Backups and etcd | **Backup and restore** |
| Operators | **Operators** |

**Steps from the lesson:**
1. Open the documentation and choose your **OCP version**.
2. Create the project using **Working with projects**.
3. Deploy the app using **Creating applications using the Developer perspective**.
4. Copy and adapt the sample YAML to your use case.

---

### Exam tip

When you're not sure of a command or field, work through the built-in help in this order:
```bash
oc <command> -h                      # syntax and examples
oc explain <resource>.<field>        # YAML field names and meaning
oc create <kind> ... --dry-run=client -o yaml   # generate a starting YAML file
```
The web documentation may also be available during the exam, but the CLI help is usually faster. Check the current EX280 exam objectives to see exactly what's provided.
