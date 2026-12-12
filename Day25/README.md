Day 25: Kubernetes ServiceAccounts, RBAC, and ImagePullSecrets

 What I learned today
Today I learned how ServiceAccounts work in Kubernetes to give identity to Pods and applications. Unlike User Accounts, which are meant for humans and managed outside the cluster, ServiceAccounts are namespace-scoped objects managed inside Kubernetes. Every namespace automatically has a `default` ServiceAccount with no RBAC permissions, so it is best practice to create dedicated ServiceAccounts with least-privilege access.

 How ServiceAccounts and tokens work
A ServiceAccount provides identity (authentication), while permissions (authorization) are granted separately through RBAC using Roles and RoleBindings. ServiceAccounts do not store tokens inside themselves. Instead, the `kube-apiserver` issues and signs tokens on demand. When a Pod runs inside the cluster, the `kubelet` requests a short-lived token and automatically mounts it inside the container at `/var/run/secrets/kubernetes.io/serviceaccount/`.

 Task 1: ServiceAccount and RBAC
I created a ServiceAccount named `build-sa` in the `default` namespace. Then I created a Role named `build-role` allowing `get`, `list`, and `watch` on Pods, and connected it to `build-sa` using `build-rolebinding`. To verify the permissions, I ran `kubectl auth can-i` with `system:serviceaccount:default:build-sa`. Getting and listing Pods returned `yes`, while deleting Pods and listing Secrets returned `no`.

 Task 2: Assigning the ServiceAccount to a Pod
I deployed an `nginx` Pod with `serviceAccountName: build-sa` in its spec. Once the Pod was running, I checked `/var/run/secrets/kubernetes.io/serviceaccount/` inside the container and verified the automatically mounted `token`, `ca.crt`, and `namespace` files.

 Task 3: Manually creating API tokens
For external tools running outside the cluster (such as CI/CD pipelines), tokens can be generated manually. First, I created a temporary token using `kubectl create token`. Next, I created a Secret of type `kubernetes.io/service-account-token` linked to `build-sa` via annotation, and inspected its YAML to confirm that Kubernetes automatically populated a long-lived token inside it.

 Task 4: Adding ImagePullSecrets to a ServiceAccount
Unlike API tokens, `imagePullSecrets` hold credentials for pulling container images from private registries. I created a `docker-registry` Secret named `myregistrykey` with dummy credentials and patched it onto the `default` ServiceAccount. Then I created a new `test-pull` Pod without defining `imagePullSecrets` in its spec and verified from its YAML that it automatically inherited `myregistrykey`.

