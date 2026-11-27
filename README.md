
# Hegyvidék Panzió hálózata

Ez a **panzió** hálózatának bemutatása, amelyet *Packet Tracer* programban készítettem.

## Eszközök
- R0 – panzió
- R1 – szolgáltató
- R2 – kávézó

[Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer)

## Címzés

| Hálózat | Cím | Átjáró |
|---|---|---|
| Recepció (VLAN 10) | `192.168.10.0/24` | `192.168.10.1` |
| Vendég (VLAN 20) | `192.168.20.0/24` | `192.168.20.1` |
| Szerver (VLAN 30) | `192.168.30.0/24` | `192.168.30.1` |
| Kávézó | `192.168.40.0/24` | `192.168.40.1` |

## NAT beállítások

```
access-list 1 permit 192.168.10.0 0.0.0.255
access-list 1 permit 192.168.20.0 0.0.0.255
access-list 1 permit 192.168.40.0 0.0.0.255
ip nat inside source static 192.168.30.10 198.51.100.3 
```
- [R0](H:\configs/R0.txt)
- [R1](H:\configs/R1.txt)
- [R2](H:\configs/R2.txt)

## Teendők

- [x] PAT a belső hálózatoknak
- [x] Statikus NAT a foglalási oldalnak
- [ ] Vendég WiFi jelszó cseréje

