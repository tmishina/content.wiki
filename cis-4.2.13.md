
## Rules

implement rule described in [the CIS Benchmark for OpenShift 4.2.13](https://workbench.cisecurity.org/sections/514741/recommendations/839648).

### ingresscontroller
- [Understanding the Ingress Operator \| Networking \| OpenShift Container Platform 4\.5](https://docs.openshift.com/container-platform/4.5/networking/ingress-operator.html#nw-ingress-operator-logs_configuring-ingress)
- https://docs.openshift.com/container-platform/4.5/networking/ingress-operator.html#nw-ingress-controller-tls-profiles_configuring-ingress


#### raw command
```
oc get --namespace=openshift-ingress-operator ingresscontroller default -o json | jq .status.tlsProfile.ciphers
```

the issue has been solved (to be updated).

### kubeapiserver
(TBD - similar approach can be used)
```
oc get kubeapiservers.operator.openshift.io cluster -o json |jq .spec.observedConfig.servingInfo.cipherSuites
```

#### remediation
- [unsupportedConfigOverrides in OpenShift Container Platform 4 \- Red Hat Customer Portal](https://access.redhat.com/solutions/5170671)
- [Configure the kube\-apiserver arguments in OpenShift 4 \- Red Hat Customer Portal](https://access.redhat.com/solutions/4728621)
- [KubeAPIServer \[operator\.openshift\.io/v1\] \- Operator APIs \| API reference \| OpenShift Container Platform 4\.5](https://docs.openshift.com/container-platform/4.5/rest_api/operator_apis/kubeapiserver-operator-openshift-io-v1.html)

### openshiftapiserver
(TBD - similar approach can be used)
```
oc get openshiftapiservers.operator.openshift.io cluster -o json |jq .spec.observedConfig.servingInfo.cipherSuites
```

### openshift-authentication
#### raw command
```
oc get cm -n openshift-authentication v4-0-config-system-cliconfig -o  jsonpath='{.data.v4\-0\-config\-system\-cliconfig}' | jq .servingInfo.cipherSuites
```

#### issue
`oc get cm -n openshift-authentication v4-0-config-system-cliconfig` returns following content.

```json
mishina_takuya@MacBook-Pro content-fork % oc get cm -n openshift-authentication v4-0-config-system-cliconfig -o json
{
    "apiVersion": "v1",
    "data": {
        "v4-0-config-system-cliconfig": "{\"admission\":{},\"apiVersion\":\"osin.config.openshift.io/v1\",\"auditConfig\":{\"auditFilePath\":\"\",\"enabled\":false,\"logFormat\":\"\",\"maximumFileRetentionDays\":0,\"maximumFileSizeMegabytes\":0,\"maximumRetainedFiles\":0,\"policyConfiguration\":null,\"policyFile\":\"\",\"webHookKubeConfig\":\"\",\"webHookMode\":\"\"},\"corsAllowedOrigins\":[\"//127\\\\.0\\\\.0\\\\.1(:|$)\",\"//localhost(:|$)\"],\"kind\":\"OsinServerConfig\",\"kubeClientConfig\":{\"connectionOverrides\":{\"acceptContentTypes\":\"\",\"burst\":400,\"contentType\":\"\",\"qps\":400},\"kubeConfig\":\"\"},\"oauthConfig\":{\"alwaysShowProviderSelection\":false,\"assetPublicURL\":\"https://console-openshift-console.apps-crc.testing\",\"grantConfig\":{\"method\":\"deny\",\"serviceAccountMethod\":\"prompt\"},\"identityProviders\":[{\"challenge\":true,\"login\":true,\"mappingMethod\":\"claim\",\"name\":\"htpasswd_provider\",\"provider\":{\"apiVersion\":\"osin.config.openshift.io/v1\",\"file\":\"/var/config/user/idp/0/secret/v4-0-config-user-idp-0-file-data/htpasswd\",\"kind\":\"HTPasswdPasswordIdentityProvider\"}}],\"loginURL\":\"https://api.crc.testing:6443\",\"masterCA\":\"/var/config/system/configmaps/v4-0-config-system-service-ca/service-ca.crt\",\"masterPublicURL\":\"https://oauth-openshift.apps-crc.testing\",\"masterURL\":\"https://oauth-openshift.openshift-authentication.svc\",\"sessionConfig\":{\"sessionMaxAgeSeconds\":300,\"sessionName\":\"ssn\",\"sessionSecretsFile\":\"/var/config/system/secrets/v4-0-config-system-session/v4-0-config-system-session\"},\"templates\":{\"error\":\"/var/config/system/secrets/v4-0-config-system-ocp-branding-template/errors.html\",\"login\":\"/var/config/system/secrets/v4-0-config-system-ocp-branding-template/login.html\",\"providerSelection\":\"/var/config/system/secrets/v4-0-config-system-ocp-branding-template/providers.html\"},\"tokenConfig\":{\"accessTokenMaxAgeSeconds\":86400,\"authorizeTokenMaxAgeSeconds\":300}},\"servingInfo\":{\"bindAddress\":\"0.0.0.0:6443\",\"bindNetwork\":\"tcp\",\"certFile\":\"/var/config/system/secrets/v4-0-config-system-serving-cert/tls.crt\",\"cipherSuites\":[\"TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256\",\"TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256\",\"TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384\",\"TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384\",\"TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256\",\"TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256\"],\"keyFile\":\"/var/config/system/secrets/v4-0-config-system-serving-cert/tls.key\",\"maxRequestsInFlight\":1000,\"minTLSVersion\":\"VersionTLS12\",\"namedCertificates\":[{\"certFile\":\"/var/config/system/secrets/v4-0-config-system-router-certs/apps-crc.testing\",\"keyFile\":\"/var/config/system/secrets/v4-0-config-system-router-certs/apps-crc.testing\",\"names\":[\"*.apps-crc.testing\"]}],\"requestTimeoutSeconds\":300},\"storageConfig\":{\"ca\":\"\",\"certFile\":\"\",\"keyFile\":\"\",\"storagePrefix\":\"\"}}"
    },
    "kind": "ConfigMap",
    "metadata": {...
    }
}
```

We need to parse a string `"{\"admission\":{},...,\"cipherSuites\":[\"TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256\",\"TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256\",\"TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384\",\"TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384\",\"TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256\",\"TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256\"],...` (specified as `.data.v4\-0\-config\-system\-cliconfig`) as a json, and apply path `.servingInfo.cipherSuites` to that json.

Issue: how to express this two-level json parse in `yamlpath` of template `yamlfile_value`? `.data.v4\-0\-config\-system\-cliconfig | .servingInfo.cipherSuites'` may not work correctly.


### TLS profile
(TBD)
```
oc get kubeapiservers.operator.openshift.io cluster -o json |jq .spec.tlsSecurityProfile
```

## Change roles/clusterroles for Compliance Operator
