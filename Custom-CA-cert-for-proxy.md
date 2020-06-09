As part of CRC, there is currently no automated way for adding the custom proxy CA. Please follow the manual steps to configure it.

- Start the CRC with proxy setting as mentioned [here](https://code-ready.github.io/crc/#starting-codeready-containers-behind-proxy_gsg).
- Create a user-ca-bundle.yaml resource as instructed by [openshift docs](https://docs.openshift.com/container-platform/latest/networking/enable-cluster-wide-proxy.html#nw-proxy-configure-object_config-cluster-wide-proxy):

```
$ cat user-ca-bundle.yaml 
apiVersion: v1
data:
ca-bundle.crt: |
-----BEGIN CERTIFICATE-----
.
.
.
-----END CERTIFICATE-----
kind: ConfigMap
metadata:
name: user-ca-bundle
namespace: openshift-config
```

- Apply the resource to cluster:
```
$ oc apply user-ca-bundle.yaml
```

- Check the status of operators (most of then will go to progressing state and the come back as available:
```
$ oc get co
```

- SSH to crc VM and add the custom cert and run update-ca-trust:
```
$ crc ip
$ ssh -i ~/.crc/machines/crc/id_rsa -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null core@<crc_ip>
$ sudo vi /etc/pki/ca-trust/source/anchors/openshift-config-user-ca-bundle.crt
$ sudo update-ca-trust
$ sudo systemctl restart crio
$ sudo systemctl restart kubelet
```

- Exit from the crc vm and check the operators:
```
$ oc get co
```