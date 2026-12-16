# Cisco IOS basics

## Modes

| Prompt | Mode | Get there with |
|---|---|---|
| `R1>` | User EXEC | login |
| `R1#` | Privileged EXEC | `enable` |
| `R1(config)#` | Global config | `configure terminal` |
| `R1(config-if)#` | Interface config | `interface g0/0` |

`exit` goes one level up, `end` (or Ctrl+Z) goes straight back to `#`.

## First things on a new device

```
hostname R1
no ip domain-lookup
enable secret <password>
service password-encryption
banner motd # Authorized access only #
line console 0
 password <password>
 login
 logging synchronous
```

## SSH

```
ip domain-name lab.local
username admin secret <password>
crypto key generate rsa modulus 2048
ip ssh version 2
line vty 0 4
 login local
 transport input ssh
```

## Interfaces

```
interface g0/0
 description to-SW1
 ip address 192.168.1.1 255.255.255.0
 no shutdown
```

## Show commands I use most

```
show running-config
show ip interface brief
show interfaces status
show vlan brief
show interfaces trunk
show ip route
show mac address-table
show cdp neighbors
```

## Saving

```
copy running-config startup-config
```
