# OpenShift Container Platform
OCP documentation

## Managing OCP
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
