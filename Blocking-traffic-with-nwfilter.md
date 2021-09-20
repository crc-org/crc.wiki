https://github.com/code-ready/crc/issues/1242#issuecomment-629698002

> - blocked UDP port 123 out of my local gateway

Turns out this can be done directly for the crc VM with libvirt on linux
```
$ cat drop-ntp.xml
<filter name='drop-ntp' chain='ipv4'>
  <rule action='drop' direction='out' >
    <ip protocol='udp' dstportstart='123'/>
  </rule>
  <rule action='drop' direction='in' priority='100'>
    <ip protocol='udp' srcportstart='123'/>
  </rule>
</filter>

$ virsh -c qemu:///system net nwfilter-define drop-ntp.xml
$ virsh -c qemu:///system edit crc
```
Then, in crc XML definitions, a `<filterref>` element needs to be added:
```
<domain>
  ...
  <devices>
  ...
    <interface type='network'>
      ...
      <filterref filter='drop-ntp'/>
    </interface>
```

With that in place, we can run the cluster "in the future" by changing this in the domain xml:
```
<clock offset='variable' adjustment='30000' basis='utc'>
```
'adjustment' being a value in seconds. I need to experiment a bit more with this, as to exercise the cert recovery code, we probably need to change the time on the host too, and with NTP blocked, the cluster will probably sync with the host time without needing any changes to that `<clock>` element.