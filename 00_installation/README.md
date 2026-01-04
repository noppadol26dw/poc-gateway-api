# Installation Guide

This directory contains the installation and setup files for Traefik Gateway API.

## Prerequisites

- Kubernetes cluster (v1.3+)
- kubectl configured
- Helm 3.x installed
- kind (optional, for local cluster)

## Local Cluster Setup (Optional)

For POC purposes, create a local Kubernetes cluster using kind:

```bash
kind create cluster --name gatewayapi --image kindest/node:v1.34.0
```

Test the cluster and verify kubectl is configured:

```bash
kubectl get nodes
```

Expected output:
```
NAME                       STATUS   ROLES           AGE   VERSION
gatewayapi-control-plane   Ready    control-plane   40s   v1.34.0
```

## Installation Steps

### 1. Install Gateway API CRDs

First, install the Gateway API Custom Resource Definitions:

```bash
kubectl apply --server-side -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.4.0/experimental-install.yaml
```

Verify installation:

```bash
kubectl get crd | grep gateway
```

### 2. Install Traefik with Gateway API Support

Set the chart version:

```bash
CHART_VERSION="37.3.0" # traefik version v3.6.0
```

Add Traefik Helm repository:

```bash
helm repo add traefik https://helm.traefik.io/traefik
helm repo update
```

Search for available versions (optional):

```bash
helm search repo traefik --versions
```

Install Traefik using the provided Helm values:

```bash
helm install traefik traefik/traefik \
  --version $CHART_VERSION \
  --values helm-values.yaml \
  --namespace traefik \
  --create-namespace
```

The `helm-values.yaml` enables:
- Gateway API provider (`kubernetesGateway`)
- Access logs
- HTTP (port 80) and HTTPS (port 443) ports

### 3. Create GatewayClass

The GatewayClass defines which controller handles the Gateway resources:

```bash
kubectl apply -f traefix/gateway-class.yaml
```

Verify:

```bash
kubectl get gatewayclass
```

### 4. Create TLS Certificate (Optional)

For HTTPS support, create a self-signed certificate:

```bash
cd self-sign_certificate
# Follow instructions in README.md
```

### 5. Create Gateway

The Gateway resource defines the entry point for traffic:

```bash
kubectl apply -f traefix/gateway.yaml
```

Verify Gateway status:

```bash
kubectl get gateway
kubectl describe gateway gateway-api
```

### 6. Configure Local Hosts (Development)

Add the following entries to your `/etc/hosts` file (or use the provided `host` file):

```
127.0.0.1  example-app.com
127.0.0.1  example-app-go.com
127.0.0.1  example-app-python.com
```

Or copy the host file:

```bash
cat host >> /etc/hosts
```

## Verify Installation

Check all components:

```bash
# Check Traefik pods
kubectl get pods -n traefik

# Check GatewayClass
kubectl get gatewayclass

# Check Gateway
kubectl get gateway

# Check Gateway status
kubectl describe gateway gateway-api
```

## Next Steps

After installation, proceed to:
- Deploy applications: `../01_deployment/`
- Configure HTTPRoutes: `../02_httproute/`

