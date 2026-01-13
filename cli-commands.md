PC> enable
PC# configure terminal
PC(config)# interface FastEthernet0
PC(config-if)# ip address 192.168.1.10 255.255.255.0
PC(config-if)# exit
PC(config)# ip default-gateway 192.168.1.1
PC(config)# exit
PC# ping 192.168.1.1
