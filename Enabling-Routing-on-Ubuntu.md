There are many ways to do this, this is only one working.

Edit the following file.
```
sudo nano /etc/sysctl.conf
```

To activate IPv4 IP forwarding, add or uncomment this line:
```
net.ipv4.ip_forward = 1
```
For IPv6, do the same with this line:
```
net.ipv6.conf.all.forwarding=1
```

To apply immediately:
```
sysctl -p /etc/sysctl.conf
```

