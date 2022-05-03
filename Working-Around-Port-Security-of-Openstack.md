Suppose there is S1 network for Site 1, and S2 for Site 2, and they are connected by a subnetwork of C (which could be access, core or whatever as in Jin's Openstack.)

Openstack has this feature, Port Security, to ban packets from S2 to go on S1, or any other subnetwork. 

So the best way to allow routing inside Openstack networks is to disable this feature on the involved subnets. However, the owner may not allow this. So, we have to use `Allowed Address Pair` to make exceptions.

```
1. Configure S1 as Allowed Address Pair on subnet S2 and C.
2. Configure S2 as Allowed Address Pair on subnet S1 and C.
```

After this, one should be able to ping a node on S2 from a node on S1, and vice versa.

Use `tcpdump` to verify the packets go through the intended path.

```mermaid
erDiagram
    MME1 ||--|| S1Router : "s1 allowing s2"
    S1Router ||--|| S2Router : "C allowing s1, s2"
    AMF2||--|| S2Router : "s2 allowing s1"

```