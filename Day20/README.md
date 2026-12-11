# Day 20: SSL/TLS Explained Simply

## What I accomplished today

Today I learned the fundamentals of **SSL/TLS** encryption and how secure communication works over a network. I explored the differences between symmetric and asymmetric encryption, the role of **Certificates** and **Certificate Authorities (CAs)**, how the **TLS Handshake** establishes an encrypted connection, and why **mutual TLS (mTLS)** is the foundation of internal Kubernetes cluster security.

## Core Concepts

### 1. Symmetric vs. Asymmetric Encryption
- **Symmetric Encryption:** Uses a **single shared key** to both encrypt and decrypt data. It is very fast, making it ideal for bulk data transfer, but securely sharing that key over an untrusted network is difficult.
- **Asymmetric Encryption:** Uses a mathematically linked **key pair**—a **Public Key** (shared openly) and a **Private Key** (kept strictly secret). Data encrypted with the Public Key can only be decrypted with the Private Key. It is slower than symmetric encryption, so it is used only at the start of a connection.

### 2. Certificates & Certificate Authorities (CAs)
A **Certificate** (`.crt` / `.pem`) is a digital identity document that bundles a server's **Public Key** with identity details (such as its domain name and expiration date), signed by a trusted **Certificate Authority (CA)**. Clients trust the server's certificate because they already have the CA's root certificate pre-installed in their trust store.

### 3. The TLS Handshake (How HTTPS Works)
1. **Server Hello & Certificate:** The server sends its Certificate (containing its Public Key) to the client.
2. **Verification:** The client verifies the Certificate against its list of trusted CAs, checks the domain name, and confirms it hasn't expired.
3. **Key Exchange:** Using asymmetric cryptography (the server's Public and Private keys), both sides securely agree on a temporary **symmetric Session Key**.
4. **Encrypted Traffic:** All remaining HTTP requests and responses are encrypted and decrypted quickly using that shared Session Key.

### 4. Mutual TLS (mTLS)
In standard HTTPS, only the client verifies the server. In **mTLS**, the client also presents its own certificate so **both sides verify each other's identity**. This is the exact mechanism Kubernetes components (`kube-apiserver`, `etcd`, `kubelet`, `kubectl`) use to communicate securely.

## Essential Commands

**openssl genrsa -out server.key 2048** generates a 2048-bit RSA private key.

**openssl req -new -key server.key -out server.csr -subj "/CN=example.com"** creates a Certificate Signing Request (CSR) using the private key to be signed by a CA.

**openssl x509 -in server.crt -text -noout** inspects a certificate's human-readable details, including who it was issued to, who signed it, and its expiration date.

## Key Takeaway

TLS combines the best of both worlds: asymmetric encryption and CA-signed certificates** establish trust and safely exchange a secret at the start, while symmetric encryption handles the actual traffic at high speed. Understanding this flow—and especially mTLS is essential before diving into Kubernetes cluster certificates and troubleshooting in Day 21.