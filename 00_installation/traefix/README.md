# Traefik Gateway Configuration

This directory contains the Gateway API resources for Traefik.

## Files

- `gateway-class.yaml` - Defines the Traefik GatewayClass
- `gateway.yaml` - Defines the Gateway with HTTP and HTTPS listeners

## GatewayClass

The GatewayClass specifies that Traefik will handle Gateway resources:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: traefik
spec:
  controllerName: traefik.io/gateway-controller
```

## Gateway

The Gateway resource defines:

- **HTTP Listener** (port 80): Handles HTTP traffic
- **HTTPS Listener** (port 443): Handles HTTPS traffic with TLS termination
- **Namespace Policy**: Only allows routes from the same namespace (`from: Same`)

### Key Configuration

- `gatewayClassName: traefik` - References the GatewayClass
- `allowedRoutes.namespaces.from: Same` - Restricts routes to the same namespace
- `tls.mode: Terminate` - TLS termination at the gateway
- `certificateRefs` - References the TLS secret for HTTPS

## Deployment

Apply both resources:

```bash
kubectl apply -f gateway-class.yaml
kubectl apply -f gateway.yaml
```

## Verify

Check Gateway status:

```bash
kubectl get gateway gateway-api
kubectl describe gateway gateway-api
```

The Gateway should show:
- `Accepted: True` status
- Listeners in `Ready` state
- Assigned addresses (if using LoadBalancer)

## Namespace Options

You can modify the `allowedRoutes` section in `gateway.yaml`:

- `from: Same` - Only routes from the same namespace
- `from: All` - Routes from all namespaces
- `from: Selector` - Routes from selected namespaces (requires selector configuration)

