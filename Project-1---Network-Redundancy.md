In this project I worked on the basic setup and connection of the given virtual machines on vcenter. Below I have included the IPs used on each VM along with some of the setup process.



***

| Host | Interface | IP |
| --- | --- | --- |
| xubuntu-wan | eth0 | 10.0.17.34 |
| vyos1 | eth0 | 10.0.17.14 |
| | eth1 | 10.0.5.2/24 |
| vyos2 | eth0 | 10.0.17.54 |
| | eth1 | 10.0.5.3/24 |
| Virtual IP | eth0 | 10.0.17.74 |
| web1 | eth0 | 10.0.5.100 |
| xubuntu-lan | eth0 | 10.0.5.6 |


***

**Vyos1/2 Configuration**

The following rules are set on both vyos1 and vyos2:
_nat_ 

nat source rule 50 outbound-interface eth0 source address 10.0.5.0/24

nat source rule 50 outbound-interface eth0 translation address masquerade

nat destination rule 10 description "port forwarding http wan

_Vrrp_ 

vrrp group Con interface eth0

vrrp group Con virtual-address 10.0.17.74/24

vrrp group Con vrid 10

vrrp group Con interface eth1

vrrp group Con virtual-address 10.0.5.1

vrrp group Con vrid 10

_Protocols_
 
protocols static route 0.0.0.0/0 next-hop 10.0.17.2

_Service_

service ssh port 22