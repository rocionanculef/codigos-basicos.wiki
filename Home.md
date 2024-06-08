Welcome to the codigos-basicos wiki!

VTP:
Main Sw(config)#vtp version 2
Main Sw(config)#vtp domain 9tut
Main Sw(config)#vtp mode server
Main Sw(config)#vtp password keepitsecret

Client(config)#vtp version 2
Client(config)#vtp domain 9tut
Client(config)#vtp password keepitsecret
Client(config)#vtp mode client

Client(config)#interface fa0/1 (o la interfaz en el enlace que deseas convertir en troncal)
Client(config-if)#switchport mode trunk

ETHERNETCHANNEL:
//Assign EtherChannel group 1 to fa0/0 and fa0/1 and set Active mode on them
SwA(config)#interface range fa0/0 – 1
SwA(config-if-range)#channel-group 1 mode active
Creating a port-channel interface Port-channel 1
//Next configure the representing port-channel interface as trunk
SwA(config)#interface port-channel 1
SwA(config-if)#switchport trunk encapsulation dot1q
SwA(config-if)#switchport mode trunk

/Assign EtherChannel group 2 to fa0/5 and fa0/6 and set Passive mode on them
SwB(config)#interface range fa0/5 – 6
SwB(config-if-range)#channel-group 2 mode passive
Creating a port-channel interface Port-channel 2
//Next configure the representing port-channel interface as trunk
SwB(config)#interface port-channel 2
SwB(config-if)#switchport trunk encapsulation dot1q
SwB(config-if)#switchport mode trunk