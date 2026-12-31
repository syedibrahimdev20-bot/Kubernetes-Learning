## Day 1 – Kubernetes Architecture and Pods

### Concepts

#### What is Kubernetes?

Kubernetes (K8s) is an open-source platform that deploys, scales and manages containerized applications. You declare the **desired state** ("run 3 copies of my frontend"), and Kubernetes keeps working to make the **actual state** match it.

#### Why do we need it?

Docker can run a container. In production you also need to restart failed containers, place them across machines, scale them, release new versions safely and let them find each other. Kubernetes automates this.

*Real-world example:* during a sale, a shop scales its web tier from 3 replicas to 10. If one server fails, the replicas are recreated on healthy servers.

#### Container orchestration

| Task | What the orchestrator does |
|---|---|
| Scheduling | Chooses a node for each workload |
| Self-healing | Restarts or replaces failed containers |
| Scaling | Adds or removes replicas |
| Networking | Gives stable addresses and name resolution |
| Releases | Rolls out and rolls back versions |
| Configuration | Injects settings and credentials |

#### Architecture

A cluster has a **control plane** that makes decisions and **worker nodes** that run applications. Docker Desktop's default single-node cluster runs both on one node.

```mermaid
flowchart TB
    U[kubectl] --> API
    subgraph CP[Control Plane]
        API[API Server] <--> ETCD[(etcd)]
        SCH[Scheduler] --> API
        CM[Controller Manager] --> API
    end
    subgraph N[Worker Node]
        KL[Kubelet] --> CR[Container Runtime]
        CR --> P[Pods]
        KP[Kube-proxy] --> P
    end
    KL --> API
    KP --> API
```

**Control plane**

| Component | Role |
|---|---|
| API Server | Front door of the cluster. Authenticates, authorizes and validates every request |
| etcd | Key-value store holding all cluster state. Back it up in real clusters |
| Scheduler | Picks a node for unscheduled Pods using resource requests, affinity, taints and more |
| Controller Manager | Runs control loops that correct drift, such as a missing replica |

**Worker node**

| Component | Role |
|---|---|
| Kubelet | Agent that ensures the containers of assigned Pods are running, and reports status |
| Kube-proxy | Programs network rules so Service traffic reaches Pods. Some network plugins replace it |
| Container Runtime | Pulls images and runs containers through the CRI, for example containerd |

Images built with Docker are standard OCI images, so other runtimes such as containerd can run them.

**What happens on `kubectl apply`:** the API Server validates the object and stores it in etcd. Controllers create the required Pods, the Scheduler assigns a node, and that node's Kubelet asks the runtime to start the containers.

#### What is a Pod?

A Pod is the smallest deployable unit. It holds one or more containers that share an IP address, port space and volumes. Most Pods hold one application container. Extra "sidecar" containers handle jobs such as log shipping.

#### Pod lifecycle

| Phase | Meaning |
|---|---|
| Pending | Accepted, but not fully started (waiting for scheduling or image pull) |
| Running | Bound to a node, with at least one container running or starting |
| Succeeded | All containers exited successfully |
| Failed | All containers stopped and at least one failed |
| Unknown | State cannot be determined, often a node communication problem |

`CrashLoopBackOff` and `ImagePullBackOff` are container waiting reasons, not Pod phases. `Running` does not mean ready: check the `READY` column.

#### Imperative vs declarative

| | Imperative | Declarative |
|---|---|---|
| Style | "Do this now" | "This is the desired state" |
| Example | `kubectl run` | `kubectl apply -f pod.yaml` |
| Version control | Hard to track | YAML lives in Git |
| Best for | Learning, quick tests | Team and production work |

### Demonstrations

#### Create a Pod imperatively

```powershell
kubectl run frontend-pod --image=ibrahimdevops02/task-manager-app:v1 --port=5173
```

`run` creates a single Pod, `--image` selects the container image and `--port` records the port the container uses.

#### Create a Pod from YAML

Delete the first Pod (`kubectl delete pod frontend-pod`), then save this as `k8s/pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: frontend-pod
  labels:
    app: frontend-pod
spec:
  containers:
    - name: frontend
      image: ibrahimdevops02/task-manager-app:v1
      ports:
        - containerPort: 5173
```

| Field | Meaning |
|---|---|
| `apiVersion`, `kind` | Which type of object this is |
| `metadata` | Name and labels |
| `spec.containers` | What to run |

```powershell
kubectl apply -f k8s/pod.yaml    # create or update from the file
```

#### View, describe, debug and delete

```powershell
kubectl get pods                      # status and restart count
kubectl get pods -o wide              # adds Pod IP and node
kubectl describe pod frontend-pod     # configuration and Events (read these first)
kubectl logs frontend-pod             # application output
kubectl logs frontend-pod --previous  # output of the last crashed container
kubectl exec -it frontend-pod -- sh   # shell inside the container (if it has one)
kubectl port-forward pod/frontend-pod 5173:5173   # open http://localhost:5173; Ctrl+C stops
kubectl delete pod frontend-pod       # a standalone Pod is not recreated
```

Example output:

```text
NAME           READY   STATUS    RESTARTS   AGE
frontend-pod   1/1     Running   0          25s
```

#### Common errors

| Symptom | What to check |
|---|---|
| `ImagePullBackOff` | Image name, tag and registry access, shown in `describe` Events |
| `CrashLoopBackOff` | `logs --previous` for the application error |
| `AlreadyExists` | A Pod with that name exists. Delete it or choose another name |

---
