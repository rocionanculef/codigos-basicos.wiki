Welcome to the codigos-basicos wiki!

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

