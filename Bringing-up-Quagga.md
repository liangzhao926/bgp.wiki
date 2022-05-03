1.
 sudo apt install quagga-bgpd
2.
cd /etc/quagga
sudo touch bgpd.conf zebra.conf
3.
sudo service bgpd start

Quagga got a command line shell called vtysh, which is the same style as Cisco IOS.

To run it, the user need to be added to the `quaggavty` group.
```
sudo adduser <user> quaggavty
```
