Commando’s 

 

Hostname veranderen: 

Switch# configure terminal  

Switch(config)# hostname ‘name’ 

Switch(config)# exit 

 

Console password: 

S1# configure terminal  

S1(config)# line console 0  

S1(config)# password ‘password’ 

Login 

Exit 

 

Privileged mode password: 

S1# configure terminal  

S1(config)# enable password ‘password’ 

Exit  

 

Encrypt console password: 

S1# config t 

S1(config) service password-encryption  

Exit  

 

MOTD banner:   

S1# config t  

S1(config)# banner motd ‘MOTD’ 

Exit  

Save files to NVRAM: 

S1# copy running-config startup-config 

 

Configure IP address: 

S1# config t 

S1(config)# interface vlan 1 

S1(config-if)# ip address (ip address) (subnet)  

S1(config-if)# no shutdown 

Exit 

 

 

Show running configure 

S1 enable  

S1# configure terminal  

S1# Show running  

S1# copy run start 

S1# Exit 

   

Router>                                                                                User exec mode  

Router> enable  

Router#                                                                                 Privilenged exec mode  

Router# Config Ter 

Router(Config)#                                                                   Global Configanration  

 

Router(Config) Interface gi% 

Router(Config-if)# 

 

Enable password for Console Line  

 

S1> enable  

S1#config t 

S1(Config)# Line Console 0 

S1(Config-line)# password abcd 

S1(Config-line)# Login 

S1(Config-line) exit 

S1(Config) Exit 

S1# copy run start 

 

Enable Secret Password  

S1> Enable 

S1# Config t  

S1(config)# enable secret Welkom#1 

S1(config)# Service Password-encryption  

S1(config)#Exit  

S1# copy run start 

 

 
Enable password for Console VTY 

S1> enable  

S1#config t 

S1(Config)# Line vty 0 15 

S1(Config-line)# password abcd 

S1(Config-line) exit 

S1(Config) Exit 

S1# end 

 

  

 

 