M1 support is [work in progress](https://github.com/code-ready/crc/issues/2480), and will be limited to podman bundles in the foreseeable future because of page size incompatibilities between the M1 virtualization hardware and RHEL kernel.

# How to test

To test M1 support, you need this branch https://github.com/cfergeau/crc/tree/macos-vf:
```
git clone https://github.com/cfergeau/crc/tree/macos-vf
cd crc
make m1
./out/macos-arm64/crc setup
./out/macos-arm64/crc start
```

This will download the [`vfkit`](https://github.com/code-ready/vfkit) binary and an arm64 podman bundle.

If you need to test the tray or the installer, you need to ask @praveenkumar to add explanations to this page.

# Technical details

The bundle was built on an arm64 linux machine with https://github.com/code-ready/snc/pull/503.
It's missing a few steps. The linux kernel image ***must*** be uncompressed with `gunzip` or the VM will fail to start without reporting any errors or logs. This also requires the use a raw disk image rather than a qcow2 file which is not implemented yet in this PR.

`vfkit` is a small binary wrapper which maps command line arguments to the API provided by the [macOS virtualization framework](https://developer.apple.com/documentation/virtualization). It does this using the go bindings provided by https://github.com/Code-Hex/vz
The main reason for needing this separate vfkit binary is that when creating VMs with macOS virtualization framework, their lifetime is tied to the process which created them. This is why we need a separate process which will stay alive as long as the VM is needed.

There is no separate machine driver for vfkit, it's integrated directly in crc codebase, similarly to what is done for hyperv.


