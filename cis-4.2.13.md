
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
```
oc get cm -n openshift-authentication v4-0-config-system-cliconfig -o  jsonpath='{.data.v4\-0\-config\-system\-cliconfig}' | jq .servingInfo.cipherSuites
```

`oc get cm -n openshift-authentication v4-0-config-system-cliconfig` returns following content.

```json
mishina_takuya@MacBook-Pro content-fork % oc get cm -n openshift-authentication v4-0-config-system-cliconfig -o json
{
    "apiVersion": "v1",
    "data": {
        "v4-0-config-system-cliconfig": "{\"admission\":{},\"apiVersion\":\"osin.config.openshift.io/v1\",\"auditConfig\":{\"auditFilePath\":\"\",\"enabled\":false,\"logFormat\":\"\",\"maximumFileRetentionDays\":0,\"maximumFileSizeMegabytes\":0,\"maximumRetainedFiles\":0,\"policyConfiguration\":null,\"policyFile\":\"\",\"webHookKubeConfig\":\"\",\"webHookMode\":\"\"},\"corsAllowedOrigins\":[\"//127\\\\.0\\\\.0\\\\.1(:|$)\",\"//localhost(:|$)\"],\"kind\":\"OsinServerConfig\",\"kubeClientConfig\":{\"connectionOverrides\":{\"acceptContentTypes\":\"\",\"burst\":400,\"contentType\":\"\",\"qps\":400},\"kubeConfig\":\"\"},\"oauthConfig\":{\"alwaysShowProviderSelection\":false,\"assetPublicURL\":\"https://console-openshift-console.apps-crc.testing\",\"grantConfig\":{\"method\":\"deny\",\"serviceAccountMethod\":\"prompt\"},\"identityProviders\":[{\"challenge\":true,\"login\":true,\"mappingMethod\":\"claim\",\"name\":\"htpasswd_provider\",\"provider\":{\"apiVersion\":\"osin.config.openshift.io/v1\",\"file\":\"/var/config/user/idp/0/secret/v4-0-config-user-idp-0-file-data/htpasswd\",\"kind\":\"HTPasswdPasswordIdentityProvider\"}}],\"loginURL\":\"https://api.crc.testing:6443\",\"masterCA\":\"/var/config/system/configmaps/v4-0-config-system-service-ca/service-ca.crt\",\"masterPublicURL\":\"https://oauth-openshift.apps-crc.testing\",\"masterURL\":\"https://oauth-openshift.openshift-authentication.svc\",\"sessionConfig\":{\"sessionMaxAgeSeconds\":300,\"sessionName\":\"ssn\",\"sessionSecretsFile\":\"/var/config/system/secrets/v4-0-config-system-session/v4-0-config-system-session\"},\"templates\":{\"error\":\"/var/config/system/secrets/v4-0-config-system-ocp-branding-template/errors.html\",\"login\":\"/var/config/system/secrets/v4-0-config-system-ocp-branding-template/login.html\",\"providerSelection\":\"/var/config/system/secrets/v4-0-config-system-ocp-branding-template/providers.html\"},\"tokenConfig\":{\"accessTokenMaxAgeSeconds\":86400,\"authorizeTokenMaxAgeSeconds\":300}},\"servingInfo\":{\"bindAddress\":\"0.0.0.0:6443\",\"bindNetwork\":\"tcp\",\"certFile\":\"/var/config/system/secrets/v4-0-config-system-serving-cert/tls.crt\",\"cipherSuites\":[\"TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256\",\"TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256\",\"TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384\",\"TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384\",\"TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256\",\"TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256\"],\"keyFile\":\"/var/config/system/secrets/v4-0-config-system-serving-cert/tls.key\",\"maxRequestsInFlight\":1000,\"minTLSVersion\":\"VersionTLS12\",\"namedCertificates\":[{\"certFile\":\"/var/config/system/secrets/v4-0-config-system-router-certs/apps-crc.testing\",\"keyFile\":\"/var/config/system/secrets/v4-0-config-system-router-certs/apps-crc.testing\",\"names\":[\"*.apps-crc.testing\"]}],\"requestTimeoutSeconds\":300},\"storageConfig\":{\"ca\":\"\",\"certFile\":\"\",\"keyFile\":\"\",\"storagePrefix\":\"\"}}"
    },
    "kind": "ConfigMap",
    "metadata": {
        "creationTimestamp": "2020-11-13T11:33:13Z",
        "labels": {
            "app": "oauth-openshift"
        },
        "managedFields": [
            {
                "apiVersion": "v1",
                "fieldsType": "FieldsV1",
                "fieldsV1": {
                    "f:data": {
                        ".": {},
                        "f:v4-0-config-system-cliconfig": {}
                    },
                    "f:metadata": {
                        "f:labels": {
                            ".": {},
                            "f:app": {}
                        }
                    }
                },
                "manager": "authentication-operator",
                "operation": "Update",
                "time": "2020-11-14T12:22:08Z"
            }
        ],
        "name": "v4-0-config-system-cliconfig",
        "namespace": "openshift-authentication",
        "resourceVersion": "298705",
        "selfLink": "/api/v1/namespaces/openshift-authentication/configmaps/v4-0-config-system-cliconfig",
        "uid": "bd6fb6bd-b8c6-4595-9ed8-3adbf25902e1"
    }
}
```

We need to parse a string `"{\"admission\":{},...,\"cipherSuites\":[\"TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256\",\"TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256\",\"TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384\",\"TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384\",\"TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256\",\"TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256\"],...` (specified as `.data.v4\-0\-config\-system\-cliconfig`) as a json, and apply path `.servingInfo.cipherSuites` to that json.

Issue: how to express this two-level json parse in `yamlpath` of template `yamlfile_value`?


### TLS profile
(TBD)
```
oc get kubeapiservers.operator.openshift.io cluster -o json |jq .spec.tlsSecurityProfile
```