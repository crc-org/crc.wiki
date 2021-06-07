[CodeReady Containers v1.19.0](https://github.com/code-ready/crc/releases) introduces a new network mode that allows users to work with a VPN turned on.  
Instead of using a traditional NAT, it uses a userland network stack. The virtual machine is now seen by the host operating system as a normal application.

Let us know if it works better for you!

## Instructions for Windows

* Cleanup the previous installation of crc.  
Run `crc delete`, `crc cleanup` and remove the folder `$HOME/.crc`
* Remove eventual *.crc.testing records in your hosts file C:\windows\system32\drivers\etc\hosts.
* Activate the vsock network mode.  
 `crc config set network-mode vsock`
* Prepare the host machine  
 `crc setup`
* Run the daemon in a separated terminal  
 `crc daemon`
* Start the virtual machine as usual  
 `crc start`

## Instructions for macOS

Since 1.26.0, the default network mode is now vsock.

* Run the tray application
* Click start or run `crc start`

## Instructions for Linux

* Cleanup the previous installation of crc.  
  Run `crc delete`, `crc cleanup` and remove the folder `$HOME/.crc`
* Remove eventual *.crc.testing records in your hosts file /etc/hosts.  
* Activate the vsock network mode.  
 `crc config set network-mode vsock`
* Prepare the host machine  
 `crc setup`
* Run the daemon in a separated terminal  
 `crc daemon`
* Start the virtual machine as usual  
 `crc start`

## Reaching the host from the VM

You can enable this feature with the config property `host-network-access`.

* Close the application (or the daemon) and the VM.
* crc config set host-network-access true
* Start the application (or the daemon) and the VM.

In your containers, you will be able to use `host.crc.testing` DNS name to reach the host.
It is the equivalent of `host.docker.internal` in Docker Desktop.

## Using with Docker Desktop

You can build your containers with Docker Desktop and push them to the OpenShift registry.
On macOS and Linux, you can directly use `docker login`.

On Windows, this is slightly more complicated. Please follow this guide:
- https://github.com/code-ready/crc/issues/1917#issuecomment-814037029
- or https://github.com/code-ready/crc/issues/2354#issuecomment-851320171

## What to test

* Please turn on your VPN software before and after starting CodeReady Containers. We would like to know if CodeReady Containers behave well and if you can login to the OpenShift console (use `crc console`).
* Deploy a pod that connects to a resource on your VPN network. 

## Limitations

* **FIXED in 1.26.0** User-created routes are not reachable from the host. The DNS record is missing and is not inserted yet automatically in the hosts file.   
* **FIXED in 1.26.0**  Applications deployed on non-https ports are not reachable from the host. Only the port 443 and 6443 are opened and can be used. 
* Don't run Docker Desktop with Kubernetes activated and CodeReady Containers side-by-side. There is a port overlap. 
