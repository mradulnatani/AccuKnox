# DVWA on Local Kubernetes (`kind`)

Local Kubernetes lab setup deploying [cytopia/docker-dvwa](https://github.com/cytopia/docker-dvwa) backed by MariaDB on a two-node `kind` cluster, paired with defensive architectural analysis of three documented DVWA attack surfaces.

> **Security notice:** DVWA is intentionally vulnerable software. This configuration binds the NodePort strictly to `127.0.0.1:8000` so it is reachable only from the local host. Do not expose this cluster or deploy DVWA in shared or production environments.

---

## Architecture

```mermaid
flowchart LR
    Host["Local Host<br/>127.0.0.1:8000"] --> KindNode["kind control-plane<br/>NodePort 30080"]
    KindNode --> DvwaSvc["Service: dvwa<br/>(NodePort :80)"]
    DvwaSvc --> DvwaPod["Deployment: dvwa<br/>cytopia/dvwa:php-8.1"]
    DvwaPod -- "TCP 3306<br/>(NetworkPolicy)" --> DbSvc["Service: dvwa-db<br/>(ClusterIP :3306)"]
    DbSvc --> DbPod["StatefulSet: dvwa-db<br/>mariadb:10.11"]
    DbPod --> PVC["PVC: db-data<br/>(1Gi)"]
```

## Repository Structure

| File | Description |
| --- | --- |
| [kind-config.yaml](./kind-config.yaml) | `kind` cluster definition (`dvwa-lab`: 1 control-plane, 1 worker) mapping host `127.0.0.1:8000` to NodePort `30080` |
| [k8s/namespace.yaml](./k8s/namespace.yaml) | Dedicated `dvwa` namespace with Pod Security warning label |
| [k8s/secret.yaml](./k8s/secret.yaml) | Local lab database credentials (Secret) |
| [k8s/configmap.yaml](./k8s/configmap.yaml) | DVWA runtime configuration (`MYSQL_HOSTNAME`, `MYSQL_DATABASE`, `MYSQL_USERNAME`, `SECURITY_LEVEL`, PHP/PHPIDS flags) |
| [k8s/mariadb.yaml](./k8s/mariadb.yaml) | MariaDB `10.11` StatefulSet, PVC, readiness/liveness probes, and ClusterIP Service |
| [k8s/dvwa.yaml](./k8s/dvwa.yaml) | `cytopia/dvwa:php-8.1` Deployment, probes, resource limits, and NodePort Service (`30080`) |
| [k8s/network-policy.yaml](./k8s/network-policy.yaml) | Least-privilege NetworkPolicies restricting DB ingress to `app: dvwa` and DVWA egress to DNS + DB |

> **Note on NetworkPolicy enforcement:** Default `kind` uses `kindnet`, which does not enforce Kubernetes `NetworkPolicy` resources. To enforce [k8s/network-policy.yaml](./k8s/network-policy.yaml) at runtime, disable the default CNI and install a policy-enforcing CNI such as Calico or Cilium.

---

## Setup & Deployment

### Prerequisites

- Docker Engine running locally
- `kind` (tested with `v0.27.0`)
- `kubectl` (tested with `v1.33.0`)

### 1. Create the `kind` cluster

```bash
kind create cluster --config kind-config.yaml --wait 120s
```

### 2. Deploy MariaDB and DVWA

Apply the namespace first, then the remaining manifests:

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/
```

### 3. Wait for pods to become ready

```bash
kubectl rollout status statefulset/dvwa-db -n dvwa --timeout=180s
kubectl rollout status deployment/dvwa -n dvwa --timeout=180s
kubectl get pods,svc,pvc,networkpolicy -n dvwa
```

### 4. Access and initialize DVWA

Open `http://127.0.0.1:8000` in a local browser:

1. If redirected to `/setup.php`, click **Create / Reset Database** to initialize the DVWA schema.
2. Sign in using the default credentials documented by `cytopia/docker-dvwa` (`admin` / `password`).

### 5. Teardown

```bash
kind delete cluster --name dvwa-lab
```

---

## Analysis of 3 Documented DVWA Attack Surfaces

> **Scope:** This repository documents the Kubernetes deployment and a defensive architectural review of three documented DVWA modules. Live offensive execution, weaponized payloads, and step-by-step exploitation commands are intentionally omitted.

### 1. SQL Injection

- **DVWA module:** `vulnerabilities/sqli/`
- **Entry point:** User ID lookup input handled by the PHP backend and queried against MariaDB.
- **Root cause:** At lower security levels, the application concatenates untrusted user input directly into SQL query strings instead of separating query structure from data.
- **Impact:** Loss of confidentiality, integrity, or availability of database records—ranging from unauthorized data disclosure to schema or account compromise depending on database user privileges.
- **Application-layer remediation (matching hardened / Impossible mode):**
  - Use parameterized queries / prepared statements (e.g., PDO with bound parameters) so user input is always treated strictly as data.
  - Validate expected input types and formats (e.g., strict integer checks for numeric IDs).
  - Run the application with a least-privilege database account (no `DROP`, `FILE`, or administrative grants).
- **Kubernetes & runtime controls:**
  - Isolate the database tier with `NetworkPolicy` ([k8s/network-policy.yaml](./k8s/network-policy.yaml)) so only the `dvwa` pod can reach TCP `3306`.
  - Store database credentials in Secrets (or an external secrets manager) rather than ConfigMaps or container images.
  - Enable database audit logging and egress restriction to detect anomalous query behavior or unexpected outbound connections.

### 2. OS Command Injection

- **DVWA module:** `vulnerabilities/exec/`
- **Entry point:** Network diagnostic ("ping") form that accepts a host/address input.
- **Root cause:** Untrusted input is interpolated directly into a command string executed by a system shell wrapper without strict validation or escaping.
- **Impact:** Arbitrary operating system command execution in the context of the web server process, potentially enabling container escape attempts, credential/secret discovery inside the pod, or lateral movement inside the cluster.
- **Application-layer remediation (matching hardened / Impossible mode):**
  - Avoid invoking a shell altogether; use native language libraries or safe exec APIs that pass arguments as an explicit array.
  - Enforce strict allowlist validation (e.g., verifying the input is a valid IPv4/IPv6 address before passing it downstream).
  - Apply least privilege to the application process.
- **Kubernetes & runtime controls:**
  - Run containers as a non-root user with `allowPrivilegeEscalation: false`, dropped Linux capabilities, and a `readOnlyRootFilesystem` where supported.
  - Use minimal/distroless base images in production to reduce available shell utilities and binaries.
  - Enforce runtime security policies (e.g., KubeArmor or Falco) to alert on or block unexpected child processes spawned by the web server (such as shells or network tools).
  - Restrict pod egress via `NetworkPolicy` so compromised workloads cannot freely reach internal cluster services or external hosts.

### 3. Reflected Cross-Site Scripting (XSS)

- **DVWA module:** `vulnerabilities/xss_r/`
- **Entry point:** Greeting form where a submitted name value is reflected back in the HTTP response body.
- **Root cause:** Untrusted user input is embedded directly into HTML output without context-aware encoding, allowing browsers to misinterpret data as executable markup or script.
- **Impact:** Client-side script execution in a victim's browser origin, potentially leading to session hijack (if cookies lack protective flags), unauthorized actions on behalf of the user, phishing overlays, or sensitive page data exposure.
- **Application-layer remediation (matching hardened / Impossible mode):**
  - Apply context-aware output encoding (e.g., `htmlspecialchars` with `ENT_QUOTES` and explicit UTF-8 charset for HTML body contexts).
  - Set a strict `Content-Security-Policy` (CSP) HTTP response header disallowing inline script execution and limiting script sources.
  - Protect session cookies with `HttpOnly`, `Secure` (over HTTPS), and `SameSite` attributes.
- **Kubernetes & runtime controls:**
  - Terminate TLS and inject hardened security headers (`Content-Security-Policy`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`) at the Ingress controller or API gateway.
  - Deploy Web Application Firewall (WAF) rules at the ingress edge as defense-in-depth alongside proper output encoding.
  - Isolate administrative and lab namespaces with RBAC and restrict external exposure (this lab binds only to `127.0.0.1`).
