1. Fork the repository: https://github.com/redhat-openshift-ecosystem/redhat-marketplace-operators
2. Create a Pull Request: https://github.com/redhat-openshift-ecosystem/redhat-marketplace-operators/pull/163/files

> You can get these files from: `operator/bundles/<pick-latest-version>` or you can create new version with `olm.sh` script.

<img width="1840" alt="Screen Shot 2022-04-21 at 7 56 04 PM" src="https://user-images.githubusercontent.com/6667358/164569421-95438fb7-a659-4b3a-b0a4-46c85473499a.png">

> Notice `minio-operator-rhmp` you have to match this in the `title`, in the `package` and before `clusterserviceversion.yaml`

<img width="1840" alt="Screen Shot 2022-04-21 at 7 58 05 PM" src="https://user-images.githubusercontent.com/6667358/164569566-7ad1c7dc-9c3f-4e81-b955-af4365d25452.png">

> Version has to match in the `title` and in the `path`, no need to put `v` but if you does, then do it in the `title` and in the `path`

3. Make sure to have only one PR open at a time to avoid: https://github.com/redhat-openshift-ecosystem/certification-releases/blob/main/4.9/ga/troubleshooting.md#submission-validation

<img width="1840" alt="Screen Shot 2022-04-21 at 8 07 38 PM" src="https://user-images.githubusercontent.com/6667358/164570238-0b177af3-6e90-4a19-b95a-f693396548eb.png">

