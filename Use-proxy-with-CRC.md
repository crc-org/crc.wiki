As of now, CRC doesn't provide an easy way to run it behind a proxy. In this post, we will show how to enable proxy for CRC using manual steps.

---
**NOTE**
- You are able to run `crc setup` without any error and able to fetch the `oc` and `machine-driver` binary.
- You are able to run `crc start` without any error, if you see following warning you can ignore it for time being.
```
host -R 3 quay.io
Host quay.io not found: 5(REFUSED)
Host quay.io not found: 5(REFUSED)
```
---

Step-1 Configure `proxy` on the host terminal.
```
$ export http_proxy=<my_proxy>
$ export https_proxy=<my_proxy>
$ export no_proxy=localhost,127.0.0.1,.testing,<VM_IP_Range> (For linux it would be 192.168.130.0/24, For Mac 192.168.64.0/24)

$ crc start
```

Step-2 Configure `proxy` for cluster resource.
```bash
# Login to cluster as kubeadmin user
$ oc login -u kubeadmin -p <password> https://api.crc.testing:6443

# Edit the proxy resource only change the spec (192.168.64.0/24 for mac and 192.168.130.0/24 for linux)
$ oc edit proxy
[...]
  spec:
    httpProxy: http://<my_proxy>
    httpsProxy: http://<my_proxy>
    noProxy: .apps-crc.testing,192.168.64.0/24
    trustedCA:
      name: ""
[...]

# Wait for 1-2 mins to cluster to apply changes.
# Add a watch command, it will first error out for auth but soon able to show different cluster operators.
$ watch oc get co

# Once `oc get co` start responding back exit from watch and check the proxy resource.
# Note down the `no-proxy` entry (status field) which should be used in the VM also.
$ oc get proxy -oyaml
apiVersion: v1
items:
- apiVersion: config.openshift.io/v1
  kind: Proxy
  metadata:
    creationTimestamp: "2019-11-22T15:51:55Z"
    generation: 2
    name: cluster
    resourceVersion: "27407"
    selfLink: /apis/config.openshift.io/v1/proxies/cluster
    uid: 02596032-0d40-11ea-912d-525400ae0293
  spec:
    httpProxy: http://<my_proxy>
    httpsProxy: http://<my_proxy>
    noProxy: .apps-crc.testing,192.168.64.0/24
    trustedCA:
      name: ""
  status:
    httpProxy: http://<my_proxy>
    httpsProxy: http://<my_proxy>
    noProxy: .apps-crc.testing,.cluster.local,.svc,10.128.0.0/14,127.0.0.1,172.30.0.0/16,192.168.126.0/24,192.168.64.0/24,api-int.crc.testing,api.crc.testing,etcd-0.crc.testing,localhost
kind: List
metadata:
  resourceVersion: ""
  selfLink: ""
```

Step-3 Change in the CRC VM
```
$ crc ip
$ ssh -i ~/.crc/machines/crc/id_rsa core@<CRC_IP>

<VM> $ sudo cat /etc/systemd/system/kubelet.service.d/10-default-env.conf
[Service]
Environment=HTTP_PROXY=http://<my_proxy>
Environment=HTTPS_PROXY=http://<my_proxy>
Environment=NO_PROXY=.apps-crc.testing,.cluster.local,.svc,10.128.0.0/14,127.0.0.1,172.30.0.0/16,192.168.126.0/24,192.168.64.0/24,api-int.crc.testing,api.crc.testing,etcd-0.crc.testing,localhost

<VM> $ sudo cat /etc/systemd/system/crio.service.d/10-default-env.conf
[Service]
Environment=HTTP_PROXY=http://<my_proxy>
Environment=HTTPS_PROXY=http://<my_proxy>
Environment=NO_PROXY=.apps-crc.testing,.cluster.local,.svc,10.128.0.0/14,127.0.0.1,172.30.0.0/16,192.168.126.0/24,192.168.64.0/24,api-int.crc.testing,api.crc.testing,etcd-0.crc.testing,localhost

<VM> $ sudo systemctl daemon-reload
<VM> $ sudo systemctl restart crio
<VM> $ sudo systemctl restart kubelet
<VM> $ exit
```

Step-4 Try to deploy a basic pod.
```
$ cat test.yaml
apiVersion: v1
kind: Pod
metadata:
  name: test
spec:
  containers:
  - image: fedora
    command:
     - "/bin/sh"
     - "-c"
     - "sleep 6000"
    name: test

$ oc new-project test
$ oc create -f test.yaml
```

[Optional] Step-6 Once you deploy the pod check your proxy server logs it should have entry for your queries.
```
1575302210.675   1057 <System_IP> TCP_TUNNEL/200 3548 CONNECT registry.access.redhat.com:443 pxuser HIER_DIRECT/23.73.90.83 -
1575302212.276   1013 <System_IP> TCP_TUNNEL/200 3522 CONNECT registry.access.redhat.com:443 pxuser HIER_DIRECT/23.73.90.83 -
1575302213.844    940 <System_IP> TCP_TUNNEL/200 5795 CONNECT registry-1.docker.io:443 pxuser HIER_DIRECT/3.210.179.11 -
1575302215.541    959 <System_IP> TCP_TUNNEL/200 9769 CONNECT auth.docker.io:443 pxuser HIER_DIRECT/34.199.77.19 -
1575302217.141    994 <System_IP> TCP_TUNNEL/200 6800 CONNECT registry-1.docker.io:443 pxuser HIER_DIRECT/3.210.179.11 -
1575302218.679    960 <System_IP> TCP_TUNNEL/200 6349 CONNECT registry-1.docker.io:443 pxuser HIER_DIRECT/3.210.179.11 -
1575302220.219    952 <System_IP> TCP_TUNNEL/200 5795 CONNECT registry-1.docker.io:443 pxuser HIER_DIRECT/3.210.179.11 -
1575302221.731    928 <System_IP> TCP_TUNNEL/200 9769 CONNECT auth.docker.io:443 pxuser HIER_DIRECT/34.199.77.19 -
1575302223.343   1023 <System_IP> TCP_TUNNEL/200 6800 CONNECT registry-1.docker.io:443 pxuser HIER_DIRECT/3.210.179.11 -
1575302224.904    970 <System_IP> TCP_TUNNEL/200 6349 CONNECT registry-1.docker.io:443 pxuser HIER_DIRECT/3.210.179.11 -
1575302226.451    954 <System_IP> TCP_TUNNEL/200 5849 CONNECT registry-1.docker.io:443 pxuser HIER_DIRECT/3.210.179.11 -
1575302228.042   1007 <System_IP> TCP_TUNNEL/200 6997 CONNECT production.cloudflare.docker.com:443 pxuser HIER_DIRECT/104.18.122.25 -
1575302229.596    958 <System_IP> TCP_TUNNEL/200 5847 CONNECT registry-1.docker.io:443 pxuser HIER_DIRECT/3.210.179.11 -
```