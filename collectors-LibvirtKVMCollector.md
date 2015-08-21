LibvirtKVMCollector
=====

Uses libvirt to harvest per KVM instance stats

#### Dependencies

 * python-libvirt, xml


#### Options - [Generic Options](Configuration)

<table><tr><th>Setting</th><th>Default</th><th>Description</th><th>Type</th></tr>
<tr><td>byte_unit</td><td>byte</td><td>Default numeric output(s)</td><td>str</td></tr>
<tr><td>cpu_absolute</td><td>False</td><td>CPU stats reported as percentage by default, or<br>
as cummulative nanoseconds since VM creation if this is True.</td><td>bool</td></tr>
<tr><td>enabled</td><td>False</td><td>Enable collecting these metrics</td><td>bool</td></tr>
<tr><td>measure_collector_time</td><td>False</td><td>Collect the collector run time in ms</td><td>bool</td></tr>
<tr><td>metrics_blacklist</td><td>None</td><td>Regex to match metrics to block. Mutually exclusive with metrics_whitelist</td><td>NoneType</td></tr>
<tr><td>metrics_whitelist</td><td>None</td><td>Regex to match metrics to transmit. Mutually exclusive with metrics_blacklist</td><td>NoneType</td></tr>
<tr><td>sort_by_uuid</td><td>False</td><td>Use the <uuid> of the instance instead of the<br>
 default <name>, useful in Openstack deploments where <name> is only<br>
specific to the compute node</td><td>bool</td></tr>
<tr><td>uri</td><td>qemu:///system</td><td>The libvirt connection URI. By default it's<br>
'qemu:///system'. One decent option is<br>
'qemu+unix:///system?socket=/var/run/libvirt/libvit-sock-ro'.</td><td>str</td></tr>
</table>

#### Example Output

```
instances.one-1055.libvirt-kvm.cpu.0.time 0 1440161306
instances.one-1055.libvirt-kvm.cpu.total.time 0 1440161306
instances.one-1055.libvirt-kvm.block.vda.write_bytes 4400350208 1440161306
instances.one-1055.libvirt-kvm.block.vda.write_reqs 704885 1440161306
instances.one-1055.libvirt-kvm.block.vda.read_bytes 1932557312 1440161306
instances.one-1055.libvirt-kvm.block.vda.read_reqs 26338 1440161306
instances.one-1055.libvirt-kvm.block.total.write_bytes 4400350208 1440161306
instances.one-1055.libvirt-kvm.block.total.write_reqs 704885 1440161306
instances.one-1055.libvirt-kvm.block.total.read_bytes 1932557312 1440161306
instances.one-1055.libvirt-kvm.block.total.read_reqs 26338 1440161306
instances.one-1055.libvirt-kvm.net.vnet7.rx_packets 284045 1440161306
instances.one-1055.libvirt-kvm.net.vnet7.rx_errors 0 1440161306
instances.one-1055.libvirt-kvm.net.vnet7.rx_bytes 57659534 1440161306
instances.one-1055.libvirt-kvm.net.vnet7.tx_errors 0 1440161306
instances.one-1055.libvirt-kvm.net.vnet7.tx_bytes 48057924 1440161306
instances.one-1055.libvirt-kvm.net.vnet7.tx_drops 0 1440161306
instances.one-1055.libvirt-kvm.net.vnet7.tx_packets 140529 1440161306
instances.one-1055.libvirt-kvm.net.vnet7.rx_drops 0 1440161306
instances.one-1055.libvirt-kvm.net.total.rx_packets 284045 1440161306
instances.one-1055.libvirt-kvm.net.total.rx_errors 0 1440161306
instances.one-1055.libvirt-kvm.net.total.rx_bytes 57659534 1440161306
instances.one-1055.libvirt-kvm.net.total.tx_errors 0 1440161306
instances.one-1055.libvirt-kvm.net.total.tx_bytes 48057924 1440161306
instances.one-1055.libvirt-kvm.net.total.tx_drops 0 1440161306
instances.one-1055.libvirt-kvm.net.total.tx_packets 140529 1440161306
instances.one-1055.libvirt-kvm.net.total.rx_drops 0 1440161306
instances.one-1055.libvirt-kvm.memory.nominal 8589934592 1440161306
instances.one-1055.libvirt-kvm.memory.rss 2637795328 1440161306

```

### This file was generated from the python source
### Please edit the source to make changes

