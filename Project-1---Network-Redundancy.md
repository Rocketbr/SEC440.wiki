In this project I worked on the basic setup and connection of the given virtual machines on vcenter. Below I have included the IPs used on each VM along with some of the setup process.

**_Link to video showing deliverable:_** [Video link here](https://drive.google.com/file/d/10uLjdzONqvyTUBoyw9eWvPaOBksqMf9r/view?usp=sharing)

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

nat destination rule 10 description "port forwarding http wan to web01"

nat destination rule 10 destination port 80

nat destination rule 10 inbound-interface eth0

nat destination rule 10 protocol tcp

nat destination rule 10 translation address 10.0.5.100

nat destination rule 20 description "port forwarding ssh wan to web01"

nat destination rule 20 destination port 22

nat destination rule 20 inbound-interface eth0

nat destination rule 20 protocol tcp

nat destination rule 20 translation address 10.0.5.100


_Vrrp_ 

vrrp group wangroup4 interface eth0

vrrp group wangroup4 virtual-address 10.0.17.74/24

vrrp group wangroup4 vrid 154

vrrp group langroup interface eth1

vrrp group langroup4 virtual-address 10.0.5.1

vrrp group langroup vrid 93

_Protocols_
 
protocols static route 0.0.0.0/0 next-hop 10.0.17.2


***

**Web01 Configuration**

Enable port 22/tcp and port 80/tcp in firewall.

Enable services http, https, and ssh in firewall.

Added google authentication to web01. 
Download google-authentication via sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm

run google-authentication and say yes to to the question. When a pop up appears with the secret key add it to the google authenticator app. Add "auth required pam_google_authenticator.so nullok" to /etc/pam.d/sshd. Also add "ChallengeResponseAuthentication yes" and "AuthenticationMethods keyboard-interactive" to /etc/ssh/sshd_config. Restart sshd service and the connection should be good to go.



***


**Reflection**

What I learned to be the hardest part of this project was the creation and connection of vrrp between the two routers. I at first only added one connection so I did not understand why it wouldn't function on its own. Once I added the priority to the commands it worked as it was intended to do. 