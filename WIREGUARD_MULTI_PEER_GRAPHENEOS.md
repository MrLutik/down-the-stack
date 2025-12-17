# WireGuard Multi-Peer Split-Tunnel on GrapheneOS: A Deep Dive

## TL;DR

When using multi-peer WireGuard on GrapheneOS (or stock Android) with split-tunneling, outbound traffic uses the **first interface IP** as source for ALL destinations, regardless of which peer handles the traffic. This breaks split-tunnel setups where different peers expect different source IPs.

---

## The Setup

### Goal

Configure a smartphone with **two WireGuard peers** in a single tunnel:

1. **Home VPN** - Access home network (192.168.1.0/24) and home services
2. **Commercial VPN** (e.g., Mullvad) - Route all other traffic for privacy

### Expected Behavior

```
Phone → Home network (192.168.1.0/24)     → Home VPN peer    → Source: 10.10.10.2
Phone → Internet (0.0.0.0/0)              → Mullvad peer     → Source: 10.100.50.5
```

### Phone WireGuard Configuration

The AllowedIPs for the commercial VPN peer was generated using the [WireGuard AllowedIPs Calculator](https://www.procustodibus.com/blog/2021/03/wireguard-allowedips-calculator/) to exclude home network ranges.

```ini
[Interface]
Address = 10.100.50.5/32, 10.10.10.2/32
DNS = 192.168.1.100
PrivateKey = <phone-private-key>

[Peer]
# Commercial VPN (Mullvad)
PublicKey = <mullvad-pubkey>
Endpoint = vpn.example.com:51820
# Generated with AllowedIPs Calculator - excludes 10.10.10.0/24 and 192.168.1.0/24
AllowedIPs = 0.0.0.0/5, 8.0.0.0/7, 10.0.0.0/13, 10.8.0.0/15, 10.10.0.0/21, 10.10.8.0/23, 10.10.11.0/24, 10.10.12.0/22, 10.10.16.0/20, 10.10.32.0/19, 10.10.64.0/18, 10.10.128.0/17, 10.11.0.0/16, 10.12.0.0/14, 10.16.0.0/12, 10.32.0.0/11, 10.64.0.0/10, 10.128.0.0/9, 11.0.0.0/8, 12.0.0.0/6, 16.0.0.0/4, 32.0.0.0/3, 64.0.0.0/2, 128.0.0.0/2, 192.0.0.0/9, 192.128.0.0/11, 192.160.0.0/13, 192.168.0.0/24, 192.168.2.0/23, 192.168.4.0/22, 192.168.8.0/21, 192.168.16.0/20, 192.168.32.0/19, 192.168.64.0/18, 192.168.128.0/17, 192.169.0.0/16, 192.170.0.0/15, 192.172.0.0/14, 192.176.0.0/12, 192.192.0.0/10, 193.0.0.0/8, 194.0.0.0/7, 196.0.0.0/6, 200.0.0.0/5, 208.0.0.0/4, 224.0.0.0/3, ::/0
PersistentKeepalive = 25

[Peer]
# Home VPN
PublicKey = <home-router-pubkey>
Endpoint = home.example.net:51820
AllowedIPs = 192.168.1.0/24, 10.10.10.0/24
PersistentKeepalive = 25
```

### Home Router (MikroTik) Configuration

```routeros
/interface wireguard add name=wg-server listen-port=51820
/ip address add address=10.10.10.1/24 interface=wg-server

/interface wireguard peers add \
    interface=wg-server \
    public-key="<phone-pubkey>" \
    allowed-address=10.10.10.2/32
```

---

## The Problem

### Symptoms

- WireGuard handshake succeeds (keys are correct)
- Router can ping phone through tunnel: **Works**
- Phone can ping router through tunnel: **Fails**
- Phone can access home network: **Fails**

### Investigation via ADB

```bash
$ adb shell ip addr show tun0
101: tun0: <POINTOPOINT,UP,LOWER_UP> mtu 1280
    inet 10.100.50.5/32 scope global tun0      # Commercial VPN IP (added first)
    inet 10.10.10.2/32 scope global tun0:1     # Home VPN IP (added second)

$ adb shell ip route get 10.10.10.1
10.10.10.1 dev tun0 table 1101 src 10.100.50.5   # <-- WRONG SOURCE IP!
```

### Root Cause

When Android creates the WireGuard tunnel interface (`tun0`), it assigns multiple IPs. The Linux kernel uses the **first IP** (10.100.50.5) as the default source for all outgoing packets.

WireGuard's routing is **destination-based only**:
- Traffic TO 10.10.10.1 → Routed to Home peer ✓
- Traffic FROM phone → Uses 10.100.50.5 as source ✗

The home router receives packets from `10.100.50.5`, but its peer configuration only allows `10.10.10.2/32`. **Packets are silently dropped.**

### Traffic Flow Diagram

```
Expected:
Phone (10.10.10.2) ──────────────────────────> Home Router
                    src=10.10.10.2 ✓

Actual:
Phone (10.100.50.5) ─────────────────────────> Home Router
                    src=10.100.50.5 ✗ (not in allowed-address)

                    DROPPED by WireGuard
```

---

## The Solution

Since we cannot easily change Android's source IP selection, we configure the home router to **accept both IPs** from the phone.

### 1. Update WireGuard Peer Allowed-Address

```routeros
/interface wireguard peers set [find public-key="<phone-pubkey>"] \
    allowed-address=10.10.10.2/32,10.100.50.5/32
```

### 2. Add Route for Commercial VPN IP

WireGuard auto-creates routes only for IPs within the interface subnet. We need a manual route:

```routeros
/ip route add dst-address=10.100.50.5/32 gateway=wg-server \
    comment="Route to phone's commercial VPN IP"
```

### 3. Add Firewall Rules

#### Input Chain (traffic TO router)

```routeros
/ip firewall filter add chain=input src-address=10.100.50.5 \
    action=accept comment="Allow phone's commercial VPN IP" \
    place-before=[find comment="Allow VPN clients to router"]
```

#### Forward Chain (traffic THROUGH router to LAN)

```routeros
/ip firewall filter add chain=forward src-address=10.100.50.5 \
    dst-address=192.168.1.0/24 action=accept \
    comment="Allow commercial VPN IP to LAN"

/ip firewall filter add chain=forward src-address=192.168.1.0/24 \
    dst-address=10.100.50.5 action=accept \
    comment="Allow LAN to commercial VPN IP"
```

### 4. (Optional) Allow Internet Access via Home VPN

If you want to route internet traffic through home when commercial VPN is down:

```routeros
# Add to masquerade address list
/ip firewall address-list add list=NAT-Allowed address=10.100.50.5

# Add forward rule to WAN
/ip firewall filter add chain=forward src-address=10.100.50.5 \
    out-interface=<wan-interface> action=accept
```

---

## Verification

```bash
# From phone via ADB
$ adb shell ping -c 3 10.10.10.1
PING 10.10.10.1: 3 packets transmitted, 3 received, 0% packet loss

$ adb shell ping -c 3 192.168.1.100
PING 192.168.1.100: 3 packets transmitted, 3 received, 0% packet loss

# Check WireGuard peer stats on router
/interface wireguard peers print stats
# rx/tx should show increasing traffic
```

---

## Security Considerations

### Is allowing the commercial VPN IP a security risk?

**Low risk** because:

1. **WireGuard authentication is key-based** - Only the holder of the correct private key can establish the tunnel and send traffic
2. **The commercial VPN IP is not exposed** - It's only valid within the encrypted WireGuard tunnel
3. **The IP cannot be spoofed** - WireGuard cryptographically verifies the peer

### Caveats

- If you change commercial VPN servers, you'll get a **new IP** and need to update router config
- Consider using a broader subnet (e.g., `10.100.0.0/16`) if you change servers frequently - but this is less restrictive

---

## Why This Happens

### Android VPN Implementation

Android's VPN service creates a `tun` interface and manages routing via policy routing (multiple routing tables). However, it doesn't implement **source-based routing per destination**.

### WireGuard Design

WireGuard routes packets based on **AllowedIPs** (destination matching), not source IP selection. This is by design - WireGuard is a simple, minimal VPN protocol.

### Multi-Peer Limitation

The WireGuard protocol doesn't have a concept of "use source IP X for peer A, source IP Y for peer B." This would require:

1. Policy-based routing in the WireGuard app
2. Per-peer source NAT
3. Kernel modifications

None of these are implemented in standard Android WireGuard.

---

## Alternative Solutions

### 1. Separate WireGuard Tunnels

Use two separate WireGuard profiles instead of multi-peer:
- **Tunnel A**: Home VPN only
- **Tunnel B**: Commercial VPN only

Switch between them as needed. Downside: No simultaneous access.

### 2. Nested Tunnels (VPN over VPN)

Route home VPN traffic **through** commercial VPN:
```
Phone → Commercial VPN → Internet → Home Router
```

Downside: Added latency, complexity, requires home router to be publicly accessible.

### 3. Accept Multiple Source IPs (This Guide)

Configure home router to accept the commercial VPN's IP. Simple and effective.

---

## Conclusion

Multi-peer WireGuard with split-tunneling works on Android/GrapheneOS, but requires server-side configuration to handle the source IP mismatch. This is not a bug but a limitation of how WireGuard and Android handle multi-homed VPN interfaces.

The fix is straightforward: configure the receiving peer (home router) to accept packets from both the expected VPN IP and the commercial VPN's assigned IP.

---

## Tools Used

- [WireGuard AllowedIPs Calculator](https://www.procustodibus.com/blog/2021/03/wireguard-allowedips-calculator/) - Essential for generating split-tunnel AllowedIPs that exclude specific subnets

## References

- [WireGuard Protocol](https://www.wireguard.com/protocol/)
- [Android VPN Service](https://developer.android.com/guide/topics/connectivity/vpn)
- [MikroTik WireGuard Documentation](https://help.mikrotik.com/docs/display/ROS/WireGuard)
- [GrapheneOS](https://grapheneos.org/)

---

*Discovered during a debugging session. Tested on GrapheneOS with official WireGuard app and MikroTik RouterOS 7.x.*
