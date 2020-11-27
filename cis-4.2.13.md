
## Rules

implement rule described in [the CIS Benchmark for OpenShift 4.2.13](https://workbench.cisecurity.org/sections/514741/recommendations/839648).

### ingresscontroller
#### raw command
```
oc get --namespace=openshift-ingress-operator ingresscontroller default -o json | jq .status.tlsProfile.ciphers
```

#### OVAL (rule.yaml) implementation
- https://github.com/tmishina/content/blob/kubelet_configure_tls_cipher_suites/applications/openshift/kubelet/kubelet_configure_tls_cipher_suites/rule.yml

#### required change in compliance-operator
Add new rule to `api-resource-collector` role.
- https://github.com/openshift/compliance-operator/blob/master/deploy/role.yaml

#### issue
multiple entries in `values` causes following error.

```
$ oc logs -f platform-scan-api-checks-pod -c scanner
HOSTROOT not set, using normal oscap
Running oscap-chroot as oscap xccdf eval --fetch-remote-resources --profile xccdf_org.ssgproject.content_profile_cis --results-arf /tmp/report-arf.xml /content/ssg-ocp4-ds.xml
The scanner returned 1
OpenSCAP Error: File '/content/ssg-ocp4-ds.xml' line 8128: Element '{http://oval.mitre.org/XMLSchema/oval-definitions-5}field': Duplicate key-sequence ['#'] in unique identity-constraint '{http://oval.mitre.org/XMLSchema/oval-definitions-5#independent}UniqueYamlFileValueFieldName'.
 [/builddir/build/BUILD/openscap-1.3.4/src/XCCDF/xccdf_session.c:681]
File '/content/ssg-ocp4-ds.xml' line 8129: Element '{http://oval.mitre.org/XMLSchema/oval-definitions-5}field': Duplicate key-sequence ['#'] in unique identity-constraint '{http://oval.mitre.org/XMLSchema/oval-definitions-5#independent}UniqueYamlFileValueFieldName'.
 [/builddir/build/BUILD/openscap-1.3.4/src/XCCDF/xccdf_session.c:681]
...
Invalid SCAP Source Datastream (1.3) content in /content/ssg-ocp4-ds.xml. [/builddir/build/BUILD/openscap-1.3.4/src/source/oscap_source.c:353]
Invalid SCAP Source Datastream (1.3) content in /content/ssg-ocp4-ds.xml [/builddir/build/BUILD/openscap-1.3.4/src/XCCDF/xccdf_session.c:797]
OpenSCAP Error: Unable to open file: '/tmp/report-arf.xml' [/builddir/build/BUILD/openscap-1.3.4/src/source/oscap_source.c:288]
Could not create Result DataStream session: File is not Result DataStream. [/builddir/build/BUILD/openscap-1.3.4/src/DS/ds_rds_session.c:53]
Failed to split given result datastream '/tmp/report-arf.xml'.
The rds-split operation returned 1
```


### kubeapiserver
(TBD)
```
oc get kubeapiservers.operator.openshift.io cluster -o json |jq .spec.observedConfig.servingInfo.cipherSuites
```

### openshiftapiserver
(TBD)
```
oc get openshiftapiservers.operator.openshift.io cluster -o json |jq .spec.observedConfig.servingInfo.cipherSuites
```

### openshift-authentication
(TBD)
```
oc get cm -n openshift-authentication v4-0-config-system-cliconfig -o  jsonpath='{.data.v4\-0\-config\-system\-cliconfig}' | jq .servingInfo.cipherSuites
```

### TLS profile
(TBD)
```
oc get kubeapiservers.operator.openshift.io cluster -o json |jq .spec.tlsSecurityProfile
```