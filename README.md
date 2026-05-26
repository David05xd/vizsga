https://informatikaora.hu/2026/02/08/szerverek-tartalomjegyzek/ szerverjegyzet


1. VLAN + Inter-VLAN Routing


vlan x - VLAN létrehozása.

name iroda - VLAN elnevezése.

switchport mode trunk - ez megy a router fele

switchport mode access - ez megy a vlanon fele

switchport access vlan x - ez az elozo utan kell 

interface g0/0.x - Subinterface létrehozása.

encapsulation dot1Q x - 802.1Q VLAN tagging.

ip address X.X.X.1 255.255.255.0 - Gateway IP beállítása.


3. EtherChannel / PAgP
   
interface range fa0/1-2 - Portok kiválasztása.

channel-group 1 mode desirable - PAgP kezdeményező mód.

interface port-channel 1 - Port-channel interface.

switchport mode trunk - Trunk mód.

show etherchannel summary - EtherChannel ellenőrzése.

5. Static Route + OSPF Default Route
6. 
ip route 0.0.0.0 0.0.0.0 s0/0/0 - Default route létrehozása.

router ospf 1 - OSPF process.

default-information originate - Default route továbbhirdetése.

(ospf rol 10. pont alatt van meg info)


8. PPP + CHAP
   
username RTR2 password Cisco123 - CHAP username/password. itt kell megadni a MASIK router nevet es jelszavat es meg kell egyeznie a hostname el  

encapsulation ppp - PPP használata HDLC helyett. ezeket interface-ekre kell allitani

ppp authentication chap - CHAP hitelesítés.

show interfaces serial0/0/0 - PPP státusz.



8. Port Security
   
switchport port-security - Port security bekapcsolása.

switchport port-security maximum 2 - Maximum 2 MAC cím.

switchport port-security mac-address sticky - automatikus MAC learning.

switchport port-security violation shutdown - a port sec megszegesekor port shutdown

show port-security interface fa0/1 - Port security ellenőrzése.

spanning-tree portfast - nincs varakozas azonnal forwarding state

spanning-tree bpduguard enable - kell a portfast melle, letiltja az access portot ha switchet dugnak bele


10. NAT/PAT
    
ip nat inside/outside - kulso es belso halozat megadasa int-en belul kell kiadni

access-list 1 permit x.x.x.x y.y.y.y - engedelyezes engedélyezése NAT-ra. wildcard maskkal kell

ip nat inside source list 1 interface s0/x/x overload - PAT konfiguráció.

show ip nat translations - NAT translation tábla.


12. SSH Konfiguráció
    
username rtradmin secret adminpswd - SSH felhasználó.

ip domain-name jedlik.eu - Domain név.

crypto key generate rsa - RSA kulcs generálás.

1024 - Kulcsméret.

line vty 0 4 - VTY vonalak.

transport input ssh - Csak SSH engedélyezése.

login local - Lokális user adatbázis használata.


14. IPv6 Dual Stack
    
ipv6 unicast-routing - IPv6 routing bekapcsolása.

interface vlan1 - SVI konfiguráció.

ipv6 address 2001:DB8:13C::1/64 - IPv6 global unicast cím.

ipv6 address FE80::1 link-local - Link-local cím.

show ipv6 interface brief - IPv6 ellenőrzése.


16. DHCP Pool es Relay
    
ip dhcp pool VLANx - dhcp cimek osztasa ide

network 172.16.x.0 255.255.255.0 - az osztott cimek halozata

ip dhcp excluded-address 172.16.x.x - excluded cimek pl def. gateway 

default-router 172.16.x.1 - def gateway

dns-server 8.8.8.8 - DNS szerver

ip helper-address 192.168.x.x - ide a dhcp szerver IP cime kell es ezt lehet alinterface re kell kiadni (int g0/0.x)


18. OSPF
    
router ospf 1 - ospf bekapcsolasa

 network x.x.x.x y.y.y.y area 0 - minden ami csatlakozik area 0 es wildcard mask kell

 
20. ACL
    
Access-list x deny ip honnan wildcard hova wildcard - forgalom tiltasa egy iranyba

access-list x permit ip any any - mindig kell a vegere mert implicit deny all van a vegen

ip access-group x in(/out) - ez rakja fel egy interface re az acl-t (in es out azt hatarozza meg hogy akkor alkalmazza amikor belep vagy amikor kilep a router-be/bol, altalaba in)

11. HSRP (layer 3 redun.)

R1
interface g0/0.10 - a celzott terulet interface-e

ip address 172.16.10.2 255.255.255.0 - valodi gateway


standby 10 ip 172.16.10.1 - virtualis gateway (ezt kapja a gep)

standby 10 priority 110 - router prioritas (magasabb = aktiv router)

standby 10 preempt - (ha megjavul minden akkor ez allitja vissza oket)

(a standby 10 a HSRP group-ot jelenti)

R2
interface g0/0.10

ip address 172.16.10.3 255.255.255.0

standby 10 ip 172.16.10.1

standby 10 priority 100

standby 10 preempt



11. VPN tunnel
    
interface tunnel0 -belepunk a tunnel interface be

ip address 10.10.10.1(masik oldal 2) 255.255.255.252 - kulon ipcimet allitunk neki


tunnel source s0/0/0 - melyik interface-ről indul.

tunnel destination 10.0.23.2 - Tavoli wan router IP-je
