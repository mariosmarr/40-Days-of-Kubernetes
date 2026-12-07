# Day 21: Manage TLS Certificates in a Kubernetes Cluster

## What I accomplished today

Today I learned how Kubernetes manages TLS certificates internally across its control plane components and how to issue new client certificates using the **Kubernetes Certificates API**. I walked through the full lifecycle of a `CertificateSigningRequest` (CSR)—generating a private key and CSR with `openssl`, submitting and approving the request in Kubernetes, and extracting a signed, 1-week client certificate for the user `learner`.

## Core Concepts

### 1. Cluster PKI & Control Plane Certificates
Kubernetes enforces mutual TLS (mTLS) so all core components (`kube-apiserver`, `etcd`, `kubelet`, `kube-scheduler`, `kube-controller-manager`) authenticate each other securely. On `kubeadm`-based clusters, these certificates and keys are stored in `/etc/kubernetes/pki` and signed by the cluster's Root CA.

### 2. The `CertificateSigningRequest` (CSR) Workflow
Instead of logging into a control plane node to manually sign certificates with the Root CA key, Kubernetes provides the `CertificateSigningRequest` API object:
- **Pending:** A user or admin submits a Base64-encoded CSR specifying a `signerName` (such as `kubernetes.io/kube-apiserver-client`), `usages` (`client auth`), and `expirationSeconds`.
- **Approved & Issued:** A cluster administrator approves the CSR, prompting the Kubernetes controller manager to sign it with the cluster CA and populate `.status.certificate`.
- **Denied:** If a request is unauthorized, an admin can reject it using `kubectl certificate deny`.

## Hands-on Lab: Issuing a Client Certificate for `learner`

### 1. Generate Private Key & CSR
I created a 2048-bit RSA private key (`learner.key`) and generated a Certificate Signing Request (`learner.csr`) with the subject `/CN=learner` using `openssl`.

### 2. Create & Apply the `CertificateSigningRequest`
I encoded `learner.csr` into a single-line Base64 string and defined a `CertificateSigningRequest` manifest named `learner`:
- **`signerName`:** `kubernetes.io/kube-apiserver-client`
- **`expirationSeconds`:** `604800` (1 week / 7 days)
- **`usages`:** `["client auth"]`

After running `kubectl apply -f csr.yaml`, `kubectl get csr` showed the request in `Pending` status.

### 3. Approve, Export & Decode the Certificate
I approved the request using `kubectl certificate approve learner`, changing its status to `Approved,Issued`. I then exported the full issued CSR resource to a YAML file and extracted `.status.certificate`, decoding it from Base64 into `learner.crt`.

### 4. Verify the Issued Certificate
Using `openssl x509 -in learner.crt -text -noout`, I verified that the certificate was issued by `kubernetes`, bound to `Subject: CN = learner`, and valid for exactly 7 days.

## Essential Commands I Used

**openssl genrsa -out learner.key 2048** generates a 2048-bit RSA private key.

**openssl req -new -key learner.key -out learner.csr -subj "/CN=learner"** creates a Certificate Signing Request with the Common Name (`CN`) set to the username.

**cat learner.csr | base64 | tr -d "\n"** converts the CSR file into a single-line Base64 string ready to paste into a Kubernetes YAML manifest.

**kubectl certificate approve learner** approves a pending CSR so Kubernetes signs and issues the certificate.

**kubectl get csr learner -o jsonpath='{.status.certificate}' | base64 -d > learner.crt** extracts the signed certificate from the CSR status and decodes it into a `.crt` file.

**openssl x509 -in learner.crt -text -noout** inspects the decoded certificate's subject, issuer, and expiration dates.

## Key Takeaway

The Kubernetes `CertificateSigningRequest` API provides a clean, auditable way to issue client certificates for new users without ever exposing the cluster's Root CA private key. Always keep generated `.key` files private (and exclude them from public Git repositories via `.gitignore`), while keeping `learner.key` and `learner.crt` safe locally to configure `kubectl` authentication in Day 22.