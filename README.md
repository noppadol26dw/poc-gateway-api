# Kubernetes Gateway API POC

This repository demonstrates the implementation and usage of the Kubernetes Gateway API with Traefik as the gateway controller. The Gateway API provides a more flexible and extensible approach to managing ingress traffic compared to the traditional Ingress API.

## Overview

The Kubernetes Gateway API introduces a set of resources that model service networking in Kubernetes, providing advanced routing, traffic management, and security features. This POC includes practical examples for:

- Gateway and GatewayClass configuration
- HTTPRoute routing by hostname, path, and TLS
- URL rewriting and header modification
- Multiple backend deployments (Go, Python, Web)

## Repository Structure

```
poc-gateway-api/
├── 00_installation/          # Installation and setup
│   ├── traefix/              # Traefik Gateway configuration
│   └── self-sign_certificate/ # TLS certificate setup
├── 01_deployment/            # Application deployments
└── 02_httproute/             # HTTPRoute examples
```

## Prerequisites

- Kubernetes cluster (v1.3+)
- kubectl configured to access your cluster
- Helm (for Traefik installation)
- kind (for local cluster - optional, see [Local Cluster Setup](#local-cluster-setup))

## Local Cluster Setup

For POC purposes, you can create a local Kubernetes cluster using kind:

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

## Quick Start

1. **Install Gateway API CRDs**
   ```bash
   kubectl apply --server-side -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.4.0/experimental-install.yaml
   ```

2. **Install Traefik with Gateway API support**
   ```bash
   cd 00_installation
   CHART_VERSION="37.3.0" # traefik version v3.6.0
   helm repo add traefik https://helm.traefik.io/traefik
   helm repo update
   helm install traefik traefik/traefik \
     --version $CHART_VERSION \
     --values helm-values.yaml \
     --namespace traefik \
     --create-namespace
   ```

3. **Create GatewayClass and Gateway**
   ```bash
   kubectl apply -f traefix/gateway-class.yaml
   kubectl apply -f traefix/gateway.yaml
   ```

4. **Deploy applications**
   ```bash
   cd ../01_deployment
   kubectl apply -f .
   ```

5. **Create HTTPRoutes**
   ```bash
   cd ../02_httproute
   kubectl apply -f httproute-by-hostname.yaml
   ```

## Directory Guide

- **[00_installation](00_installation/)** - Traefik installation and Gateway setup
- **[01_deployment](01_deployment/)** - Sample application deployments
- **[02_httproute](02_httproute/)** - HTTPRoute configuration examples

## Resources

- [Kubernetes Gateway API Documentation](https://gateway-api.sigs.k8s.io)
- [Traefik Gateway API Guide](https://doc.traefik.io/traefik/routing/providers/kubernetes-gateway/)

