### Objective:

To demonstrate the process of creating a new tag for the Operator.

> In few words:

`RELEASE=4.5.8 make release`
The rest is done by Harsha

### Full Example ran by `celis`:

```shell
createPR operator operator-release
RELEASE=5.0.15 make release
git add .
git commit -m 'Release 5.0.15'
git push
git push --set-upstream origin operator-release
https://github.com/cniackz/operator/pull/new/operator-release
```

### PRs:

* https://github.com/minio/operator/pull/2036
* https://github.com/minio/operator/pull/2077