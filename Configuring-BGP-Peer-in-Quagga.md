Here's some tips and samples in vtysh.

* `config t` to enter config mode.
* `exit` to exit the current mode.
* `show " commands can't run in the config mode.
* `show running1` displays the current running config.
* `write` to save the current config.

Here's a sample config of ipv6 bgp neighbor.
```
bgp# show running
Building configuration...

Current configuration:
!
log file /var/log/quagga/quagga.log
!
interface ens3
!
interface ens4
!
interface lo
!
router bgp 300
 bgp router-id 88.0.0.1
 neighbor fd00:9904::3ee remote-as 200
 neighbor fd00:9904::3ee interface ens4
 no neighbor fd00:9904::3ee activate
!
 address-family ipv6
 neighbor fd00:9904::3ee activate
 exit-address-family
 exit
!
ip forwarding
ipv6 forwarding
!
line vty
!
end
bgp# wr
Building Configuration...
Configuration saved to /etc/quagga/zebra.conf
Configuration saved to /etc/quagga/bgpd.conf
[OK]
```

The following shows the peering is up.
```
bgp# show ip bgp sum
No IPv4 neighbor is configured
bgp# show ipv6 bgp sum
BGP router identifier 88.0.0.1, local AS number 300
RIB entries 0, using 0 bytes of memory
Peers 1, using 9088 bytes of memory

Neighbor        V         AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
fd00:9904::3ee  4   200       6      64        0    0    0 00:00:26        0

Total number of neighbors 1

Total num. Established sessions 1
Total num. of routes received     0
```
