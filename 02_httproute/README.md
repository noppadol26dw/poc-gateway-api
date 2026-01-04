# HTTPRoute Examples

This directory contains various HTTPRoute configuration examples demonstrating different routing scenarios.

## HTTPRoute Resources

HTTPRoute defines how traffic is routed from the Gateway to backend services.

## Examples

### 1. Routing by Hostname (`httproute-by-hostname.yaml`)

Routes traffic based on the hostname header:

- `example-app-go.com` → `go-svc:5000`
- `example-app-python.com` → `python-svc:5000`

**Usage:**
```bash
kubectl apply -f httproute-by-hostname.yaml
```

**Test:**
```bash
curl -H "Host: example-app-go.com" http://localhost/api/go
curl -H "Host: example-app-python.com" http://localhost
```

### 2. Routing by Exact Path (`httproute-by-path-exact.yaml`)

Routes traffic based on exact path matching:

- Matches only the root path `/`
- Uses `type: Exact` for strict path matching

**Key difference:**
- `Exact`: Only matches the exact path (e.g., `/` matches only `/`)
- `PathPrefix`: Matches path and all subpaths (e.g., `/api` matches `/api`, `/api/foo`, etc.)

**Usage:**
```bash
kubectl apply -f httproute-by-path-exact.yaml
```

### 3. Routing by Path with Rewrite (`httproute-by-path-rewrite.yaml`)

Routes traffic with URL path rewriting:

- External path: `/api/go` → Internal path: `/`
- External path: `/api/python` → Internal path: `/`
- Uses `URLRewrite` filter with `ReplacePrefixMatch`

**Example:**
- Request: `http://example-app.com/api/go/health`
- Rewritten to backend: `http://go-svc:5000/health`

**Usage:**
```bash
kubectl apply -f httproute-by-path-rewrite.yaml
```

**Test:**
```bash
curl http://example-app.com/api/go
curl http://example-app.com/api/python
```

### 4. Header Modification (`httproute-header-modify.yaml`)

Routes traffic with response header modification:

- Adds CORS headers (`Access-Control-Allow-Origin`, etc.)
- Adds custom headers (`X-Custom-Header`)
- Combines URL rewrite and header modification

**Usage:**
```bash
kubectl apply -f httproute-header-modify.yaml
```

**Test:**
```bash
curl -v http://example-app.com/api/go
# Check response headers
```

### 5. TLS/HTTPS Routing (`httproute-with-tls.yaml`)

Routes traffic through both HTTP and HTTPS listeners:

- Binds to both `http` and `https` listeners
- Requires TLS certificate (see `../00_installation/self-sign_certificate/`)

**Usage:**
```bash
kubectl apply -f httproute-with-tls.yaml
```

**Test:**
```bash
curl https://example-app.com/api/go -k
```

## Common HTTPRoute Fields

### parentRefs
References the Gateway and listener:
```yaml
parentRefs:
  - name: gateway-api
    sectionName: http  # or https
    kind: Gateway
```

### hostnames
List of hostnames this route matches:
```yaml
hostnames:
  - example-app.com
```

### rules
Defines matching and routing rules:
```yaml
rules:
  - matches:
      - path:
          type: PathPrefix
          value: /api
    filters:
      - type: URLRewrite
    backendRefs:
      - name: go-svc
        port: 5000
```

## Path Matching Types

- **Exact**: Matches the exact path only
- **PathPrefix**: Matches the path and all subpaths

## Filters

### URLRewrite
Rewrites the URL path before forwarding:
```yaml
filters:
  - type: URLRewrite
    urlRewrite:
      path:
        type: ReplacePrefixMatch
        replacePrefixMatch: /
```

### ResponseHeaderModifier
Modifies response headers:
```yaml
filters:
  - type: ResponseHeaderModifier
    responseHeaderModifier:
      add:
        - name: X-Custom-Header
          value: "value"
```

## Verify Routes

Check HTTPRoute status:

```bash
# List all routes
kubectl get httproute

# Describe a route
kubectl describe httproute go-route

# Check route status
kubectl get httproute -o yaml
```

## Testing

After applying routes, test with:

```bash
# Using hostname
curl -H "Host: example-app.com" http://localhost/api/go

# Using local hosts file
curl http://example-app.com/api/go

# With HTTPS
curl -k https://example-app.com/api/go
```

## Notes

- Only one HTTPRoute example should be active at a time for the same hostname/path combination
- Delete previous routes before applying new ones:
  ```bash
  kubectl delete httproute --all
  ```

