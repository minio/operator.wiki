1. Download:

* https://github.com/minio/operator/blob/master/helm-releases/operator-5.0.14.tgz
* https://github.com/minio/operator/blob/master/helm-releases/tenant-5.0.14.tgz

2. Install:

```shell
helm install \
     --namespace minio-operator \
     --create-namespace \
     minio-operator ./operator-5.0.14.tgz
```

```shell
helm install \
  --namespace tenant-ns \
  --create-namespace \
  tenant-ns ./tenant-5.0.14.tgz
```