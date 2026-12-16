# Two-Site LAN with Primary and Backup WAN (Cisco Packet Tracer)

A Packet Tracer lab that connects two LANs through two routers over a primary WAN link. A second, backup WAN link takes over through floating static routes if the primary fails.

- **Tool:** Cisco Packet Tracer 9.0
- **Routers:** 2 x Cisco 2911
- **Switches:** 2 x Cisco 2960-24TT
- **Hosts:** 4 x PC-PT
- **Routing:** static routes with floating backup (administrative distance 10)

## Topology

```mermaid
graph LR
  PC1[PC1<br/>192.168.1.3] --- SW1[SW1]
  PC0[PC0<br/>192.168.1.2] --- SW1
  SW1 ---|Fa0/3 - Gi0/0| R1[R1<br/>2911]
  R1 ---|Primary WAN 11.0.0.0/24<br/>Gi0/1 - Gi0/1| RT[Router<br/>2911]
  R1 -.-|Backup WAN 12.0.0.0/24<br/>Gi0/2 - Gi0/2| RT
  RT ---|Gi0/0 - Fa0/3| SW2[Switch1]
  SW2 --- PC2[PC2<br/>192.168.2.2]
  SW2 --- PC3[PC3<br/>192.168.2.3]
```

## Cabling

| From | Port | To | Port | Cable | Purpose |
|---|---|---|---|---|---|
| PC1 | FastEthernet0 | SW1 | FastEthernet0/1 | Copper straight-through | Left LAN |
| PC0 | FastEthernet0 | SW1 | FastEthernet0/2 | Copper straight-through | Left LAN |
| SW1 | FastEthernet0/3 | R1 | GigabitEthernet0/0 | Copper straight-through | Left LAN gateway |
| PC2 | FastEthernet0 | Switch1 | FastEthernet0/1 | Copper straight-through | Right LAN |
| PC3 | FastEthernet0 | Switch1 | FastEthernet0/2 | Copper straight-through | Right LAN |
| Switch1 | FastEthernet0/3 | Router | GigabitEthernet0/0 | Copper straight-through | Right LAN gateway |
| R1 | GigabitEthernet0/1 | Router | GigabitEthernet0/1 | Copper cross-over | **Primary WAN** |
| R1 | GigabitEthernet0/2 | Router | GigabitEthernet0/2 | Copper cross-over | **Backup WAN** |

## IP Addressing

| Device | Interface | Address | Gateway |
|---|---|---|---|
| R1 | Gi0/0 | 192.168.1.1/24 | n/a |
| R1 | Gi0/1 | 11.0.0.1/24 | n/a |
| R1 | Gi0/2 | 12.0.0.1/24 | n/a |
| Router | Gi0/0 | 192.168.2.1/24 | n/a |
| Router | Gi0/1 | 11.0.0.2/24 | n/a |
| Router | Gi0/2 | 12.0.0.2/24 | n/a |
| PC0 | Fa0 | 192.168.1.2/24 | 192.168.1.1 |
| PC1 | Fa0 | 192.168.1.3/24 | 192.168.1.1 |
| PC2 | Fa0 | 192.168.2.2/24 | 192.168.2.1 |
| PC3 | Fa0 | 192.168.2.3/24 | 192.168.2.1 |

| Subnet | Use |
|---|---|
| 192.168.1.0/24 | Left LAN |
| 192.168.2.0/24 | Right LAN |
| 11.0.0.0/24 | Primary WAN |
| 12.0.0.0/24 | Backup WAN |

## How the Backup Works

Each router has two static routes to the remote LAN:

- The **primary** route points across the 11.0.0.0/24 link. It has the default administrative distance of 1, so it is installed in the routing table.
- The **backup** route points across the 12.0.0.0/24 link. It has an administrative distance of 10, so it stays out of the routing table while the primary is up.

When the primary interface goes down, the primary route is removed. The backup route then becomes the best route and traffic moves to the 12.0.0.0/24 link.

A static route is only withdrawn when its outgoing interface goes down. A failure further along the path, with the interface still up, does not trigger the failover.

## Configuration

### R1

```
hostname R1
!
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/1
 description Primary WAN
 ip address 11.0.0.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/2
 description Backup WAN
 ip address 12.0.0.1 255.255.255.0
 no shutdown
!
ip route 192.168.2.0 255.255.255.0 11.0.0.2
ip route 192.168.2.0 255.255.255.0 12.0.0.2 10
!
end
```

### Router

```
hostname Router
!
interface GigabitEthernet0/0
 ip address 192.168.2.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/1
 description Primary WAN
 ip address 11.0.0.2 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/2
 description Backup WAN
 ip address 12.0.0.2 255.255.255.0
 no shutdown
!
ip route 192.168.1.0 255.255.255.0 11.0.0.1
ip route 192.168.1.0 255.255.255.0 12.0.0.1 10
!
end
```

### Switches

SW1 and Switch1 use the default configuration. All ports are in VLAN 1 and only the hostname is set.

### PCs

Set each PC's address under Desktop > IP Configuration, using the addressing table above.

## Verification

1. **Connectivity:** from PC0, run `ping 192.168.2.2`. The first packet may time out while ARP resolves.
2. **Primary path:** on R1, run `show ip route`. It should list:

   ```
   C    192.168.1.0/24 is directly connected, GigabitEthernet0/0
   S    192.168.2.0/24 [1/0] via 11.0.0.2
   ```

## Failover Test

1. On R1, shut down the primary link:

   ```
   configure terminal
   interface GigabitEthernet0/1
    shutdown
   end
   ```

2. On R1, run `show ip route`. The route should now use the backup:

   ```
   S    192.168.2.0/24 [10/0] via 12.0.0.2
   ```

3. From PC0, run `ping 192.168.2.2`. It should still succeed after a brief pause.
4. Restore the primary with `no shutdown` on Gi0/1. The `[1/0]` route returns.

## Fixes Made to the Original Lab

- R1 Gi0/0 was set to `192.168.2.1`, which belongs to the right LAN. It is now `192.168.1.1`, the gateway the left-LAN PCs expect. This was why the two sides could not reach each other.
- The empty `router rip` section was removed from R1.
- The switch hostnames were both `Switch`. They are now `SW1` and `Switch1`.

## Files

| File | Description |
|---|---|
| `two-site-backup-wan-lab.pkt` | Packet Tracer lab file |
| `README.md` | This document |
