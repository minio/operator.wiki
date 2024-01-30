* Create cluster

```
createcluster nodeport
```

* install operator

```
installoperator nodeport
```

* install tenant lite

```
installtenant nodeport
```

* increase from 1 pool to 2 pools

<img width="1840" alt="Screenshot 2024-01-29 at 3 37 06 PM" src="https://github.com/cniackz/public/assets/6667358/db63baee-0389-4ef3-b552-9ca00fd08f6e">

* Wait couple of minutes until is ready:

<img width="1840" alt="Screenshot 2024-01-29 at 3 44 25 PM" src="https://github.com/cniackz/public/assets/6667358/5b574c9b-f177-4f07-82bd-0c4369772dad">

* Get status:

```sh
mc alias set myminio https://localhost:30081 minio minio123 --insecure
mc admin decommission status myminio --insecure
```

> Expected:

```sh
$ mc admin decommission status myminio --insecure
┌─────┬───────────────────────────────────────────────────────────────────────────────────────┬────────────────────────┬────────┐
│ ID  │ Pools                                                                                 │ Raw Drives Usage       │ Status │
│ 1st │ https://myminio-pool-0-{0...3}.myminio-hl.tenant-lite.svc.cluster.local/export{0...1} │ 16.2% (total: 332 GiB) │ Active │
│ 2nd │ https://myminio-pool-1-{0...3}.myminio-hl.tenant-lite.svc.cluster.local/export{0...1} │ 16.2% (total: 332 GiB) │ Active │
└─────┴───────────────────────────────────────────────────────────────────────────────────────┴────────────────────────┴────────┘
```

* Start Decommission:

```sh
mc admin decommission start myminio/ https://myminio-pool-0-{0...3}.myminio-hl.tenant-lite.svc.cluster.local/export{0...1} --insecure
```

> Expected:


```
$ mc admin decommission start myminio/ https://myminio-pool-0-{0...3}.myminio-hl.tenant-lite.svc.cluster.local/export{0...1} --insecure
Decommission started successfully for `https://myminio-pool-0-{0...3}.myminio-hl.tenant-lite.svc.cluster.local/export{0...1}`.
```

* Monitor until complete:


```sh
$ mc admin decommission status myminio/ --insecure
┌─────┬───────────────────────────────────────────────────────────────────────────────────────┬────────────────────────┬──────────┐
│ ID  │ Pools                                                                                 │ Raw Drives Usage       │ Status   │
│ 1st │ https://myminio-pool-0-{0...3}.myminio-hl.tenant-lite.svc.cluster.local/export{0...1} │ 16.2% (total: 332 GiB) │ Complete │
│ 2nd │ https://myminio-pool-1-{0...3}.myminio-hl.tenant-lite.svc.cluster.local/export{0...1} │ 16.2% (total: 332 GiB) │ Active   │
└─────┴───────────────────────────────────────────────────────────────────────────────────────┴────────────────────────┴──────────┘
```

* Remove decommissioned pool from tenant spec

```
k edit tenant storage-lite -n tenant-lite
```

<img width="1838" alt="Screenshot 2023-02-03 at 5 51 15 PM" src="https://user-images.githubusercontent.com/6667358/216725889-d05d2acb-96a5-4cf3-928a-2c32f14183fd.png">

<img width="1838" alt="Screenshot 2023-02-03 at 5 51 28 PM" src="https://user-images.githubusercontent.com/6667358/216725908-0a338c6b-afeb-40d3-b24c-6c769f09b32c.png">

```
Cesars-MacBook-Pro:~ cniackz$ k edit tenant storage-lite -n tenant-lite
tenant.minio.min.io/storage-lite edited
```

<img width="1840" alt="Screenshot 2023-02-03 at 5 51 46 PM" src="https://user-images.githubusercontent.com/6667358/216725942-45680b53-2ca7-4b63-87e0-392737ceb97f.png">

* Operator log:

```
I0130 15:18:40.193678       1 event.go:298] Event(v1.ObjectReference{Kind:"Tenant", Namespace:"tenant-lite", Name:"myminio", UID:"58a44125-aff4-4b93-8b7f-95367bc4fceb", APIVersion:"minio.min.io/v2", ResourceVersion:"2509", FieldPath:""}): type: 'Normal' reason: 'PoolRemoved' Tenant pool myminio-pool-0 removed
```

* Status:

```
$ mc admin decommission status myminio --insecure
┌─────┬───────────────────────────────────────────────────────────────────────────────────────┬────────────────────────┬────────┐
│ ID  │ Pools                                                                                 │ Raw Drives Usage       │ Status │
│ 2nd │ https://myminio-pool-1-{0...3}.myminio-hl.tenant-lite.svc.cluster.local/export{0...1} │ 14.9% (total: 332 GiB) │ Active │
└─────┴───────────────────────────────────────────────────────────────────────────────────────┴────────────────────────┴────────┘
```

* Pods from pool 0 are gone, pods from pool 1 are present:

```
$ k get pods -n tenant-lite
NAME               READY   STATUS    RESTARTS   AGE
myminio-pool-1-0   2/2     Running   0          9m40s
myminio-pool-1-1   2/2     Running   0          9m43s
myminio-pool-1-2   2/2     Running   0          9m46s
myminio-pool-1-3   2/2     Running   0          10m
```

### Additional Notes:

1. Decommission worked in 4.5.8
2. Decommission worked in 5.0.11