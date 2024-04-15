### Steps:

1. Create a cluster in kind

```shell
createcluster
```

2. Compile latest operator code:

```sh
cd ~/operator
make
```

3. Copy latest image to nodes:

```shell
kind load docker-image <image>
```

4. Install Operator:

```shell
installoperator
```

5. Enable STS:

```shell
kubectl -n minio-operator set env deployment/minio-operator OPERATOR_STS_ENABLED=on
```

6. Set latest image on Operator deployment

7. Deploy tenant:

```shell
kustomize build github.com/minio/operator/examples/kustomization/sts-example/tenant > tenant.yaml
kubectl apply -f tenant.yaml
```

8. Deploy MinIOJob:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: mc-job-sa
  namespace: minio-tenant-1
---
apiVersion: sts.min.io/v1alpha1
kind: PolicyBinding
metadata:
  name: mc-job-bingding
  namespace: minio-tenant-1
spec:
  application:
    serviceaccount: mc-job-sa
    namespace: minio-tenant-1
  policies:
    - consoleAdmin
---
apiVersion: job.min.io/v1alpha1
kind: MinIOJob
metadata:
  name: minio-test-job
  namespace: minio-tenant-1
spec:
  serviceAccountName: mc-job-sa
  tenant:
    name: myminio
    namespace: minio-tenant-1
  commands:
    - op: make-bucket
      args:
        name: memes
```

<img width="1840" alt="Screenshot 2024-04-15 at 3 04 27 PM" src="https://github.com/cniackz/public/assets/6667358/1f044a3a-f13e-4d22-b4dc-a0f43e4e9927">


