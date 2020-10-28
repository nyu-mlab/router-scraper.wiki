Setting `PPTP` on ubuntu 20.04 based on this instruction [PPTPServer](https://help.ubuntu.com/community/PPTPServer), but two points to notice:
- To configure the pptpd
  ```
  sudo nano /etc/pptpd.conf
  ```
- Add server IP and client IP to the file `/etc/pptpd.conf`, make sure `localip 192.168.0.150` is different from your router's IP address.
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
