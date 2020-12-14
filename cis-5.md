
## Overview

following controls are ready-to-be-implemented.

- 5.3.1
- 5.5.1


## Controls

### 5.1.1 Ensure that the cluster-admin role is only used where required
count rolebindings and clusterrolebindings to `cluster-admin` role.

```
oc get rolebindings -A | grep cluster-admin
oc get clusterrolebindings | grep cluster-admin
```

### 5.1.2 Minimize access to secrets
count role and clusterrole accessible to secret with `get`, `list` and `watch` verb, and count subjects (user/serviceaccount) which is bound to the role/clusterrole by rolebinding/clusterrolebinding.

Not a straightforward, especially at the first step.


### 5.1.3 Minimize wildcard use in Roles and ClusterRoles
defined in the benchmark spec.

```
# needs verification

oc get roles --all-namespaces -o yaml

for i in $(oc get roles -A -o jsonpath='{.items[*].metadata.name}'); do oc describe clusterrole ${i}; done
Retrieve the cluster roles defined in the cluster and review for wildcards

oc get clusterroles -o yaml

for i in $(oc get clusterroles -o jsonpath='{.items[*].metadata.name}'); do oc describe clusterrole ${i}; done
```

### 5.1.4 Minimize access to create pods
as similar to 5.1.2, count subject which can `create` a pod.

### 5.1.5 Ensure that default service accounts are not actively used
count a pod which is run with `default` service account.

### 5.1.6 Ensure that Service Account Tokens are only mounted where necessary
`oc get pod -A` and `oc get sa -A` and check `automountServiceAccountToken: false`.

### 5.2.1 Minimize the admission of privileged containers
`oc get pod -A` and check `spec.containers[].securityContext.privileged: true` does not exist.

### 5.2.2 Minimize the admission of containers wishing to share the host process ID namespace
```
Get the set of SCCs with the following command:

oc get scc
For each SCC, check whether Allow Host PID is true:

for i in `oc get scc --template '{﻿{range .items}}{﻿{.metadata.name}}{﻿{"\n"}}{﻿{end}}'`; do echo "$i"; oc describe scc $i | grep "Allow Host PID"; done
```

### 5.2.2 Minimize the admission of containers wishing to share the host process ID namespace
Pods defined with Allow Host PID: true will not be permitted unless they are run under a specific SCC.

```
Get the set of SCCs with the following command:

oc get scc
For each SCC, check whether Allow Host PID is true:

for i in `oc get scc --template '{﻿{range .items}}{﻿{.metadata.name}}{﻿{"\n"}}{﻿{end}}'`; do echo "$i"; oc describe scc $i | grep "Allow Host PID"; done
```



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

## OVAL Functions

- [OVAL Core Definition Schema Element Dictionary](https://oval.mitre.org/language/version5.10/ovaldefinition/documentation/oval-definitions-schema.html#ArithmeticEnumeration) - count elements