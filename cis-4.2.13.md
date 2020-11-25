
## commands to be executed
### ingresscontroller
```
oc get --namespace=openshift-ingress-operator ingresscontroller default -o json | jq .status.tlsProfile.ciphers
```
```yaml
template:
    name: yamlfile_value
    vars:
        filepath: /etc/kubernetes/kubelet.conf
        yamlpath: "tlsSecurityProfile"
        values:
            - value: 0
              type: int
              operation: "greater than or equal"
```

### kubeapiserver
### openshiftapiserver
### openshift-authentication
### TLS profile

```
oc get kubeapiservers.operator.openshift.io cluster -o json |jq .spec.observedConfig.servingInfo.cipherSuites
oc get openshiftapiservers.operator.openshift.io cluster -o json |jq .spec.observedConfig.servingInfo.cipherSuites
oc get cm -n openshift-authentication v4-0-config-system-cliconfig -o  jsonpath='{.data.v4\-0\-config\-system\-cliconfig}' | jq .servingInfo.cipherSuites
oc get kubeapiservers.operator.openshift.io cluster -o json |jq .spec.tlsSecurityProfile
```