# Síťová úloha – Kompletní konfigurace (README)

Tento dokument slouží jako kompletní přehled celé úlohy: výpočet rozsahů, konfigurace všech zařízení, příkazy do terminálů a poznámky k architektuře sítě.

## 📌 1. IP Rozsahy pro všechny VLAN

Firemní rozsah:

```
192.168.0.0/22
```

Pokrytí: 192.168.0.0 – 192.168.3.255

### VLAN100

```
192.168.0.0/24
Gateway: 192.168.0.1
```

### VLAN200

```
192.168.1.0/24
Gateway: 192.168.1.1
```

### VLAN900 (DMZ)

```
192.168.2.0/24
Gateway: 192.168.2.1
```

### Rezerva

```
192.168.3.0/24
```

---

## 📌 2. Konfigurace zařízení – Příkazy do terminálu

# SW1

```
enable
conf t

vlan 100
name VLAN100
vlan 200
name VLAN200

interface range g0/1-2
channel-group 1 mode active
exit

interface port-channel 1
switchport mode trunk
switchport trunk allowed vlan 100,200
exit

interface g0/3
switchport mode access
switchport access vlan 100
exit

interface g0/4
switchport mode access
switchport access vlan 200
exit

end
wr
```

# SW2

```
enable
conf t

vlan 100
name VLAN100
vlan 200
name VLAN200

interface range g0/1-2
channel-group 1 mode active
exit

interface port-channel 1
switchport mode trunk
switchport trunk allowed vlan 100,200
exit

interface g0/3
switchport mode access
switchport access vlan 100
exit

interface g0/4
switchport mode access
switchport access vlan 200
exit

end
wr
```

# SWdmz

```
enable
conf t

vlan 900
name DMZ

interface g0/1
switchport mode access
switchport access vlan 900
exit

interface g0/2
switchport mode access
switchport access vlan 900
exit

end
wr
```

---

# R1 – Router-on-a-stick, DHCP, SSH, NAT, ACL, Logging

## Subinterface (VLAN100 + VLAN200)

```
enable
conf t

interface g0/0.100
encapsulation dot1Q 100
ip address 192.168.0.1 255.255.255.0
exit

interface g0/0.200
encapsulation dot1Q 200
ip address 192.168.1.1 255.255.255.0
exit

interface g0/0
no shutdown
exit
```

## DHCP

```
ip dhcp pool VLAN100
network 192.168.0.0 255.255.255.0
default-router 192.168.0.1
dns-server 8.8.8.8

ip dhcp pool VLAN200
network 192.168.1.0 255.255.255.0
default-router 192.168.1.1
dns-server 8.8.8.8
```

## Statické routování

```
ip route 0.0.0.0 0.0.0.0 213.200.13.1
ip route 192.168.2.0 255.255.255.0 10.0.0.2
```

## SSH

```
hostname R1
ip domain-name company.local
crypto key generate rsa
1024

username admin privilege 15 secret admin123

line vty 0 4
transport input ssh
login local
exit
```

## NAT – pouze pro VLAN100

```
access-list 10 permit 192.168.0.0 0.0.0.255
access-list 10 deny any

interface g0/1
ip nat outside

interface g0/0
ip nat inside

ip nat inside source list 10 interface g0/1 overload
```

## Port forwarding

### HTTPS (443)

```
ip nat inside source static tcp 192.168.2.20 443 interface g0/1 443
```

### FTP server v DMZ

```
ip nat inside source static tcp 192.168.2.30 21 interface g0/1 21
ip nat inside source static tcp 192.168.2.30 23 interface g0/1 23
```

## ACL – VLAN100 má přístup na HTTPS server, VLAN200 ne

```
ip access-list extended HTTPS-FILTER
permit tcp 192.168.0.0 0.0.0.255 host 192.168.2.20 eq 443
deny tcp 192.168.1.0 0.0.0.255 host 192.168.2.20 eq 443
permit ip any any
exit

interface g0/0.100
ip access-group HTTPS-FILTER in
exit
```

## Logging do DMZ

```
logging host 192.168.2.10
logging trap debugging
```

---

# R2 – Přístup do DMZ

```
enable
conf t
interface g0/0
ip address 10.0.0.2 255.255.255.252
no shutdown
exit

interface g0/1
ip address 192.168.2.1 255.255.255.0
no shutdown
exit

ip routing
end
wr
```

---

# PC konfigurace (při použití statické IP)

## VLAN100 PC

```
ip 192.168.0.x 255.255.255.0 192.168.0.1
```

## VLAN200 PC

```
ip 192.168.1.x 255.255.255.0 192.168.1.1
```

## DMZ server

```
ip 192.168.2.20 255.255.255.0 192.168.2.1
```

---

# ✔ Kompletní úloha hotová

Tento dokument můžeš dát přímo na GitHub jako README.md a používat ho jako studijní materiál.
