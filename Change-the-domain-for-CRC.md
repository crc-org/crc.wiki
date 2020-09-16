# Note: This is an unsupported document, something we tried and it works. These steps are not part of OpenShift official documents.

By default we have default route for apps is `apps-crc.testing` and for API server `api.crc.testing`, Some users want to use a different domain and as long as it resolve the Instance IP, a user should able to change the domain name.

In these steps we are using `<VM_IP>.nip.io` on Linux box where `ip` is set to `192.168.130.11`

```bash
$ oc patch -p '{"spec": {"domain": "192.168.130.11.nip.io"}}' ingresses.config.openshift.io cluster --type=merge

$ oc delete --namespace=openshift-ingress-operator ingresscontroller/default

# Wait for some time because auth operator reconcile and you might get `Unauthorized` issue.

$ cat <<EOF | oc apply -n openshift-ingress-operator -f -
apiVersion: operator.openshift.io/v1
kind: IngressController
metadata:
  name: default
  namespace: openshift-ingress-operator
spec:
  replicas: 1
  domain: 192.168.130.11.nip.io
EOF

$ oc patch -p '{"spec": {"host": "console-openshift-console.192.168.130.11.nip.io"}}' route console -n openshift-console --type=merge
$ oc patch -p '{"spec": {"host": "downloads-openshift-console.192.168.130.11.nip.io"}}' route downloads -n openshift-console --type=merge
$ oc patch -p '{"spec": {"host": "default-route-openshift-image-registry.192.168.130.11.nip.io"}}' route default-route -n openshift-image-registry --type=merge
$ oc patch -p '{"status": {"apiServerURL": "https://api.192.168.130.11.nip.io:6443"}}' infrastructures.config.openshift.io cluster --type=merge

# Wait till all the operator reconcile and in Available state (no progressing or degraded state)
$ oc get co
NAME                                       VERSION   AVAILABLE   PROGRESSING   DEGRADED   SINCE
authentication                             4.5.9     True        False         False      3d
cloud-credential                           4.5.9     True        False         False      3d1h
cluster-autoscaler                         4.5.9     True        False         False      3d
config-operator                            4.5.9     True        False         False      3d
console                                    4.5.9     True        False         False      67m
csi-snapshot-controller                    4.5.9     True        False         False      3d
dns                                        4.5.9     True        False         False      81m
etcd                                       4.5.9     True        False         False      3d1h
image-registry                             4.5.9     True        False         False      3d
ingress                                    4.5.9     True        False         False      75m
insights                                   4.5.9     True        False         False      3d
kube-apiserver                             4.5.9     True        False         False      3d1h
kube-controller-manager                    4.5.9     True        False         False      3d1h
kube-scheduler                             4.5.9     True        False         False      3d1h
kube-storage-version-migrator              4.5.9     True        False         False      3d1h
machine-api                                4.5.9     True        False         False      3d
machine-approver                           4.5.9     True        False         False      3d1h
machine-config                             4.5.9     True        False         False      3d1h
marketplace                                4.5.9     True        False         False      81m
monitoring                                 4.5.9     True        False         False      3d
network                                    4.5.9     True        False         False      3d1h
node-tuning                                4.5.9     True        False         False      3d1h
openshift-apiserver                        4.5.9     True        False         False      69m
openshift-controller-manager               4.5.9     True        False         False      3d
openshift-samples                          4.5.9     True        False         False      3d
operator-lifecycle-manager                 4.5.9     True        False         False      3d1h
operator-lifecycle-manager-catalog         4.5.9     True        False         False      3d1h
operator-lifecycle-manager-packageserver   4.5.9     True        False         False      68m
service-ca                                 4.5.9     True        False         False      3d1h
storage                                    4.5.9     True        False         False      3d
```

Try to login to cluster using the new api URI
```bash
# Get the kubeadmin user password
$ crc console --credentials

$ oc login -u kubeadmin -p <password> https://api.192.168.130.11.nip.io:6443
The server is using a certificate that does not match its hostname: x509: certificate is valid for kubernetes, kubernetes.default, kubernetes.default.svc, kubernetes.default.svc.cluster.local, openshift, openshift.default, openshift.default.svc, openshift.default.svc.cluster.local, 172.25.0.1, not api.192.168.130.11.nip.io
You can bypass the certificate check, but any data you send to the server could be intercepted by others.
Use insecure connections? (y/n): y
Login successful.

You have access to 57 projects, the list has been suppressed. You can list all projects with 'oc projects'

Using project "default".
```

Try to create a sample app and expose the route
```bash
$ oc new-project demo
$ oc new-app ruby~https://github.com/sclorg/ruby-ex.git
$ oc expose svc/ruby-ex
$ oc get route
NAME      HOST/PORT                            PATH   SERVICES   PORT       TERMINATION   WILDCARD
ruby-ex   ruby-ex-demo.192.168.130.11.nip.io          ruby-ex    8080-tcp                 None

$ curl -Ik ruby-ex-demo.192.168.130.11.nip.io
HTTP/1.1 200 OK
content-type: text/html
content-length: 39559
set-cookie: 5735a0b0e41f7362ba688320968404a3=4268ca9aa18f871004be9c1bd0112787; path=/; HttpOnly
cache-control: private

```