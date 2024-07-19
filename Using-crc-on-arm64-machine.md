```
curl -L -O https://github.com/crc-org/crc/releases/download/v2.39.0/crc-linux-arm64.tar.xz
tar -xvf crc-linux-arm64.tar.xz
mkdir $HOME/bin
cp crc-linux-*-arm64/crc $HOME/bin
export PATH=$PATH:$HOME/bin
crc config set skip-check-virt-enabled true
crc config set bundle docker://quay.io/crcont/openshift-bundle:4.16.0
crc setup
crc start
```