With beta-5 release, we found an issue with disk size. It is set default to `15GB` instead of `30GB` like we use to have with our past release (beta-4).

We found out that our bundle creation process was buggy and didn't notified us when `virt-resize` failed :disappointed:. Luckily we have a workaround to get back `30GB` as disk size and you can continue to use `crc` for your experiments.

1. Login to cluster after `crc start` using `kubeadmin` user.
```
$ oc login -u  kubeadmin -p BMLkR-NjA28-v7exC-8bwAk
```

2. Get to the debug shell for a node.
```bash
$ oc debug node/crc-vsqrt-master-0
Starting pod/crc-vsqrt-master-0-debug ...
To use host binaries, run `chroot /host`
If you don't see a command prompt, try pressing enter.
sh-4.2# chroot /host

// Check the disk space
sh-4.2# # df -h /sysroot/
Filesystem      Size  Used Avail Use% Mounted on
/dev/vda3        15G   11G  4.5G  70% /sysroot

// Extend the disk size
sh-4.4# xfs_growfs /sysroot/
meta-data=/dev/vda3              isize=512    agcount=4, agsize=982848 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=1        finobt=1, sparse=1, rmapbt=0
         =                       reflink=1
data     =                       bsize=4096   blocks=3931392, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0, ftype=1
log      =internal log           bsize=4096   blocks=2560, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
data blocks changed from 3931392 to 7863488

// Check the disk size again.
sh-4.4# df -h /sysroot/
Filesystem      Size  Used Avail Use% Mounted on
/dev/vda3        30G   11G   20G  36% /sysroot
```

**If you get following error when getting into debug shell then better to delete the cluster `crc delete` and `crc start` because your disk space inside the VM is already full and container not able to run.**
```bash
$ oc debug node/crc-vsqrt-master-0                                                                                                                       
Starting pod/crc-vsqrt-master-0-debug ...
To use host binaries, run `chroot /host`

Removing debug pod ...
Error from server (BadRequest): container "container-00" in pod "crc-vsqrt-master-0-debug" is not available
```