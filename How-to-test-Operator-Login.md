## No SSO - As end user

1. Deploy the pods

```sh
kind delete cluster
kind create cluster --config ~/operator/testing/kind-config.yaml
kubectl apply -k ~/operator/resources
kubectl apply -k ~/operator/examples/kustomization/tenant-tiny
kubectl -n minio-operator port-forward svc/console 9090 <----------------------- MinIO Operator Login (This is the Service)
```

2. Get the JWT

```sh
SA_TOKEN=$(kubectl -n minio-operator  get secret $(kubectl -n minio-operator get serviceaccount console-sa -o jsonpath="{.secrets[0].name}") -o jsonpath="{.data.token}" | base64 --decode)
echo $SA_TOKEN
```

3. Go to http://localhost:9090/ and login with above JWT

<img width="1840" alt="Screen Shot 2022-04-08 at 1 48 19 PM" src="https://user-images.githubusercontent.com/6667358/162494813-a5577a56-957a-4ce7-b0e2-9e56b5c1ae7f.png">

> As a result you will see:

<img width="1840" alt="Screen Shot 2022-04-08 at 1 48 58 PM" src="https://user-images.githubusercontent.com/6667358/162494891-9c449853-2153-4278-974b-62bddb19e4cd.png">

## No SSO as Front End Engineer in Port 5005

1. Deploy all pods in a cluster:

```sh
kind delete cluster
kind create cluster --config ~/operator/testing/kind-config.yaml
kubectl apply -k ~/operator/resources
kubectl apply -k ~/operator/examples/kustomization/tenant-tiny
```

2. Proxy to get access to internal API

```sh
kubectl proxy
```

```
                                                                  Your host
    +--------------------------------------------------+     +-----------------+
    |                                                  |     |                 |
    | k8s     +----------------------------------------+-----+--8001--+        |
    |         |                                        |     |        |        |
    |  +------+---+        +---------------------+     |     |        |        |
    |  | k8s  |   |        | MINIO NAMESPACE     |     |     |        |        |
    |  | API      |        |                     |     |     |        |        |
    |  |          |        |   +------------+    |     |     |  +------------+ |
    |  +----------+        |   | OPERATOR   |    |     |     |  | OPERATOR   | |
    |                      |   +------------+    |     |     |  +------------+ | 
    |                      |   +------------+    |     |     |  +------------+ |
    |                      |   | O-CONSOLE  |    |     |     |  | O-CONSOLE  | |
    |                      |   +------------+    |     |     |  +------------+ |
    |                      +---------------------+     |     |                 |
    |                                                  |     |                 |
    |                  +----------------------------+  |     |                 |
    |                  | TENANT NAMESPACE           |  |     |                 |
    |                  |                            |  |     |                 |
    |                  |                            |  |     |                 |
    |                  +----------------------------+  |     |                 |
    +--------------------------------------------------+     +-----------------+
```
3. To run console server in operator mode:

```sh
cd ~/console
make install
~/go/bin/console operator
```

4. To open React Page in port 5005 for JS Debug:

```sh
cd ~/console/portal-ui
yarn install
yarn build
yarn run start
```

5. Login with `any password` in the UI on port 5005 (Because of the proxy you can use any password only here):

<img width="1840" alt="Screen Shot 2022-04-08 at 2 48 05 PM" src="https://user-images.githubusercontent.com/6667358/162503019-d911eecb-62ea-45d8-b7f2-fe33a5736371.png">

> You should see:

<img width="1840" alt="Screen Shot 2022-04-08 at 2 48 19 PM" src="https://user-images.githubusercontent.com/6667358/162503050-4192405d-1696-4478-820f-1618b72f0547.png">

## With SSO as Front End Engineer in Port `5005`

1. Deploy all pods in a cluster:

```sh
kind delete cluster
kind create cluster --config ~/operator/testing/kind-config.yaml
kubectl apply -k ~/operator/resources
kubectl apply -k ~/operator/examples/kustomization/tenant-tiny
```

2. Proxy to get access to internal API

```sh
kubectl proxy
```

```
                                                                  Your host
    +--------------------------------------------------+     +-----------------+
    |                                                  |     |                 |
    | k8s     +----------------------------------------+-----+--8001--+        |
    |         |                                        |     |        |        |
    |  +------+---+        +---------------------+     |     |        |        |
    |  | k8s  |   |        | MINIO NAMESPACE     |     |     |        |        |
    |  | API      |        |                     |     |     |        |        |
    |  |          |        |   +------------+    |     |     |  +------------+ |
    |  +----------+        |   | OPERATOR   |    |     |     |  | OPERATOR   | |
    |                      |   +------------+    |     |     |  +------------+ | 
    |                      |   +------------+    |     |     |  +------------+ |
    |                      |   | O-CONSOLE  |    |     |     |  | O-CONSOLE  | |
    |                      |   +------------+    |     |     |  +------------+ |
    |                      +---------------------+     |     |                 |
    |                                                  |     |                 |
    |                  +----------------------------+  |     |                 |
    |                  | TENANT NAMESPACE           |  |     |                 |
    |                  |                            |  |     |                 |
    |                  |                            |  |     |                 |
    |                  +----------------------------+  |     |                 |
    +--------------------------------------------------+     +-----------------+
```
3. To run console server in operator mode with `Single Sign On` enabled:

> As `MinIO` Employee, you can get `Auth 0` from Lenin at our Google Drive document.

```sh
export CONSOLE_ACCESS_KEY=YOURCONSOLEACCESS
export CONSOLE_SECRET_KEY=YOURCONSOLESECRET
export CONSOLE_HMAC_JWT_SECRET=YOURJWTSIGNINGSECRET
export CONSOLE_PBKDF_PASSPHRASE=SECRET
export CONSOLE_PBKDF_SALT=SECRET
export CONSOLE_M3_HOSTNAME=http://localhost:8787
export CONSOLE_HOSTNAME=0.0.0.0
export CONSOLE_IDP_URL=https://<some-url>/.well-known/openid-configuration
export CONSOLE_IDP_CLIENT_ID=<the-id>
export CONSOLE_IDP_SECRET=<the-secret>
export CONSOLE_IDP_CALLBACK=http://localhost:5005/oauth_callback
export CONSOLE_OPERATOR_SA_TOKEN=<JWT>
export CGO_ENABLED=0
cd ~/console
make install
~/go/bin/console operator
```

4. To open React Page in port 5005 for JS Debug:

```sh
cd ~/console/portal-ui
yarn install
yarn build
yarn run start
```

5. Login with via `SSO` method:

<img width="1840" alt="Screen Shot 2022-04-08 at 3 05 33 PM" src="https://user-images.githubusercontent.com/6667358/162508177-87b8550f-e00c-4eb6-9c7b-a53437c7664f.png">

> You should see below after clicking in the button or some similar page depending on the `IDP` selected (For Employee's credentials ask Lenin):

<img width="1798" alt="Screen Shot 2022-04-08 at 3 06 41 PM" src="https://user-images.githubusercontent.com/6667358/162508405-281148eb-d753-40e5-a3ac-a31fa995b8d0.png">

> Then you should see the Operator Page

<img width="1840" alt="Screen Shot 2022-04-08 at 2 48 19 PM" src="https://user-images.githubusercontent.com/6667358/162503050-4192405d-1696-4478-820f-1618b72f0547.png">