
Problem 1: Redundancy between u1 and u2 crashed mysql a few times.
Solution:(Fixed) Even though I eventually got it working I had to repeat the flush table part of the master server set up twice because I forgot to restart mysql before I sent the file to the secondary server. Further more getting the redundancy working was a great feeling after the secondary server's mysql went down. I had misspelled relay to realy and as a result it killed mysql. Always quadruple check your code!

Problem 2: Initial setup of google athentication (project 1) caused problems with web02 when working on the project 2.
Solution: (Fixed) adding the web02 to the authenticator fixed the connection problem initially had with the haproxys. (Completed before deadline of course.)

Problem 3: When working on Project 3 haproxys keep going back to web01 and web02.
Solution:(Fixed) Didn't realize that the haproxy config was still set to web01 and web02. That was a blunder for an hour.