# Day 19: Kubernetes ConfigMaps & Secrets

## What I accomplished today

Today I explored how to decouple application configuration and sensitive credentials from container images and Pod manifests using **ConfigMaps** and **Secrets**. I learned how to inject key-value pairs into Pods both as **environment variables** (`env` / `envFrom`) and as **mounted files** (`volumes` / `volumeMounts`), and tested all three patterns hands-on in my cluster.

## Core Concepts: ConfigMaps vs. Secrets

### 1. ConfigMaps - Non-Sensitive Configuration
ConfigMaps store general application settings (such as hostnames, ports, or feature flags) as key-value pairs in plain text. Keeping configuration outside the Pod YAML allows the same ConfigMap to be reused across multiple Pods and updated centrally.

### 2. Secrets - Sensitive Credentials
Secrets work similarly to ConfigMaps but are designed for sensitive data like passwords, API tokens, and TLS certificates. Kubernetes stores Secret values **Base64-encoded** and automatically decodes them when injecting them into a container.

### 3. Consumption Methods: Environment Variables vs. Volumes
- **Environment Variables (`env` / `envFrom`):** Read once when the container starts. If the underlying ConfigMap or Secret changes, the Pod must be restarted to pick up the new values.
- **Volumes (`volumes` / `volumeMounts`):** Each key becomes a file inside the mounted directory, and its value becomes the file's content. The `kubelet` automatically refreshes mounted files shortly after a ConfigMap or Secret is updated.

## Hands-on Experiments: ConfigMaps & Secrets in Action

### 1. ConfigMap as Environment Variables (`envFrom`)
I created a ConfigMap named `myconf` with two keys (`firstname=marios` and `lastname=maragkakis`) and injected all keys at once into a `busybox:1.28` Pod (`myapp`) using `envFrom.configMapRef`.
- **Verification:** Using `kubectl exec`, I ran `printenv` and `echo $firstname $lastname` inside the container and confirmed both variables were loaded correctly.

### 2. ConfigMap Mounted as a Volume
I deployed a second `busybox:1.28` Pod (`volume`) and mounted the same `myconf` ConfigMap as a read-only volume at `/etc/foo`.
- **Verification:** Inside the container, running `ls /etc/foo` revealed two separate files (`firstname` and `lastname`), and `cat /etc/foo/firstname` returned `marios`.

### 3. Secret as an Environment Variable (`secretKeyRef`)
I created a generic Secret named `backend-user` containing `backend-username='backend-admin'` and deployed an `nginx` Pod (`env-single-secret`) mapping that key to the `SECRET_USERNAME` environment variable via `valueFrom.secretKeyRef`.
- **Verification:** Executing `echo $SECRET_USERNAME` inside the Pod returned `backend-admin`, confirming that Kubernetes automatically decoded the Base64 value for the container.

## Essential Commands I Used

**kubectl create cm NAME --from-literal=key1=val1 --from-literal=key2=val2** creates a ConfigMap directly from literal key-value pairs.

**kubectl create secret generic NAME --from-literal=key='value'** creates a generic Secret (using single quotes prevents the shell from interpreting special characters like `$` or `!`).

**kubectl describe cm NAME** inspects the keys and values stored inside a ConfigMap.

**kubectl exec -it POD-NAME -- sh** opens an interactive shell inside a running Pod to verify environment variables (`printenv`) or mounted files (`ls`, `cat`).

## Key Takeaway

Base64 encoding in Kubernetes Secrets is not encryption —anyone with permission to read the Secret can decode it with `base64 -d`. True secret security in production relies on restricting access with RBAC, enabling Encryption at Rest for `etcd`, and mounting Secrets as read-only volumes rather than exposing them in environment variables.