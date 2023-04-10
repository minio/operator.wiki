### Objective:

Describe the Operator's components

### Diagram:

![image](https://user-images.githubusercontent.com/6667358/231009022-8610673f-c1b8-4698-b744-7a4a2444d4ec.png)

### Description:

MinIO Operator in general orchestrate the tenant(s) by deploying `Operator Pod(s)` that control the flow in which Tenant is deployed and maintained. A React UI is show via `Console Pod` and allow end user to interact with the Operator UI to create, edit or delete Tenant(s).

In Tenant's namespace an `initContainer` and a `sidecar` container for MinIO to retrieve the `MINIO_ARGS` for the tenant and to monitor the configurations secret and update it locally as soon as it changes. Additional this `sidecars` will validate if root credentials are missing and if so, error out. `MinIO Containers` will store Objects in `PVs` via `PVCs`.