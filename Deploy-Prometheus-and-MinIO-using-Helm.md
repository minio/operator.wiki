1. Kill any previous cluster to start clean

```sh
kind delete clusters kind
```

2. Create new cluster

```sh
kind create cluster --config ~/operator/testing/kind-config.yaml
```

3. Create `Operator`:

```sh
kubectl apply -k ~/operator/resources
```

4. Add `Prometheus` in `~/operator/helm/tenant/templates/tenant.yaml`

```sh
  ## Prometheus setup for MinIO Tenant.
  {{ if dig "prometheus" "diskCapacityGB" false . }}
  prometheus:
    image: {{ .prometheus.image | quote }}
    sidecarimage: {{ .prometheus.sidecarimage | quote }}
    initimage: {{ .prometheus.initimage | quote }}
    diskCapacityGB: {{ .prometheus.diskCapacityGB | int }}
    storageClassName: {{ .prometheus.storageClassName }}
    {{- with (dig "annotations" (dict) .) }}
    annotations:
      {{ toYaml . | nindent 4 }}
    {{- end }}
    {{- with (dig "labels" (dict) .) }}
    labels:
      {{ toYaml . | nindent 4 }}
    {{- end }}
    {{- with (dig "nodeSelector" (dict) .) }}
    nodeSelector:
      {{ toYaml . | nindent 4 }}
    {{- end }}
    affinity:
      nodeAffinity: { }
      podAffinity: { }
      podAntiAffinity: { }
    {{- with (dig "resources" (dict) .) }}
    resources:
      {{ toYaml . | nindent 4 }}
    {{- end }}
    serviceAccountName: {{ .prometheus.serviceAccountName | quote }}
    securityContext:
      runAsUser: {{ .prometheus.securityContext.runAsUser | int }}
      runAsGroup: {{ .prometheus.securityContext.runAsGroup | int }}
      runAsNonRoot: {{ .prometheus.securityContext.runAsNonRoot }}
      fsGroup: {{ .prometheus.securityContext.fsGroup | int }}
  {{ end }}
```

5. Put the values in `~/operator/helm/tenant/values.yaml`

```sh
    ## Prometheus setup for MinIO Tenant.
    prometheus:
      image: "" # defaults to quay.io/prometheus/prometheus:latest
      sidecarimage: "" # defaults to alpine
      initimage: "" # defaults to busybox:1.33.1
      diskCapacityGB: 1
      storageClassName: standard
      annotations: { }
      labels: { }
      nodeSelector: { }
      affinity:
        nodeAffinity: { }
        podAffinity: { }
        podAntiAffinity: { }
      resources: { }
      serviceAccountName: ""
      securityContext:
        runAsUser: 1000
        runAsGroup: 1000
        runAsNonRoot: true
        fsGroup: 1000
```

6. Install `tenant` using `helm`:

```sh
cd ~/operator/helm
helm install --debug --namespace tenant-ns \
  --create-namespace tenant ./tenant \
  -f ~/operator/helm/tenant/values.yaml
```


