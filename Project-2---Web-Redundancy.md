**Project 2 - Web Redundancy**

* Added web02 with the IP of 10.0.5.101.

* Added port forwarding from port 80 to port 8080 on 10.0.6.10 (vyos1/2)

* Added eth2 to both vyos1/2 with ip of 10.0.6.3/24 (vyos 1) and 10.0.6.2/24(vyos 2)


On the haproxy config add the following code to the end of the file:

frontend http_front

   bind *:8080

   default_backend http_back

   backend http_back

   balance roundrobin
   
   server server1 10.0.5.100:80 check

   server server2 10.0.5.101:80 check