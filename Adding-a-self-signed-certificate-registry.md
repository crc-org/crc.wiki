CodeReady Containers does not have any option to configure a self-signed registry. It can be done manually.

To provide the self-signed registry `my.self-signed.registry.com`:

1. Start the cluster and log in to it as `kubeadmin` via `oc`:
```
$ crc start
[...]
INFO You can now run 'crc console' and use these credentials to access the OpenShift web console 
Started the OpenShift cluster
WARN The cluster might report a degraded or error state. This is expected since several operators have been disabled to lower the resource usage. For more information, please consult the documentation

$ eval $(crc oc-env)
$ oc login -u kubeadmin -p <kubeadmin_password> https://api.crc.testing:6443
Login successful.

You have access to 51 projects, the list has been suppressed. You can list all projects with 'oc projects'

Using project "default".
```
Ref: https://docs.openshift.com/container-platform/4.3/openshift_images/image-configuration.html#images-configuration-file_image-configuration

2. Create the configmap which have registry along with it's CA crt in base64 format.
```
$ cat myconfig.yaml 
apiVersion: v1
data:
  my.self-signed.registry.com: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUM2akNDQWRLZ0F3SUJBZ0lCQVRBTkJna3Foa2lHOXcwQkFRc0ZBREFtTVNRd0lnWURWUVFEREJ0dmNHVnUKYzJocFpuUXRjMmxuYm1WeVFERTFPREV5T1RBNE1UVXdIaGNOTWpBd01qQTVNak15TmpVMFdoY05NalV3TWpBMwpNak15TmpVMVdqQW1NU1F3SWdZRFZRUUREQnR2Y0dWdWMyaHBablF0YzJsbmJtVnlRREUxT0RFeU9UQTRNVFV3CmdnRWlNQTBHQ1NxR1NJYjNEUUVCQVFVQUE0SUJEd0F3Z2dFS0FvSUJBUUM5R1lUU2VLSmlzaWFVUFZWOGpscm0KQnR4N2NBNnNGbFB3akpCMDhHN2VWZGxCempVd0RaNTlrVE5sSmJ3ekpYRGN2SWZZRmFiVHQwRzY5ZGlYT2ZteQpmUVp2bTVvZFZMQVJTVm5EcUJmM3FJeW1pTU1SOGlXcXhod1lrYkIrWjVEazhoMm1pUjlGeHlXZy9xL3BEdzBHCnl1cnR1T2VyTWdaMFQ1STBEU1BudmExUFh3SkJWNWx5Ui82NWdDNjJGOEgwSy9NT0luT2ZqZE1pZk1vS2RwQmoKM28rdEYxaXY5MW1RenRZQzR5MEc3WTNwcTc1YmZKYjFYUXcwYnFkWWU0VUx4RGFabkFXN2pScnZkaVNTV2JTZApHMUxsbTFFUjNHanc1eHVOaDdKdzl0YmczRTViUkVNTlI4RFhMQ3hDNDVRYkM4OWxzVFpnSnB6YktLV1VoOUhCCkFnTUJBQUdqSXpBaE1BNEdBMVVkRHdFQi93UUVBd0lDcERBUEJnTlZIUk1CQWY4RUJUQURBUUgvTUEwR0NTcUcKU0liM0RRRUJDd1VBQTRJQkFRQWM4a0loSWdBREFzMTFZcmlZWDNSNnIvSEpHVjVyUmlacjJ2bEwwZjdVREl1dQpYVUE3elJoZ3g1YmVETTg1Sm03cnBWdStmM3cwS1ZUdHo2NkZVNlpSVXg0aWZwWG9GL1JGRnRwVThGcUpSYTBWCj=
kind: ConfigMap
metadata:
  name: myconfigmap
  namespace: openshift-config
```

3. Patch the `image.config.openshift.io` resource and add your self-signed registry details:
```
$ oc patch --type=merge --patch='{
  "spec": {
    "additionalTrustedCA": {
      "name": "myconfigmap"
    },
    "allowedRegistriesForImport": [
      {
        "domainName": "my.self-signed.registry.com",
        "insecure": false
      }
    ]
  }
}' image.config.openshift.io/cluster
image.config.openshift.io/cluster patched
```

4. SSH to the VM and update the registry cert file:

Ref: https://github.com/containers/image/blob/master/docs/containers-certs.d.5.md

```
<CRC-VM> $ sudo mkdir /etc/containers/certs.d/my.self-signed.registry.com

<CRC-VM> $ cat /etc/containers/certs.d/my.self-signed.registry.com/ca.crt
-----BEGIN CERTIFICATE-----
MIIC6jCCAdKgAwIBAgIBATANBgkqhkiG9w0BAQsFADAmMSQwIgYDVQQDDBtvcGVu
c2hpZnQtc2lnbmVyQDE1ODEyOTA4MTUwHhcNMjAwMjA5MjMyNjU0WhcNMjUwMjA3
MjMyNjU1WjAmMSQwIgYDVQQDDBtvcGVuc2hpZnQtc2lnbmVyQDE1ODEyOTA4MTUw
ggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQC9GYTSeKJisiaUPVV8jlrm
Btx7cA6sFlPwjJB08G7eVdlBzjUwDZ59kTNlJbwzJXDcvIfYFabTt0G69diXOfmy
fQZvm5odVLARSVnDqBf3qIymiMMR8iWqxhwYkbB+Z5Dk8h2miR9FxyWg/q/pDw0G
yurtuOerMgZ0T5I0DSPnva1PXwJBV5lyR/65gC62F8H0K/MOInOfjdMifMoKdpBj
3o+tF1iv91mQztYC4y0G7Y3pq75bfJb1XQw0bqdYe4ULxDaZnAW7jRrvdiSSWbSd
zbGoZ2yFNIu+WKvUu8BOnUwFFVqLb8BLXtKbRxuQ
-----END CERTIFICATE-----


<CRC-VM> $ sudo systemctl restart crio
<CRC-VM> $ sudo systemctl restart kubelet
<CRC-VM> $ exit
```

5. If the self signed registry require authentication then you need to follow this step.

Ref: https://docs.openshift.com/container-platform/4.2/openshift_images/managing-images/using-image-pull-secrets.html#images-allow-pods-to-reference-images-from-secure-registries_using-image-pull-secrets

```
$ oc create secret docker-registry mypull --docker-server=my.self-signed.registry.com --docker-username=<username> --docker-password=<password> --docker-email=unused
secret/mypull created

$ oc secrets link default mypull --for=pull


$ oc secrets link builder mypull --for=pull,mount

$ oc new-app --docker-image=my.self-signed.registry.com/test-project1/httpd-example:latest --allow-missing-images --name=world
[...]

--> Creating resources ...
    deploymentconfig.apps.openshift.io "world" created
--> Success
    Run 'oc status' to view your app.

$ oc get pods
NAME             READY   STATUS      RESTARTS   AGE
world-1-6xbpb    1/1     Running     0          2m10s
world-1-deploy   0/1     Completed   0          2m19s
```