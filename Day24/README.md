Day 24 Kubernetes RBAC ClusterRole and ClusterRoleBinding
What I learned today
Today I continued learning about Role Based Access Control in Kubernetes. In the previous lesson I worked with Roles and RoleBindings which only apply inside a single namespace. Today I learned how ClusterRoles and ClusterRoleBindings work so that permissions can apply across the entire cluster or to resources that do not belong to any namespace. I practiced everything using the learner user that I set up in Day 22.

Namespace scope and cluster scope
In Kubernetes every resource belongs either to a specific namespace or to the whole cluster. Namespace scoped resources include pods, deployments, services, configmaps, and secrets. These are the objects that applications use inside their own space. Cluster scoped resources include nodes, namespaces, persistent volumes, and certificate signing requests. These belong to the cluster infrastructure as a whole and are not tied to any single namespace. To see which resources belong to each group I used the kubectl api resources command with the namespaced flag set to false for cluster scoped resources and true for namespace scoped resources.

How ClusterRole and ClusterRoleBinding work
A ClusterRole defines a set of permissions, just like a regular Role, but it is not limited to one namespace. It can give access to cluster scoped resources like nodes, or to namespace scoped resources across all namespaces.

A ClusterRoleBinding connects a ClusterRole to a user, a group, or a service account across the entire cluster. When you connect a ClusterRole with a ClusterRoleBinding, the user gets those permissions everywhere in the cluster.

There is also a very useful third combination. You can connect a ClusterRole to a regular RoleBinding inside a specific namespace. When you do this, the user only gets those permissions inside the namespace of that RoleBinding. This lets you define a ClusterRole once and reuse it safely in different namespaces without giving access to the entire cluster. On the other hand, a regular Role can never be connected to a ClusterRoleBinding.


Task one giving node access
First I switched back to my admin context so I could create the new RBAC objects. Then I created a ClusterRole named node reader that allows the get, list, and watch actions on nodes. Next I created a ClusterRoleBinding named node reader binding to connect this ClusterRole to the learner user.

To verify that it worked, I used the kubectl auth can i command as the learner user. Checking if learner could list and get nodes returned yes, while checking if learner could delete nodes returned no. When I ran kubectl get nodes using the learner context, it worked without a forbidden error and showed all the nodes in the cluster.

Task two giving secret access only in default
Secrets in Kubernetes are objects that store sensitive information like passwords, tokens, and keys separately from the application code. Because secrets are very sensitive, you usually do not want a regular user to read secrets from every namespace in the cluster, especially from system namespaces like kube system.

To practice this safely, I created a ClusterRole named secret reader with get, list, and watch permissions on secrets. Instead of using a ClusterRoleBinding, I connected it to the learner user with a regular RoleBinding inside the default namespace only.

After applying both objects, I tested access with the kubectl auth can i command and with the learner context. The learner user was able to list and get secrets inside the default namespace, which returned yes. When I tested listing secrets inside the kube system namespace, Kubernetes returned no and blocked the request with a forbidden error. This proved that the RoleBinding kept the permissions of the ClusterRole strictly inside the default namespace.