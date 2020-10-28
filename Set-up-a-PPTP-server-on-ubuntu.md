Setting `PPTP` on ubuntu 20.04 based on this instruction [PPTPServer](https://help.ubuntu.com/community/PPTPServer), but two points to notice:
- To configure the pptpd
  ```
  sudo nano /etc/pptpd.conf
  ```
- Add server IP and client IP to the file `/etc/pptpd.conf`, make sure `localip 192.168.0.1` is different from your router's IP address.
  ```
  localip 192.168.0.150
  remoteip 192.168.0.234-238
  ```
- For `Add forward rule in iptables` part, instead of editing `/etc/rc.local` like the instruction said, we can just do
  ```
  sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
  ```
- And make sure `pptpd` service is runnning
  ```
  service --status-all
  ```
  If not, do
  ```
  sudo /etc/init.d/pptpd restart
  ```
To test this `pptp` server work, we can do a simple lab using Wireshark(This lab is only tested on a local network, you may also run this on AWS EC2 or GENI):
1. Set up a local environment
  ```
            Internet
                *
                *
                |
                |
              Router
            /        \
           /          \
  Ubuntu server	      Client
  [PPTP]              [Go to some webpage]
  [run Wireshark]
  ```
  ```
  Router:         192.168.0.1
  Ubuntu server:  192.168.0.100
  Client:         192.169.0.101
  ```
2. Open Wireshark and start listening to the network traffic. Before Client connects to Server using `PPTP`, you may still see some packets from Client, it is fine. And on the client-side, we can see all packets now are not pass-through the server.
   
    ![Client_before_pptp](https://github.com/serenitydu/serenitydu.github.io/blob/master/image/Client_before_pptp.png)

3. On the client-side, connect to Server using `PPTP` VPN, on the Wireshark, you should see the following packets to indicate that Client and Server are setting `PPTP` connection now.
    Client:

    ![Client_handshake](https://github.com/serenitydu/serenitydu.github.io/blob/master/image/Client_handshake.png)

    Server:

    ![Server_handshake](https://github.com/serenitydu/serenitydu.github.io/blob/master/image/Server_handshake.png)

4. After the `PPTP` connection set up, the client should get a new IP from the server. In this lab, client new IP is `192.168.0.234`. 

    On the client, you will find that almost all packets are `PPTP` between client and server.

    ![Client_after_pptp](https://github.com/serenitydu/serenitydu.github.io/blob/master/image/Client_after_pptp.png)

    And on the server-side, you can see all packets between server and client are using `PPTP`, and client is using its new IP to talk with Internet.

    ![Server_side_packets](https://github.com/serenitydu/serenitydu.github.io/blob/master/image/Server_side_packets.png)