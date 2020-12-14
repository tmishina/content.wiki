
1. login OCP
2. `./utils/build_ds_container.sh -c`
3. login OCP registry: `docker login -u user -p $(oc whoami -t) default-route-openshift-image-registry.apps-crc.testing`
   - with Docker for mac, you may see this error: ``Error saving credentials: error storing credentials - err: exit status 1, out: `User interaction is not allowed.` ``.  use `security unlock-keychain` to unlock a user keychain of macOS.
4. `docker pull default-route-openshift-image-registry.apps-crc.testing/openshift-compliance/openscap-ocp4-ds:latest`
5. `docker tag ...`
6. `oc apply -f ...`

```
