Setting `PPTP` on ubuntu 20.04 based on this instruction [PPTPServer](https://help.ubuntu.com/community/PPTPServer), but two points to notice:
- To configure the pptpd
  ```
  # sudo nano /etc/pptpd.conf
  ```
- When `Add server IP and client IP to the file /etc/pptpd.conf` part, make sure `localip 192.168.0.1` is different from your router's IP address.
- For `Add forward rule in iptables` part, instead of editing `/etc/rc.local`, we can just do `sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE`