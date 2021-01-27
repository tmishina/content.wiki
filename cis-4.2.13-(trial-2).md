
## Information
- [TLS configuration in OpenShift Container Platform \- Red Hat Customer Portal](https://access.redhat.com/articles/5348961)

## How OpenShift reads kubelet.conf and handle it as a kubernetes resource

- [2\.2\. kubelet パラメーターを編集するための KubeletConfig CRD の作成 4\.6 \| Red Hat Customer Portal](https://access.redhat.com/documentation/ja-jp/openshift_container_platform/4.6/html/scalability_and_performance/create-a-kubeletconfig-crd-to-edit-kubelet-parameters_)

at the start up, OpenShift reads kubelet.conf, and it registered the content of kubelet.conf as `machineconfig` resources (resource name convention: `xx-{master|worker}-kubelet` where `xx` is sequential number of master/worker starting with `01`).

```
$ oc get machineconfig | grep kubelet
01-master-kubelet                                  721141df0005d407d15b6664982f22be0604eb72   3.1.0             53d
01-worker-kubelet                                  721141df0005d407d15b6664982f22be0604eb72   3.1.0             53d
```

Each resource contains url-encoded `kubelet-conf` content.

## Check logic

```
SECURE_CIPHER_SUITES := ["TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384", "TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384", "TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256", "TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256"]

kubeletconfig <- kubectl get kubeletconfig
if kubeletconfig is null; then
  kubeletconfig <- /etc/kubernetes/kubelet.conf
fi

tlsCipherSuites <- kubeletconfig.tlsCipherSuites
if tlsCipherSuites is null; then # default cipher suites contains insecure suite
  return FAIL
else
  for cipherSuite in tlsCipherSuites; do
    if cipherSuites not in SECURE_CIPHER_SUITES; then
      return FAIL
    fi
  return PASS
fi
```

## Remediation
apply `KubeletConfiguration` as described in the article: [TLS configuration in OpenShift Container Platform \- Red Hat Customer Portal](https://access.redhat.com/articles/5348961).

- [definition of KubeletConfiguration](https://godoc.org/k8s.io/kubelet/config/v1beta1#KubeletConfiguration)
- [how to configure TLS Cipher Suites for OpenShift 4.6](https://access.redhat.com/articles/5348961)

## FYI: default content of kubelet.conf

```yaml
kind: KubeletConfiguration
apiVersion: kubelet.config.k8s.io/v1beta1
authentication:
  x509:
    clientCAFile: /etc/kubernetes/kubelet-ca.crt
  anonymous:
    enabled: false
cgroupDriver: systemd
cgroupRoot: /
clusterDNS:
  - 172.25.0.10
clusterDomain: cluster.local
containerLogMaxSize: 50Mi
maxPods: 250
kubeAPIQPS: 50
kubeAPIBurst: 100
rotateCertificates: true
serializeImagePulls: false
staticPodPath: /etc/kubernetes/manifests
systemCgroups: /system.slice
systemReserved:
  cpu: 500m
  memory: 1Gi
  ephemeral-storage: 1Gi
featureGates:
  APIPriorityAndFairness: true
  LegacyNodeRoleBehavior: false
  NodeDisruptionExclusion: true
  RotateKubeletServerCertificate: true
  SCTPSupport: true
  ServiceNodeExclusion: true
  SupportPodPidsLimit: true
serverTLSBootstrap: true


```