# Day 18: Kubernetes Health Probes Liveness, Readiness & Startup

## What I accomplished today

Today I explored how Kubernetes monitors application health and achieves self-healing through **Health Probes**. I learned the differences between Readiness, Liveness, and Startup probes, as well as the mechanisms the `kubelet` uses to perform checks (`exec`, `httpGet`, and `tcpSocket`). I then built and tested two Pods to observe how Kubernetes automatically removes unhealthy containers from traffic and restarts frozen applications.

## The Three Types of Kubernetes Health Probes

### 1. Liveness Probe - Self-Healing (Restarts)
Liveness probes check whether an application is still alive and responsive. If a container freezes or enters a deadlock, the `kubelet` detects the consecutive probe failures (default `failureThreshold: 3`) and **kills and restarts the container**.

### 2. Readiness Probe - Traffic Control (No Restarts)
Readiness probes check whether an application is ready to accept incoming traffic. If it fails, the Pod's status changes to `READY: 0/1` and it is **removed from Service endpoints** so no user traffic is routed to it. The container continues running without restarting, and it is added back once the probe succeeds again.

### 3. Startup Probe - Slow-Starting Applications
Startup probes protect slow-booting applications from being prematurely killed by a Liveness probe. Both Liveness and Readiness probes are disabled until the Startup probe succeeds at least once.

*Probe Check Mechanisms:* `kubelet` can perform these checks via **Command (`exec`)** (exit code `0` = success), **HTTP (`httpGet`)** (status `200–399` = success), or **TCP (`tcpSocket`)** (open port handshake = success).

## Hands-on Experiments: Probes in Action

### 1. Liveness Probe with Command (`exec`)
I deployed a Pod using `registry.k8s.io/busybox:1.27.2` with a startup command that creates `/tmp/healthy`, sleeps for 30 seconds, deletes the file, and then sleeps for 600 seconds.
- I configured a `livenessProbe` running `cat /tmp/healthy` with `initialDelaySeconds: 5` and `periodSeconds: 5`.
- **Observation:** For the first 30 seconds, the Pod stayed healthy (`Running`, `0` restarts). Once the file was deleted, the probe failed 3 consecutive times, forcing the `kubelet` to restart the container. After repeated failures, Kubernetes entered `CrashLoopBackOff` with exponential backoff delays.

### 2. Liveness & Readiness Probes with HTTP (`httpGet`)
I deployed a second Pod using `registry.k8s.io/e2e-test-images/agnhost:2.40` with `args: ["liveness"]`, which runs an HTTP server on port `8080` returning `200 OK` for the first 10 seconds and `500 Internal Server Error` afterward.
- I configured both a `livenessProbe` and a `readinessProbe` targeting `/healthz` on port `8080` with `initialDelaySeconds: 5` and `periodSeconds: 10`.
- **Observation:** At `5s`, both probes passed (`READY: 1/1`). After `10s`, the server began returning `500` errors. Following 3 failed checks (`15s`, `25s`, `35s`), the Readiness probe marked the Pod as `READY: 0/1` while the Liveness probe restarted the container every ~40 seconds.

## Essential Commands I Used

**kubectl apply -f POD-FILE.yaml** creates or updates a Pod manifest containing probe configurations.

**kubectl get pods -w** watches Pod status transitions (`READY 0/1`, `Running`, `RESTARTS`, `CrashLoopBackOff`) in real-time.

**kubectl describe pod POD-NAME** inspects the Pod's `Events` section to view exact probe failure reasons and restart triggers.

**kubectl delete -f POD-FILE.yaml** cleans up the test Pods from the cluster.

## Key Takeaway

A container showing `STATUS: Running` does not guarantee that the application inside it is actually healthy or ready to serve users. Combining Readiness probes (to protect users from broken endpoints) with Liveness probes (to automatically recover from deadlocks) is essential for building resilient, production-grade workloads in Kubernetes.