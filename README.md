# Hybrid AI Lab (Part 2): Beating LLM Cold Starts and Optimizing On-Demand GPU Workflows with an In-Cluster OCI Registry

In [Part 1](https://medium.com/@ikkvitgdrscat/hybrid-ai-lab-bridging-kind-cilium-bgp-and-a-remote-gpu-node-for-kubeai-with-containerlab-9562f504ccea?sharedUserId=ikkvitgdrscat), we engineered a hybrid AI lab: lightweight KinD running locally, Cilium BGP peering with an FRR Top-of-Rack router, and an on-demand remote GPU node connected via an encrypted Layer 3 SSH tunnel.

Now, let's step into the real-world operational lifecycle.

In modern ML engineering, dedicated GPU compute is strictly ephemeral. You provision an on-demand instance when compute is required, run your inference or fine-tuning workloads, and shut the instance down when the task is finished.

This brings us to a fundamental architectural requirement: **How does our hybrid cluster behave when the GPU node is absent, and how do we resurrect workloads seamlessly the moment compute comes back online?**

*****

## Step 0: The Ephemeral Node Lifecycle (Surviving `NotReady` Seamlessly)

The core architectural advantage of our testbed is the clean separation of concerns: **cluster state and control logic remain persistent locally, while dedicated compute is attached on demand:**
- **Local Fabric (KinD + Containerlab):** Runs persistently on your local workstation. All Kubernetes state, CRDs, Helm releases, Cilium BGP policies, Gateway API rules, and KubeAI configurations remain intact.
- **Remote GPU Node:** Treated strictly as stateless, ephemeral compute.

**1. What Happens When the GPU VM Is Shut Down?**

When you power off or destroy your remote VM at the end of a session, **you do not need to delete the node from Kubernetes.**

Once the machine goes offline, the kubelet heartbeat simply expires, and the node transitions into the `NotReady` state:

```bash
kubectl get nodes
```
```text
NAME                STATUS     ROLES           AGE   VERSION
remote              NotReady   <none>          12h   v1.37.2
tun-control-plane   Ready      control-plane   24h   v1.37.0
tun-worker          Ready      <none>          24h   v1.37.0
tun-worker2         Ready      <none>          24h   v1.37.0
```
Now inspect the inference workloads:

```bash
kubectl -n kubeai-operator get pods
```
```text
NAME                     READY   STATUS    RESTARTS   AGE
kubeai-5bf56d5b7-vkjp4   0/1     Pending   0          16h
kubeai-open-webui-0      1/1     Running   0          84m
```

Notice the graceful breakdown across our pods:
- **OpenWebUI remains `Running`:** It sits reliably on our local KinD worker node (`tun-worker`), ready to serve the web interface.
- **Both the KubeAI operator and the model engine pods enter `Pending`:** Because our KubeAI installation was configured with `nodeSelector.gpu: "true"`, both the controller manager and the model runners are anchored to the GPU node. They sit comfortably in `Pending`, waiting for the node to rejoin.
**2. State Retention via Declarative Node Labels (`gpu=true`)**

Keeping the `remote` node object registered in Kubernetes preserves the entire operational context:

1. **Metadata Persists in etcd:** The `remote` node retains its `gpu=true` label, resource allocations, and annotations.
2. **Scheduler Protection:** None of our local KinD nodes possess the `gpu=true` label (and our monitoring worker `tun-worker2` has a dedicated `NoSchedule` taint). The scheduler will never accidentally schedule heavy model workloads on local development hardware.
3. **Instant Re-activation:** The moment a new VM is provisioned and our automated playbooks rejoin the cluster using `--node-name remote`, the kubelet checks in. The node immediately flips back to `Ready`, and Kubernetes automatically schedules the `Pending` model pods without manual intervention.

*****

**The Operational Challenge: Minimizing Provisioning Latency**

While Kubernetes handles the node lifecycle gracefully, a major bottleneck appears the moment a fresh GPU node joins:

- Downloading large base containers (`llama.cpp`, CUDA runtimes) and pulling a 20+ GB model from public hubs over standard internet connections can take **15 to 30 minutes**.
- During this entire window, the GPU hardware sits at **0% utilization**, blocked strictly by network I/O.
- External API rate limits or CDN throttling introduce unpredictable cold-start latency.

To achieve fast turnaround times, we need a workflow where **all artifacts are staged locally before compute is attached**, allowing the model to stream directly at line speed the moment the node comes online.

*****

## Step 1: Pre-Configuring KinD for Hybrid Peering & Registry Mirrors

To support our on-demand workflow and in-cluster model distribution, our local KinD environment requires three specific adjustments before we spin it up:

1. **Multi-Subnet API Server Trust:** The API server must trust incoming connections traversing internal tunnel and BGP interfaces.
2. **Static In-Cluster Registry Resolution:** Container runtimes inside KinD must resolve our in-cluster registry via a static endpoint without certificate friction.
3. **Dedicated Monitoring Node:** Observability tools must be isolated so they don't compete with model delivery services.

**1. The Tailored KinD Topology Manifest**

Here is our updated `infrastructure/kind/clab-kind.yaml`:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4 
networking:
  disableDefaultCNI: true
  kubeProxyMode: "none"

kubeadmConfigPatches:
  - |
    kind: ClusterConfiguration
    apiServer:
      certSANs:
        - "192.168.11.2"
        - "192.168.14.1"
        - "192.168.14.2"

containerdConfigPatches:
- |-
  [plugins."io.containerd.grpc.v1.cri".registry.mirrors."registry-local.registryns.svc.cluster.local:5000"]
    endpoint = ["http://10.96.100.100:5000"]

nodes:
- role: control-plane

- role: worker

- role: worker
  kubeadmConfigPatches:
    - |
      kind: JoinConfiguration
      nodeRegistration:
        kubeletExtraArgs:
          node-labels: "monitoring=yesnaff"
          register-with-taints: "monitoring=yestaint:NoSchedule"
```

👉 View manifest: [infrastructure/kind/clab-kind.yaml](https://github.com/konstantforever/clab-gpu-cache/blob/main/infrastructure/kind/clab-kind.yaml)

**2. Why These Specific Patches Matter:**

- **Eliminating TLS Handshake Errors (`certSANs`):**  
  By default, KinD only signs API server certificates for internal Docker subnets (`172.x.x.x`), `localhost`, and `kubernetes.default.svc`. When our remote GPU host connects across the L3 BGP network (`192.168.11.2`) or through the tunnel endpoints (`192.168.14.1`, `192.168.14.2`), `kubeadm` will reject the connection with an `x509: certificate is valid for..., not 192.168.11.2` error. Pre-populating these IPs in `apiServer.certSANs` guarantees seamless TLS validation.
- **Static ClusterIP Mirroring for containerd:**  
  We patch containerd across our KinD nodes with an explicit mirror directive:
  ```toml
  [plugins."io.containerd.grpc.v1.cri".registry.mirrors."registry-local.registryns.svc.cluster.local:5000"]
    endpoint = ["http://10.96.100.100:5000"]
  ```
  Any pod running inside KinD pulling from `registry-local.registryns.svc.cluster.local:5000` routes directly to the static virtual IP `10.96.100.100:5000` over plain HTTP, avoiding split-brain DNS or certificate friction.
- **Node Specialization & Isolation:**  
  Our KinD topology intentionally splits worker duties:
  - `tun-control-plane`: Manages Kubernetes cluster state and scheduling.
  - `tun-worker`: Hosts our model ingestion registry (`registry-local`) and control components.
  - `tun-worker2`: Explicitly labeled (`monitoring=yesnaff`) and tainted with `monitoring=yestaint:NoSchedule`. This isolates observability tools (Prometheus, Grafana, exporters) from interfering with our model delivery pipeline.

*****

## Step 2: Deploying the Dual-Registry Architecture (Shared S3 Backend)

Instead of running a single registry and funneling multi-gigabyte models across our L3 SSH tunnel, we deploy a **symmetric dual-registry pattern** backed by a shared S3-compatible object storage:

- **`registry-local` (on KinD):** Bound to local workers (`gpu NotIn: ["true"]`), exposed via static `clusterIP: 10.96.100.100` and `NodePort: 30500`. This acts as our **ingestion endpoint** for pushing images and models from our local workstation.
- **`registry` (on Remote GPU Node):** Pinned to the GPU host (`gpu In: ["true"]`), bound to `hostPort: 5000`, and using `internalTrafficPolicy: Local`. This acts as a **local read accelerator** for KubeAI.

**1. Create Namespace & S3 Credentials Secret**

First, create the dedicated namespace and register your S3 credentials:

```bash
kubectl create ns registryns

kubectl -n registryns create secret generic registry-s3-secret \
  --from-literal=S3_ACCESS_KEY="YOUR_S3_ACCESS_KEY" \
  --from-literal=S3_SECRET_KEY="YOUR_S3_SECRET_KEY" \
  --from-literal=REGISTRY_STORAGE_S3_REGIONENDPOINT="https://s3.your-region.example.com" \
  --from-literal=REGISTRY_STORAGE_S3_BUCKET="your-bucket-name"
```

**2. Key Architecture Settings Under the Hood**

Before applying our manifests, let's highlight the three critical parameters configured across our registry tier:

- **S3 Direct Downloads (HTTP 307 Redirect):**  
  In `01-configmap.yaml`, setting `storage.redirect.disable: false` instructs the registry to return an HTTP 307 Temporary Redirect with a pre-signed S3 URL whenever a layer is requested. The registry container never proxies the multi-gigabyte files through itself—clients stream layers directly from Object Storage at physical link speed.
- **100 MiB S3 Chunk Sizing:**  
  In both registry deployments, we configure `REGISTRY_STORAGE_S3_CHUNKSIZE: "104857600"`. Standard 5 MiB chunks cause connection timeouts and hit S3 multipart 10,000-part limits when handling 20–50 GB models.
- **Zero Tunnel Overhead (`internalTrafficPolicy: Local`):**  
  In `03-registry.yaml`, the service combines `hostPort: 5000` with `internalTrafficPolicy: Local`. When pods on the remote GPU node request images from `registry.registryns.svc.cluster.local:5000`, traffic routes locally on the host (`127.0.0.1:5000`), completely bypassing the encrypted L3 SSH tunnel (`tun0`).

👉 View manifests: [infrastructure/registry/manifests/](https://github.com/konstantforever/clab-gpu-cache/blob/main/infrastructure/registry/manifests)
- `00-namespace.yaml`: Dedicated `registryns` namespace.
- `01-configmap.yaml`: Registry configuration with HTTP 307 S3 redirects enabled.
- `02-registry-local.yaml`: Ingestion registry on KinD workers with NodePort 30500.
- `03-registry.yaml`: Accelerator registry for the GPU node with `hostPort: 5000`.

**3. Apply the Registry Tier**

Apply the entire directory in a single command:
```bash
kubectl apply -f infrastructure/registry/manifests/
```
*(Note: The GPU registry pod will naturally remain in the `Pending` state until our remote GPU node is attached).*

*****

## Step 3: Staging Engine Images & Packaging Models with Crane

To decouple compute provisioning from network I/O, we prepare all heavy artifacts upfront on our local machine. We push both the CUDA inference engine container and our quantized LLM weights directly to `registry-local` via NodePort `30500`.

**1. Mirroring the Inference Engine Image**

KubeAI will run our model using the official CUDA-accelerated `llama.cpp` server. Instead of forcing the remote GPU node to pull this multi-gigabyte container from GitHub Container Registry (GHCR) during startup, we mirror it into our private S3 registry using Google's [crane](https://github.com/google/go-containerregistry/tree/main/cmd/crane):

```bash
crane copy ghcr.io/ggml-org/llama.cpp:server-cuda-b13360 \
  tun-worker:30500/ggml-org/llama.cpp:server-cuda-b13360 \
  --insecure
```

`registry-local` chunks the container image into 100 MiB parts and stores the layers directly in our S3 bucket.

**2. Downloading the Quantized Model Weights**

We will serve **Qwen3-Coder-30B** (A3B Instruct), an advanced coding model quantized to GGUF (`UD-Q4_K_XL`, ~20 GB). Download only the required GGUF file using the Hugging Face CLI:

```bash
hf download unsloth/Qwen3-Coder-30B-A3B-Instruct-GGUF \
  --include "Qwen3-Coder-30B-A3B-Instruct-UD-Q4_K_XL.gguf" \
  --local-dir ./qwen3-coder-30b
```

**3. Packaging the GGUF Weight as an OCI Layer on the Fly**

Instead of building a heavyweight Dockerfile or writing multi-gigabyte archive files to your disk, we use `crane append` combined with a streaming UNIX process substitution pipe:

```bash
crane append \
  -f <(tar -cf - -C ./qwen3-coder-30b Qwen3-Coder-30B-A3B-Instruct-UD-Q4_K_XL.gguf) \
  -t tun-worker:30500/models/qwen3-coder-30b-a3b-instruct:ud-q4-k-xl \
  --oci-empty-base \
  --insecure
```

**What Makes This Command Powerful:**
- **Zero Intermediate Disk Footprint:** `<(tar -cf - ...)` uses Bash process substitution to stream the archive through an anonymous UNIX pipe directly into crane's memory buffer. You never write a duplicate 20 GB `.tar` file to disk.
- **Pure OCI Artifact (`--oci-empty-base`):** Rather than inheriting Debian or Ubuntu root filesystems, the model image starts from an empty `scratch` manifest, containing only our raw model weight layer and metadata.
- **Chunked S3 Streaming:** `crane` streams the layer to `tun-worker:30500`, which immediately uploads it to S3 in parallel 100 MiB multipart parts.

At this stage, our Object Storage holds both the runtime engine and the model weights. Our assets are fully prepared and ready for distribution.

*****

## Step 4: Two-Phase Node Onboarding: From Raw VM to Cluster Member

While preparing container images and model layers is handled entirely offline, bringing a fresh cloud GPU node into our private fabric follows a deliberate **two-phase semi-automated onboarding process**.

> 💡 **Prerequisite Note on GPU Drivers:**  
> We assume your cloud GPU virtual machine comes with the NVIDIA proprietary drivers and CUDA runtime pre-installed (which is standard practice across cloud providers offering GPU templates where `nvidia-smi` works immediately upon first login). Our playbook solely configures the container runtime layer (`nvidia-container-toolkit`, containerd integration, and CDI specification generation), avoiding slow driver compilations and host reboots.

*(Note on Timing: The entire sequence—from powering on a fresh Ubuntu GPU VM, running these two onboarding phases, to serving the first token from our 30B model in KubeAI—takes approximately 15 minutes total).*

**Phase 1: Host Preparation & Mandatory Tunnel Reconfiguration**

When a new cloud instance boots, its SSH daemon does not yet permit raw Layer 3 tunneling, and the virtual network interface does not exist.

First, trigger the baseline setup playbook inside the `clab-bgp-frr-vpn-gateway` container to tune the host's kernel, set MTU (1380), adjust `rp_filter`, and enable `PermitTunnel yes` in `sshd`:

```bash
docker exec -it clab-bgp-frr-vpn-gateway sh -c \
  'ansible-playbook -i "${VPN_IP}," \
   -u "${VPN_USER}" \
   --private-key /root/.ssh/soctl \
   -e "ansible_port=${VPN_PORT}" \
   --ssh-common-args="-o StrictHostKeyChecking=no" \
   --become /ansible/setup_ssh.yml'
```

**⚠️ The Mandatory Step: Reconfigure Containerlab**  
Now that the remote host is prepared to accept SSH tunnels, you must reconfigure the Containerlab networking tier:
```bash
clab deploy -t clab-net.yaml --reconfigure
```

**Why `--reconfigure` is non-negotiable:**  
Containerlab restarts the `vpn-gateway` container, which spawns the persistent `autossh` daemon, establishes the Layer 3 point-to-point interface (`tun0`), and immediately initiates BGP peering with the Top-of-Rack router.

*(Optional sanity check: verify direct tunnel reachability to the KinD API server):*
```bash
# Executed on the remote GPU host
curl -k https://192.168.11.2:6443/version
```

**Phase 2: Bootstrapping Kubernetes, Containerd & NVIDIA CDI**

With the encrypted L3 underlay established and BGP routes exchanged, we bootstrap the Kubernetes worker stack.

Instead of copying tokens by hand, we generate a fresh `kubeadm` join token on `tun-control-plane` and pipe it directly into our second playbook (`setup-k8s-worker.yml`) in a single composite pipeline:

```bash
read -r _ _ _ _ K8S_TOKEN _ K8S_HASH <<< $(docker exec tun-control-plane kubeadm token create --print-join-command) && \
docker exec -it clab-bgp-frr-vpn-gateway sh -c "
  ansible-playbook -i \"\${VPN_IP},\" \
    -u \"\${VPN_USER}\" \
    --become \
    --private-key /root/.ssh/soctl \
    --ssh-common-args=\"-o StrictHostKeyChecking=no\" \
    -e \"ansible_port=\${VPN_PORT}\" \
    -e \"token=${K8S_TOKEN}\" \
    -e \"hash=${K8S_HASH}\" \
    -e \"node_name=remote\" \
    -e \"gpu=true\" \
    /ansible/setup-k8s-worker.yml
"
```
👉 View playbook: [infrastructure/kind/ansible/setup-k8s-worker.yml](https://github.com/konstantforever/clab-gpu-cache/blob/main/infrastructure/kind/ansible/setup-k8s-worker.yml)

**What the Worker Playbook Configures Under the Hood:**

- **Local-First Containerd Registry Routing (`certs.d`):**  
  Pulling multi-gigabyte models across an encrypted SSH tunnel (`tun0`) is a major anti-pattern—it saturates control-plane bandwidth, causes packet drops, and induces BGP session flapping. To completely avoid tunnel saturation, the playbook configures `/etc/containerd/certs.d/registry.registryns.svc.cluster.local:5000/hosts.toml` to route image and model requests directly to `http://127.0.0.1:5000` (the `hostPort` of our GPU-local registry pod). This guarantees that all heavy OCI blob requests trigger local S3 HTTP 307 redirects, streaming gigabytes directly over the GPU host's physical uplink while keeping our L3 SSH tunnel completely unburdened.
- **NVIDIA CDI (Container Device Interface):**  
  Configures the modern CDI standard via `nvidia-ctk runtime configure --cdi.enabled` and generates `/etc/cdi/nvidia.yaml`.
- **Dynamic Tunnel IP Binding:**  
  Detects the assigned IP address on `tun0` at runtime (`{{ ansible_facts['tun0']['ipv4']['address'] }}`) and sets `--node-ip` in `/etc/default/kubelet`, ensuring intra-cluster traffic stays locked inside the tunnel.
- **Idempotent Join:**  
  Checks `/etc/kubernetes/kubelet.conf` before attempting `kubeadm join` to prevent duplicate join errors.

**Verifying the Resurrected Node State**

Once the playbook finishes, inspect the cluster from your workstation:

```bash
kubectl get nodes
```
```text
NAME                STATUS   ROLES           AGE   VERSION
remote              Ready    <none>          15s   v1.37.2
tun-control-plane   Ready    control-plane   24h   v1.37.0
tun-worker          Ready    <none>          24h   v1.37.0
tun-worker2         Ready    <none>          24h   v1.37.0
```

The `remote` node transitions seamlessly from `NotReady` back to **`Ready`**! 

The Kubernetes scheduler instantly reconciles, scheduling our GPU-side registry pod and unblocking our AI workloads.

*****

## Step 5: Deploying KubeAI with In-Cluster OCI Model Loading

To ensure both the container runtimes and the model weights bypass public network bottlenecks, we configure KubeAI to pull engine images directly from our private mirror.

**1. Swapping Upstream Images for Our S3-Backed Cluster Registry**

By default, KubeAI pulls inference engine images from external public registries (such as GHCR or Docker Hub). In `infrastructure/kubeai/helm/values.yaml`, we swap the upstream `LlamaCpp` image URL to point to our internal registry endpoint, backed by our external S3 storage:

```yaml
modelServers:
  LlamaCpp:
    images:
      # Swapped from upstream ghcr.io to our in-cluster OCI mirror
      nvidia-gpu: "registry.registryns.svc.cluster.local:5000/ggml-org/llama.cpp:server-cuda-b13360"
```

👉 View full Helm values: [infrastructure/kubeai/helm/values.yaml](https://github.com/konstantforever/clab-gpu-cache/blob/main/infrastructure/kubeai/helm/values.yaml)

Apply or upgrade KubeAI:

```bash
helm upgrade --install kubeai kubeai/kubeai \
  --namespace kubeai-operator \
  --create-namespace \
  --version 0.25.1 \
  -f infrastructure/kubeai/helm/values.yaml
```

**How the Engine Image is Pulled:**  
When Kubernetes schedules the model runner pod, `containerd` queries our internal registry service (`127.0.0.1:5000`) for the image manifest. The registry issues an HTTP 307 redirect, and `containerd` streams the multi-gigabyte CUDA runtime layers **directly from the provider's external high-speed S3 storage over the host's physical uplink**—keeping the private SSH tunnel completely untouched.

**2. The Model Resource: Streaming Weights via OCI**

Next, we declare our model using KubeAI's `Model` CRD, pointing the `url` to our GGUF layer packaged in Step 3:

```yaml
# infrastructure/kubeai/manifests/model.yaml
apiVersion: kubeai.org/v1
kind: Model
metadata:
  name: qwen3-coder-30b-a3b
  namespace: kubeai-operator
spec:
  features: [TextGeneration]
  owner: qwen
  url: "oci://registry.registryns.svc.cluster.local:5000/models/qwen3-coder-30b-a3b-instruct:ud-q4-k-xl?model=Qwen3-Coder-30B-A3B-Instruct-UD-Q4_K_XL.gguf"
  engine: LlamaCpp
  args:
    - "-ngl"
    - "99"
    - "-c"
    - "32768"
    - "-fa"
    - "on"
    - "-ctk"
    - "q8_0"
    - "-ctv"
    - "q8_0"
    - "-np"
    - "1"
    - "--jinja"
  resourceProfile: nvidia-gpu-t4i:1
  minReplicas: 1
```

👉 View manifest: [infrastructure/kubeai/manifests/model.yaml](https://github.com/konstantforever/clab-gpu-cache/blob/main/infrastructure/kubeai/manifests/model.yaml)

**How Model Weights are Streamed:**
1. The KubeAI model-loader init container requests the layer from `registry.registryns.svc.cluster.local:5000`.
2. Containerd resolves the request via `127.0.0.1:5000` on the GPU host.
3. The local registry pod responds with an HTTP 307 Redirect containing a pre-signed S3 URL.
4. The init container streams the 20 GB GGUF layer directly from Object Storage to NVMe at wire speed, completely bypassing the SSH management tunnel.

Apply the model:

```bash
kubectl apply -f infrastructure/kubeai/manifests/model.yaml
```

*****

## Step 6: Interactive Verification via OpenWebUI

With the model running, we interact with our deployment through the built-in OpenWebUI interface.

**1. Verifying Local Pod Placement**

Check where the OpenWebUI pod is running:

```bash
kubectl -n kubeai-operator get po kubeai-open-webui-0 -o wide
```
```text
NAME                  READY   STATUS    RESTARTS   AGE     IP           NODE         NOMINATED NODE   READINESS GATES
kubeai-open-webui-0   1/1     Running   0          4m32s   10.0.2.156   tun-worker   <none>           <none>
```

**The Hybrid Network Path in Action:**
- **Local Presentation Layer:** The `kubeai-open-webui` pod runs completely locally on our KinD worker node (`tun-worker`).
- **Encrypted Model Routing:** When you enter a prompt in your browser, the WebUI pod sends API requests to the model pod residing on the remote GPU host.
- **Pure L3 Pod-to-Pod Traffic:** Cilium routes this inference traffic directly across our encrypted Layer 3 SSH tunnel (`tun0`) via BGP. From the perspective of the application layer, both pods reside in the exact same flat Kubernetes network with zero NAT.

**2. Accessing the Web Interface**

Port-forward the OpenWebUI service to your local machine:

```bash
kubectl -n kubeai-operator port-forward svc/kubeai-open-webui 8888:80
```
Open your browser at `http://localhost:8888`.

KubeAI automatically registers our active model `qwen3-coder-30b-a3b`. We can now test code generation in real time:

![OpenWebUI Qwen3-Coder-30B Inference](images/openwebui-inference.png)
*Figure: Qwen3-Coder-30B running inference on the remote GPU node, queried from the local OpenWebUI pod over our Cilium BGP fabric.*

The model responds with low-latency token generation, confirming that our entire hybrid pipeline—from OCI artifact streaming to BGP inter-pod routing—is functioning smoothly.

*****

## Conclusion

In this second part of our Hybrid AI series, we refined our testbed into a pragmatic, efficient workflow for on-demand GPU experimentation:

1. **Persistent State, Ephemeral Compute:** The KinD control plane and OpenWebUI run persistently on your local workstation. When the remote GPU node is powered off, the node simply sits in `NotReady`, preserving the `gpu=true` label and holding model pods safely in `Pending` until compute is needed again.
2. **Decoupled Asset Preparation:** By leveraging `crane copy` and `crane append <(tar ...)` with our local KinD registry, we package CUDA runtimes and 20 GB GGUF models directly into S3 ahead of time, completely avoiding idle waiting time on the GPU node.
3. **The 15-Minute Turnaround:** Bringing up a fresh cloud GPU VM, establishing the L3 BGP tunnel, configuring NVIDIA CDI, and streaming the model weights takes around 15 minutes from bare VM to serving tokens.
4. **Zero Tunnel Saturation:** By configuring containerd's `certs.d` to query a node-local registry with HTTP 307 Redirects, heavy layers stream directly from the provider's regional S3 bucket over the host's physical uplink, leaving the management tunnel dedicated strictly to control-plane and inference traffic.

📦 All playbooks, Containerlab topologies, and manifests for Part 2 are available on GitHub: [konstantforever/clab-gpu-cache](https://github.com/konstantforever/clab-gpu-cache).
