# Application Deployments

This directory contains sample application deployments for testing Gateway API routing.

## Applications

### 1. Go Application (`go-deployment.yaml`)

A Go application deployment with:
- 2 replicas
- Service on port 5000
- ConfigMap and Secret mounted as volumes
- Image: `aimvector/golang:1.0.0`

**Resources created:**
- Deployment: `go-deploy`
- Service: `go-svc`
- Secret: `go-secret`
- ConfigMap: `go-config`

### 2. Python Application (`python-deployment.yaml`)

A Python application deployment with:
- 2 replicas
- Service on port 5000
- Image: `aimvector/python:1.0.0`

**Resources created:**
- Deployment: `python-deploy`
- Service: `python-svc`

### 3. Web Application (`web-app.yaml`)

An NGINX-based web application with:
- Single replica
- Serves HTML from ConfigMap
- Service on port 80
- Image: `nginx:stable-alpine`

**Resources created:**
- Deployment: `web-app`
- Service: `web-app`
- ConfigMap: `web-app` (contains HTML with CORS demo)

## Deployment

Deploy all applications:

```bash
kubectl apply -f .
```

Or deploy individually:

```bash
kubectl apply -f go-deployment.yaml
kubectl apply -f python-deployment.yaml
kubectl apply -f web-app.yaml
```

## Verify

Check deployments:

```bash
# Check deployments
kubectl get deployments

# Check services
kubectl get services

# Check pods
kubectl get pods

# Check service endpoints
kubectl get endpoints
```

## Testing

After deploying, you can test the services directly (before routing):

```bash
# Port forward to test Go app
kubectl port-forward svc/go-svc 5000:5000

# Port forward to test Python app
kubectl port-forward svc/python-svc 5000:5000

# Port forward to test Web app
kubectl port-forward svc/web-app 8080:80
```

## Next Steps

Once deployments are ready, configure HTTPRoutes in `../02_httproute/` to route traffic to these services.

