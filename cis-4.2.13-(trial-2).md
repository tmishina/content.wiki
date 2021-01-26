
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

```json
$ oc get machineconfig 01-master-kubelet -o=jsonpath='{.spec.config.storage}' | jq .
{
  "files": [
    {
      "contents": {
        "source": "data:,"
      },
      "mode": 420,
      "overwrite": true,
      "path": "/etc/kubernetes/cloud.conf"
    },
    {
      "contents": {
        "source": "data:,kind%3A%20KubeletConfiguration%0AapiVersion%3A%20kubelet.config.k8s.io%2Fv1beta1%0Aauthentication%3A%0A%20%20x509%3A%0A%20%20%20%20clientCAFile%3A%20%2Fetc%2Fkubernetes%2Fkubelet-ca.crt%0A%20%20anonymous%3A%0A%20%20%20%20enabled%3A%20false%0AcgroupDriver%3A%20systemd%0AcgroupRoot%3A%20%2F%0AclusterDNS%3A%0A%20%20-%20172.25.0.10%0AclusterDomain%3A%20cluster.local%0AcontainerLogMaxSize%3A%2050Mi%0AmaxPods%3A%20250%0AkubeAPIQPS%3A%2050%0AkubeAPIBurst%3A%20100%0ArotateCertificates%3A%20true%0AserializeImagePulls%3A%20false%0AstaticPodPath%3A%20%2Fetc%2Fkubernetes%2Fmanifests%0AsystemCgroups%3A%20%2Fsystem.slice%0AsystemReserved%3A%0A%20%20cpu%3A%20500m%0A%20%20memory%3A%201Gi%0A%20%20ephemeral-storage%3A%201Gi%0AfeatureGates%3A%0A%20%20APIPriorityAndFairness%3A%20true%0A%20%20LegacyNodeRoleBehavior%3A%20false%0A%20%20NodeDisruptionExclusion%3A%20true%0A%20%20RotateKubeletServerCertificate%3A%20true%0A%20%20SCTPSupport%3A%20true%0A%20%20ServiceNodeExclusion%3A%20true%0A%20%20SupportPodPidsLimit%3A%20true%0AserverTLSBootstrap%3A%20true%0A"
      },
      "mode": 420,
      "overwrite": true,
      "path": "/etc/kubernetes/kubelet.conf"
    }
  ]
}
```

## Check logic
```
kubeletconfig <- kubectl get kubeletconfig
if kubeletconfig is null; then
  kubeletconfig <- /etc/kubernetes/kubelet.conf
fi
tlsCipherSuites <- kubeletconfig.tlsCipherSuites
if tlsCipherSuites is null; then # default cipher suites contains insecure suite
  return FAIL
elif tlsCipherSuites matches INSECURE_CIPHER_SUITES; then
  return FAIL
else
  return PASS
fi
```

## Remediation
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