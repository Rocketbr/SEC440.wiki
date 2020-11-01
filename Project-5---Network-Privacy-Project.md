# Project 5 - Network Privacy Project

Video Demo: [TCPCrypt Video](https://drive.google.com/file/d/1bCK9EVM5WFwhikBsE8Ld_yANnNT0zA-0/view?usp=sharing)

For this project I used TCPcrypt. TCPcrypt is an old encryption software that needs a GitHub download in order to set it up. Unlike other encryption software, TCPcrypt does not have its own UI. Instead TCPcrypt uses bash files and command lines in order to encrypt all traffic on the network. To see the traffic from TCPcrypt we need to do a tcpdump. If we wanted to view the exact packages ass they appeared we would have to do the following command with the last part being the page we want to see. ``sudo tcpdump -X -s0 host (page)`` 

So what does this encryption software solve? It encrypts all traffic in and out of the network on that device. This means an outside source would not be able to view the traffic on the given device that it is connected to. We can attempt to check the traffic by using Wireshark on a device on the network and see the traffic that goes between them.

Why use it? This encryption software does not make permanent changes to the firewall rules of the device. Instead when the script is launched for tcpcrypt only then does it add firewall changes. TCPcrypt should would regardless if there is a device on the network that does not have support tcpcrypt.

## How to install and setup TCPcrypt

By going over to the website for TCPcrypt you can find the download for the OS that you are using. In this example we will be using Ubuntu Linux. http://www.tcpcrypt.org/download.php click the option for tcpcrypt-0.3-rc1.tar.xz and download it to your preferred location. If you are not interested in using the download option you can use git bash to install a clone of the program instead. Uses the following for that: ``git clone git://github.com/scslab/tcpcrypt.git`` Once your package or clone is extracted onto your machine open up terminal and change your directory to the tcpcrypt file location. Before launching the program we need to install some dependencies, to download the dependencies use apt install then the dependency. Install libnfnetlink, libnetfiliter_queue and finally libcap. Once eacho of these are installed we can continue with the configuration of the TCPcrypt. ``./bootstrap.sh`` then ``./configure`` once this runs we need to compile the information that we have just added so run ``make``. This will take a minute and when it is done all that you need to do is ``sudo ./launch_tcpcryptd.sh``.

Now because tcpcrypt does not have a GUI or UI to confirm that it is running we have to use a tcpdump in order to see the results. A standard tcpdump would be in plain text making it easy to understand, however if TCPcrypt is running on the device the tcpdump should be encrypted and appear harder to understand, it would also say tcpcrypt on the header of each section. 




