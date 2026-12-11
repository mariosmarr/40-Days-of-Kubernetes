# Day 23: Kubernetes RBAC (Role & RoleBinding)

## What I accomplished today

Today I learned how **RBAC (Role-Based Access Control)** works in Kubernetes. Using the `learner` user I set up in Day 22, I created a `Role` and a `RoleBinding` in the `default` namespace to grant read-only access to Pods, and then tested what actions were allowed or blocked.

## Core Concepts

* **RBAC (Role-Based Access Control):** Controls what a user is allowed to do in a cluster. By default, new users have **zero permissions** (default deny).
* **Role:** Defines a set of permissions (actions like `get`, `list`, `watch` on resources like `pods`) inside a **single namespace**.
* **RoleBinding:** Connects a `Role` to a specific `User`, `Group`, or `ServiceAccount` inside that same namespace.

*(Note: `Role` and `RoleBinding` work only in one namespace. For cluster-wide resources like Nodes, Kubernetes uses `ClusterRole` and `ClusterRoleBinding`.)*

## Hands-on Lab

1. **Tested default permissions:** Switched to the `learner` context and tried creating a Pod. As expected, Kubernetes returned `Forbidden`.
2. **Created Role & RoleBinding (as Admin):** Switched back to the admin context (`kind-cka-cluster3`), created a `Role` named `pod-reader` (allowing `get`, `watch`, `list` on `pods` in `default`), and created a `RoleBinding` named `read-pods` to assign it to `learner`.
3. **Verified new permissions (as `learner`):**

| Action | Result | Why |
| :--- | :--- | :--- |
| Create a Pod (`nginx`) | **Forbidden** | `pod-reader` does not include the `create` verb. |
| List Pods (`kubectl get pods`) | **Allowed** | Granted by the `list` verb on `pods` in `default`. |
| Create a Deployment (`nginx-deploy`) | **Forbidden** | No `create` permission and no access to `deployments`. |

## Key Commands I Used

* `kubectl config use-context learner` — switches to the `learner` user context.
* `kubectl apply -f role.yaml -f rolebinding.yaml` — creates the `Role` and `RoleBinding` from YAML files.
* `kubectl describe role pod-reader` & `kubectl describe rolebinding read-pods` — verifies the permissions and user mapping.
* `kubectl auth can-i list pods --as learner` — quickly checks if a user has permission for a specific action without switching contexts.
* `kubectl auth can-i --list --as learner` — lists all permissions assigned to `learner` in the current namespace.
