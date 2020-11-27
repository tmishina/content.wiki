2 out of 18 can be immediately implemented.

### 5.3.1 Ensure that the CNI in use supports Network Policies
Ensure that the version of OpenShift is 4.5 or later by the following command.
```
curl https://${api_server}/apis/config.openshift.io/v1/clusteroperators/openshift-apiserver | jq .status.versions
```

### 5.5.1 Configure Image Provenance using image controller configuration parameters
Ensure that `image.config.openshift.io/cluster` is configured as expected.
```
curl https://${api_server}/apis/config.openshift.io/v1/image/cluster
```
