## Introduction
This experiment captures the packets on the `L2TP` VPN server from the connected computer, cellphone, and Google Home Mini.

## Device information
1. **VPN Server**: Digital Ocean(Ubuntu 16.04)
```
    Server IP Address:      134.209.125.70  
    Server MAC Address:     42:e1:d2:a3:4f:32
```

2. **Router** connect to VPN server
```
    Router IP Address:      174.101.80.17
    Router MAC address:     B4-75-0E-50-CA-0B
```

3. **Computer Client**
```
    Computer IP Address:    192.168.1.101  
    Computer MAC Address:   C0-B5-D7-A2-67-3F
```
4. **Cellphone Client**
```
    Cellphone IP Address:   192.168.1.149
    Cellphone MAC Address:  94-D0-0D-46-58-17
```
5. **Google Home Mini**
```
    IoT device IP Address:   192.168.1.136
    IoT device MAC Address:  F8:0F:F9:90:05:90
```

## pcap file description

For `.pcap` file, I use the following command:
```
tcpdump -s 0 -n -e -i eth0 port 1701 -w xxx.pcap
```

1. `multidevice_short.pcap`

  Three devices connected to the Router, also including handshake and setup VPN packets at the very beginning.
  - Computer:         Access "Google" and "Github" webpage
  - Cellphone:        Wechat
  - Google Home Mini: Ask "What's the weather?"

2. `multidevice_long.pcap`

  Three devices connected to the Router simulating daily work status
  - Computer:         Editing file on GitHub, watching a youtube video, searching on Google
  - Cellphone:        Wechat, using browser access "BestBuy"
  - Google Home Mini: Play music
