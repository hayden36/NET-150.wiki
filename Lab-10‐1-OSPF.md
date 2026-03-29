# Lab 10-1: OSPF Lab

## Summary
This lab involved using OSPF to configure routes on three different routers.


On each router, you must run the following commands from config mode:

```
router ospf 1

# network <network id> <wildcard mask> area <area number>
# for example:

network 192.168.30.0 0.0.0.255 area 0 # for a /24 mask
network 10.10.20.0 0.0.0.255 area 0
```

You can use `show ip ospf neighbor` to show OSPF neighbors that are directly connected to the routers.


## Problems?
No problems were encountered.
