### Objective:

To deploy MinIO Operator with Helm

### Relevant links:

* https://github.com/minio/operator/tree/master/helm/operator

### Steps:

1. Delete previous cluster if any:

```sh
kind delete cluster
```

2. Create cluster with Kind:

```sh
kind create cluster --config kind-config.yaml
```

> Where the `kind-config.yaml` is:

```yaml
# four node (two workers) cluster config
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
  - role: worker
  - role: worker
```

3. Deploy MinIO Operator with Helm:

```sh
helm repo add minio https://operator.min.io/
```

```sh
helm install \
  --namespace minio-operator \
  --create-namespace \
  minio-operator minio/operator
```