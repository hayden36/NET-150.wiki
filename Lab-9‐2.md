# Lab 9-2: Packet Tracer Static Routing, Part II

## Summary
This lab involved creating a network with two routers, adding static routes on each router to access the networks at the opposite router, and pinging machines on each network to ensure that they can be connected.


Each router must be connected. The following commands were run on the routers to add the routes:

On West Router:
```
ip route 154.103.19.128 255.255.255.192 192.168.0.2
ip route 154.103.19.0 255.255.255.128 192.168.0.2
```


On East Router:
```
ip route 154.103.16.0 255.255.254.0 192.168.0.1
ip route 154.103.18.0 255.255.255.0 192.168.0.1
```


## Problems?
No problems were encountered.
