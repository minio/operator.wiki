## No SSO

1. Deploy the pods

```sh
kind delete cluster
kind create cluster --config /Users/cniackz/operator/testing/kind-config.yaml
kubectl apply -k /Users/cniackz/operator/resources
kubectl apply -k "/Users/cniackz/operator/examples/kustomization/tenant-tiny"
kubectl -n minio-operator port-forward svc/console 9090 <----------------------- MinIO Operator Login (This is the Service)
```

2. Get the JWT

```sh
SA_TOKEN=$(kubectl -n minio-operator  get secret $(kubectl -n minio-operator get serviceaccount console-sa -o jsonpath="{.secrets[0].name}") -o jsonpath="{.data.token}" | base64 --decode)
echo $SA_TOKEN
```

3. Go to http://localhost:9090/ and login with above JWT



## With SSO

To be written