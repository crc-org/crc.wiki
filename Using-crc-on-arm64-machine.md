Check the latest release of crc from https://github.com/crc-org/crc/releases which have bundle info like https://github.com/crc-org/crc/releases/tag/v2.41.0 have bundle version of `4.16.7`

```
curl -L -O https://github.com/crc-org/crc/releases/download/<latest_release>/crc-linux-arm64.tar.xz
tar -xvf crc-linux-arm64.tar.xz
mkdir $HOME/bin
cp crc-linux-*-arm64/crc $HOME/bin
export PATH=$PATH:$HOME/bin
crc config set skip-check-virt-enabled true
crc config set bundle docker://quay.io/crcont/openshift-bundle:<bundle_version>
crc setup
crc start
```