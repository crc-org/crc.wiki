CodeReady Containers 1.26.0 brings Podman 2.2.1 to your machine. It works on Linux, macOS and Windows.

You can build, run and share containers now. 

## Usage

* `crc setup`
* `crc start`
* `eval $(crc podman-env)`
* `podman version` (macOS/Windows) or `podman-remote version` (Linux)

## Limitations

* It exposes the **rootless** podman socket of the virtual machine
* It still require to have the full OpenShift cluster running
* Ports are not automatically exposed on the host.
* Bind mounts don't work.

## Known bugs

* Very often, the first run of `podman` fails. It will be fixed with Podman 3.0.