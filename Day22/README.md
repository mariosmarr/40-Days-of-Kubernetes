# Day 22: Kubernetes Authentication, Kubeconfig & Authorization

## What I accomplished today

Today I learned how Kubernetes handles **Authentication** (verifying who you are) and **Authorization** (deciding what you are allowed to do). I explored the structure of the `kubeconfig` file, inspected the API server's authorization mode on my KIND cluster, and added the `learner` user and context to `~/.kube/config` using the signed certificate from Day 21. Finally, I switched to the `learner` context and observed how RBAC blocks unauthorized requests by default.

## Core Concepts

### 1. Authentication vs. Authorization
- **Authentication (Who are you?):** Verifies a user's identity at the `kube-apiserver` using mechanisms such as X.509 client certificates (`.crt` and `.key`) or tokens.
- **Authorization (What can you do?):** After identity is verified, Kubernetes checks whether the user has permission to perform the requested action on a specific resource.

### 2. The `kubeconfig` File (`~/.kube/config`)
`kubectl` reads `$HOME/.kube/config` by default (unless overridden with `--kubeconfig` or the `KUBECONFIG` environment variable) to know where and how to connect. It is organized into four parts:
- **`clusters`:** The `kube-apiserver` URL (`server`) and the cluster's CA certificate (`certificate-authority-data`) so `kubectl` trusts the server.
- **`users`:** Client credentials (such as `client-certificate-data` and `client-key-data`) used to authenticate each user.
- **`contexts`:** Pairs a specific `cluster` with a specific `user` (and optionally a default `namespace`).
- **`current-context`:** Defines which context `kubectl` is actively using right now.

### 3. Authorization Modes
The `kube-apiserver` evaluates authorization modes in the order defined by its `--authorization-mode` flag (default: `Node,RBAC`):
- **Node:** Authorizes API requests made by `kubelet` agents on cluster nodes.
- **RBAC (Role-Based Access Control):** The recommended mode for managing user and workload permissions through Roles and RoleBindings.
- **ABAC (Attribute-Based Access Control):** A legacy approach using static JSON policy files that require restarting the `kube-apiserver` on changes.
- **Webhook:** Delegates authorization decisions to an external service (e.g., OPA).

## Hands-on Lab: Configuring `kubeconfig` for `learner`

### 1. Inspect the Cluster & Authorization Mode
Since my cluster (`cka-cluster3`) runs on **KIND (Docker)** without SSH access, I used Docker commands to interact with the control-plane container. I extracted `/etc/kubernetes/pki/ca.crt` to test a raw API call (`kubectl get --raw`) and verified that `/etc/kubernetes/manifests/kube-apiserver.yaml` is configured with `--authorization-mode=Node,RBAC`.

### 2. Add `learner` Credentials & Context to `kubeconfig`
Using `learner.key` and `learner.crt` from Day 21, I added the `learner` user to `~/.kube/config` with `--embed-certs=true` (storing the certificates as Base64 directly inside the file) and created a new `learner` context pointing to the `kind-cka-cluster3` cluster.

### 3. Switch Context & Verify Identity (Authentication)
I switched the active context to `learner` with `kubectl config use-context learner` and ran `kubectl auth whoami`. The API server returned `Username: learner` and `Groups: [system:authenticated]`, confirming that client certificate authentication succeeded.

### 4. Test Access & Observe the `Forbidden` Error (Authorization)
Running `kubectl get pods` as `learner` returned the following error:

```text
Error from server (Forbidden): pods is forbidden: User "learner" cannot list resource "pods" in API group "" in the namespace "default"