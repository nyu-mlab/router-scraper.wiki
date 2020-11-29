## Introduction
This experiment captures the packets on the `L2TP` VPN server from the connected computer and cellphone.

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

## pcap file description
Note: Before the test, I have closed all applications on computer and cellphone, but the data may still include some packets that we don't need.

For `.pcap` file, I use the following command:
```
tcpdump -s 0 -n -e -i eth0 port 1701 -w xxx.pcap
```

For `.txt` file, I use the following command:
```
tcpdump -s 0 -n -e -i eth0 port 1701 > xxx.txt
```

1. Computer visit https://mlab.engineering.nyu.edu/ via browser
  - computer_web.pcap
  - computer_web_command_line.txt (This is the command line output)

2. Computer `ping 1.1.1.1`
  - computer_ping.pcap
  - computer_ping_command_line.txt

3. Cellphone visit https://mlab.engineering.nyu.edu/ via browser
  - phone_web.pcap
  - phone_web_command_line.txt (This is the command line output)

4. Google Home Idles 2 minutes
  - google_home_idele_2min.pcap

5. Google Home interacts with the question "What's the weather today?"
  - google_home_question.pcap

File access link: https://drive.google.com/drive/folders/1hYg3iwKjxWxkyp_pnU1IkMMVbPcWczJc?usp=sharing