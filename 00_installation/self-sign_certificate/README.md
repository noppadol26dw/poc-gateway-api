# Installation Guide

## Create Self-Signed TLS Certificate

Generate a self-signed TLS certificate and private key:

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key \
  -out tls.crt \
  -subj "/CN=example-app.com/O=example-app"
```

This creates:
- `tls.key` - Private key
- `tls.crt` - Certificate (valid for 365 days)

## Create Kubernetes TLS Secret

Create a Kubernetes secret from the certificate files:

```bash
kubectl create secret tls secret-tls \
  --cert=tls.crt \
  --key=tls.key \
  -n default
```

### Verify Secret

Check that the secret was created successfully:

```bash
kubectl get secret secret-tls -n default
```

### View Secret Details

```bash
kubectl describe secret secret-tls -n default
```