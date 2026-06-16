# VPN Tunnel Configuration & Hardening

**Author:** Mahmoud Osman    
**Date:** June 2026

---

## About This Project

This is a hands-on project where I configured and hardened two VPN protocols — **WireGuard** and **OpenVPN** — from scratch on real hardware: a Raspberry Pi 5 as the server and an Ubuntu 24 laptop as the client. The goal was to go beyond just making things work, and actually understand what good cryptographic configuration looks like and how to verify it.

**What I did:**
- Set up both VPN tunnels over a local Wi-Fi network
- Verified encryption with `tcpdump` on the physical interface
- Hardened both configurations (TLS 1.3, AES-256-GCM, PSK, file permissions)
- Compared the two protocols across configuration complexity, performance, and security posture

**Stack:** WireGuard · OpenVPN · easy-rsa (PKI) · Raspberry Pi OS (Debian 12) · Ubuntu 24.04

---

## Contents

1. [Setup and Hardware](#1-setup-and-hardware)
2. [Baseline System State](#2-baseline-system-state)
3. [WireGuard Setup](#3-wireguard-setup)
4. [OpenVPN Setup](#4-openvpn-setup)
5. [Hardening](#5-hardening)
6. [Conclusions](#6-conclusions)
7. [References](#7-references)

---

## 1. Setup and Hardware

### Goals

Going into this project, I wanted to answer the following questions:

1. How do WireGuard and OpenVPN differ in configuration complexity, performance, and security posture?
2. What are the default cryptographic settings of each protocol, and are they strong enough without any changes?
3. What does a minimal but properly hardened VPN configuration actually look like?
4. How do you verify that a VPN is genuinely encrypting traffic and not just appearing to work?

### Hardware

| Role | Hardware | OS |
|------|----------|----|
| Server | Raspberry Pi 5 (`192.168.0.102`, wlan0) | Raspberry Pi OS (Debian 12 Bookworm), kernel 6.12.62 aarch64 |
| Client | Ubuntu 24 laptop (`192.168.0.106`, wlan) | Ubuntu 24.04 LTS |

**Software used:**
- WireGuard 1.0.20210914-3 (metapackage), kernel module 6.12.62
- OpenVPN 2.6.14 (server) / 2.6.19 (client)
- easy-rsa 3.x for PKI management
- tcpdump for traffic verification

### Network Topology

Both machines were already on the same local Wi-Fi network (`192.168.0.0/24`), so no special routing was needed. I ran two independent VPN tunnels over this LAN in parallel — one WireGuard, one OpenVPN — each creating its own encrypted virtual subnet.

![Network topology diagram](images/vpn_network_architecture.png)
*Lab network topology: server and client on a shared LAN with WireGuard and OpenVPN tunnels running in parallel. (diagram drawn with Excalidraw)*

---

## 2. Baseline System State

Before installing anything, I documented the state of both machines to have a clear baseline.

![Server accessed via SSH](images/fig02_server_ssh_baseline.jpg)
*Server accessed via SSH before any VPN software is installed.*

#### Server — System Info

```
$ uname -a
Linux aiot 6.12.62+rpt-rpi-2712 #1 SMP PREEMPT Debian 1:6.12.62-1+rpt1 (2025-12-18) aarch64 GNU/Linux
```

#### Server — Open Ports (before VPN)

```
$ ss -tulnp
tcp LISTEN 0.0.0.0:22    SSH
tcp LISTEN 0.0.0.0:111   rpcbind
tcp LISTEN 127.0.0.1:631 CUPS (localhost only)
tcp LISTEN [::]:22       SSH (IPv6)
tcp LISTEN [::]:111      rpcbind (IPv6)
udp UNCONN 0.0.0.0:5353  mDNS
udp UNCONN 0.0.0.0:111   rpcbind
udp multiple             rpi-connectd (Raspberry Pi Connect)
```

**Observations:**
- SSH (port 22) open on all interfaces — expected, used for remote management.
- Port 111 (rpcbind) open on all interfaces — not needed for a VPN server; ideally disabled.
- Port 631 (CUPS printing) bound to localhost only — low risk but still unnecessary on a server.
- `rpi-connectd` running with multiple UDP ports — Raspberry Pi's remote access service.
- Ethernet (`eth0`) is disconnected; server connects via Wi-Fi (`wlan0`).

#### Client — System Info

```
$ uname -a
Linux mahmoudslab 6.17.0-35-generic #35~24.04.1-Ubuntu SMP PREEMPT_DYNAMIC
Tue May 26 19:30:42 UTC 2025 x86_64 GNU/Linux
```

IP address: `192.168.0.106` (wlan)

![Client system information](images/fig03_client_system_info.jpg)
*Client system information (fastfetch).*

#### Client — Open Ports (before VPN)

```
$ ss -tulnp
tcp LISTEN 0.0.0.0:22    SSH
tcp LISTEN 0.0.0.0:1880  Node-RED (all interfaces)
tcp LISTEN 0.0.0.0:8123  Home Assistant (all interfaces)
tcp LISTEN 0.0.0.0:8080  web service (all interfaces)
tcp LISTEN    *:8443      HTTPS web service (all interfaces)
tcp LISTEN    *:5007      web service (all interfaces)
tcp LISTEN 127.0.0.1:1883 MQTT broker (localhost only)
tcp LISTEN 127.0.0.1:9883 MQTT TLS (localhost only)
tcp LISTEN 127.0.0.1:631  CUPS printing (localhost only)
tcp LISTEN 10.63.53.1:53  DNS - QEMU VM bridge (dnsmasq)
tcp LISTEN 127.0.0.53:53  DNS - systemd-resolved
udp UNCONN 0.0.0.0:5353   mDNS
udp UNCONN 0.0.0.0:1900   SSDP/UPnP
```

**Observations:**
- This machine also runs an IoT stack (Node-RED, Home Assistant, MQTT) — services were already running before this project and are unrelated to the VPN setup.
- MQTT broker (1883) correctly bound to localhost only.
- A QEMU bridge (`mpqemubr0`) is present because I run a VM on this laptop for other work.

![Client open ports before VPN installation](images/fig04_client_baseline_ports.jpg)
*Client open ports before VPN installation.*

---

## 3. WireGuard Setup

### Installation

```bash
# server and client
sudo apt update && sudo apt install -y wireguard
```

![WireGuard installation on the server](images/fig05_wireguard_install_server.jpg)
*WireGuard installation on the server.*

After installation, I verified the kernel module loaded correctly:

```
$ sudo modprobe wireguard
$ lsmod | grep wireguard
wireguard             131072  0
libchacha20poly1305    49152  1 wireguard
ip6_udp_tunnel         49152  1 wireguard
udp_tunnel             49152  1 wireguard
libcurve25519_generic  65536  1 wireguard
ipv6                  622592  71 wireguard
```

### Key Generation

I generated a key pair on each machine using `wg genkey`, piping through `wg pubkey` to derive the public key in a single step:

```bash
wg genkey | tee /tmp/server_private.key | wg pubkey > /tmp/server_public.key
```

| Machine | Public Key |
|---------|-----------|
| Server | `oskLU/v+z7xqoklhHUBSQCjsWS0Yaljtcm5MSV9/vCE=` |
| Client | `NOW5xpK8dQEf4gMLdI3lcVawp6gFII8QplRbuEEjEnk=` |

The private keys stay on each machine and are never transmitted anywhere.

![WireGuard key exchange diagram](images/wireguard_key_exchange.png)
*WireGuard authentication and key exchange flow. Each side holds only its own private key; the public keys are exchanged via the config files.*

### Configuration

![WireGuard server configuration file](images/fig06_wireguard_server_config.jpg)
*WireGuard server configuration file (private key intentionally blurred).*

**Server** (`/etc/wireguard/wg0.conf`):

```ini
[Interface]
Address = 10.0.0.1/24
ListenPort = 51820
PrivateKey = <server private key>

[Peer]
PublicKey = NOW5xpK8dQEf4gMLdI3lcVawp6gFII8QplRbuEEjEnk=
AllowedIPs = 10.0.0.2/32
```

**Client** (`/etc/wireguard/wg0.conf`):

```ini
[Interface]
Address = 10.0.0.2/24
PrivateKey = <client private key>

[Peer]
PublicKey = oskLU/v+z7xqoklhHUBSQCjsWS0Yaljtcm5MSV9/vCE=
Endpoint = 192.168.0.102:51820
AllowedIPs = 10.0.0.1/32
PersistentKeepalive = 25
```

`AllowedIPs = 10.0.0.1/32` on the client limits tunnel traffic to the VPN subnet only — using `0.0.0.0/0` would route all internet traffic through the Pi, which was not the goal here.

`PersistentKeepalive = 25` keeps the tunnel alive by sending a keepalive packet every 25 seconds, necessary because the client is behind a NAT router.

### Tunnel Activation

![Bringing up the WireGuard tunnel](images/fig07_wireguard_tunnel_up.jpg)
*Bringing up the WireGuard tunnel with wg-quick on both sides.*

```bash
sudo wg-quick up wg0
```

Verified on client:
```
interface: wg0
  public key: NOW5xpK8dQEf4gMLdI3lcVawp6gFII8QplRbuEEjEnk=
  private key: (hidden)
  listening port: 43185

peer: oskLU/v+z7xqoklhHUBSQCjsWS0Yaljtcm5MSV9/vCE=
  endpoint: 192.168.0.102:51820
  allowed ips: 10.0.0.1/32
  latest handshake: 1 minute, 25 seconds ago
  transfer: 92 B received, 276 B sent
  persistent keepalive: every 25 seconds
```

### Tunnel Verification

**Connectivity test:**

```
$ ping -c 4 10.0.0.1
64 bytes from 10.0.0.1: icmp_seq=1 ttl=64 time=5.21 ms
64 bytes from 10.0.0.1: icmp_seq=2 ttl=64 time=7.84 ms
64 bytes from 10.0.0.1: icmp_seq=3 ttl=64 time=5.64 ms
64 bytes from 10.0.0.1: icmp_seq=4 ttl=64 time=16.1 ms
4 packets transmitted, 4 received, 0% packet loss
```

**Encryption verification** — tcpdump on the server's physical `wlan0` during the ping:

![tcpdump capture during WireGuard ping test](images/fig08_tcpdump_wireguard_wlan0.jpg)
*tcpdump on server wlan0 during the WireGuard ping test. Only opaque UDP packets are visible, with no readable payload.*

```
$ sudo tcpdump -i wlan0 -n udp port 51820 -c 10
23:24:14.027686 IP 192.168.0.106.43185 > 192.168.0.102.51820: UDP, length 148
23:24:14.028723 IP 192.168.0.102.51820 > 192.168.0.106.43185: UDP, length 92
23:24:14.030095 IP 192.168.0.106.43185 > 192.168.0.102.51820: UDP, length 32
23:24:14.030660 IP 192.168.0.106.43185 > 192.168.0.102.51820: UDP, length 32
```

Only opaque UDP packets are visible between the real IP addresses. No ICMP content is readable, confirming the tunnel is encrypting traffic correctly.

---

## 4. OpenVPN Setup

### Installation

```bash
sudo apt update && sudo apt install -y openvpn easy-rsa
```

Installed versions: OpenVPN 2.6.14 (aarch64, OpenSSL 3.5.4), easy-rsa 3.x

### PKI Setup (easy-rsa)

Unlike WireGuard which just uses static key pairs, OpenVPN requires a Certificate Authority (CA) that signs certificates for both the server and client. Both sides then verify each other's certificate against the CA during the TLS handshake — this is mutual TLS authentication.

**Initialize the PKI directory:**

```bash
make-cadir ~/openvpn-ca
cd ~/openvpn-ca
./easyrsa init-pki
```

**Build the Certificate Authority:**

```bash
./easyrsa build-ca nopass
```

I used `nopass` to skip password protection on the CA key, which is fine for a homelab. In production the CA key should be password-protected and kept offline.

**Generate server and client certificates:**

```bash
./easyrsa build-server-full server nopass
./easyrsa build-client-full client1 nopass
```

**Generate Diffie-Hellman parameters:**

```bash
./easyrsa gen-dh
```

This step took about a minute, which was longer than I expected. The reason is that generating a 2048-bit Diffie-Hellman parameter involves heavy mathematical calculations, and the Raspberry Pi is not particularly fast at this kind of work.

**Generate TLS authentication key:**

```bash
openvpn --genkey secret ~/openvpn-ca/pki/ta.key
```

The `ta.key` is a pre-shared secret used with `tls-crypt`, which authenticates and encrypts the TLS handshake itself. The practical benefit is that unauthenticated clients cannot even initiate a handshake, which reduces exposure to DoS attacks and port scanning.

After all PKI steps, the directory structure:

```
pki/
+-- ca.crt              <- CA certificate (distributed to server and client)
+-- dh.pem              <- Diffie-Hellman parameters
+-- ta.key              <- TLS auth key (distributed to server and client)
+-- issued/
|   +-- server.crt      <- Server certificate
|   +-- client1.crt     <- Client certificate
+-- private/
    +-- ca.key          <- CA private key (stays on server, never shared)
    +-- server.key      <- Server private key (stays on server)
    +-- client1.key     <- Client private key (copied to client)
```

![PKI directory structure after generation](images/fig09_openvpn_pki_files.jpg)
*PKI directory structure after all certificates, DH parameters, and TLS auth key are generated.*

### Server Configuration

I intentionally started with `tls-version-min 1.2` in the initial config to have something concrete to improve in the hardening step:

```
port 1194
proto udp
dev tun

ca   /etc/openvpn/server/ca.crt
cert /etc/openvpn/server/server.crt
key  /etc/openvpn/server/server.key
dh   /etc/openvpn/server/dh.pem
tls-crypt /etc/openvpn/server/ta.key

server 10.8.0.0 255.255.255.0
keepalive 10 120

cipher AES-256-GCM
auth SHA256
tls-version-min 1.2

persist-key
persist-tun
status /var/log/openvpn-status.log
verb 3
```

![OpenVPN server configuration file](images/fig10_openvpn_server_config.jpg)
*OpenVPN server configuration file.*

Key config choices:
- `proto udp` — lower overhead than TCP, standard choice for VPN tunnels
- `dev tun` — creates a Layer 3 routed interface (`tun0`) rather than a bridge
- `tls-crypt ta.key` — wraps the TLS handshake in an additional layer of encryption
- `server 10.8.0.0 255.255.255.0` — defines the VPN subnet; server gets `10.8.0.1`
- `cipher AES-256-GCM` — provides authenticated encryption

```bash
sudo systemctl start openvpn-server@server
```

```
Active: active (running) since Sun 2026-06-14 04:19:40 CEST
Status: "Initialization Sequence Completed"

Jun 14 04:19:40 aiot openvpn[15721]: net_addr_ptp_v4_add: 10.8.0.1 peer 10.8.0.2 dev tun0
Jun 14 04:19:40 aiot openvpn[15721]: Initialization Sequence Completed
```

![OpenVPN server active and running](images/fig11_openvpn_server_running.jpg)
*OpenVPN server active and running.*

### Client Configuration

I transferred the four required files from the server (`ca.crt`, `client1.crt`, `client1.key`, `ta.key`) and wrote the client config:

```
client
dev tun
proto udp
remote 192.168.0.102 1194

ca   /etc/openvpn/client/ca.crt
cert /etc/openvpn/client/client1.crt
key  /etc/openvpn/client/client1.key
tls-crypt /etc/openvpn/client/ta.key

cipher AES-256-GCM
auth SHA256
tls-version-min 1.2

persist-key
persist-tun
verb 3
```

```bash
sudo systemctl start openvpn-client@client
```

```
Active: active (running) since Sun 2026-06-14 04:31:52 CEST
Status: "Initialization Sequence Completed"

Jun 14 04:31:52 mahmoudslab openvpn[24491]: net_addr_ptp_v4_add: 10.8.0.6 peer 10.8.0.5 dev tun0
Jun 14 04:31:52 mahmoudslab openvpn[24491]: Data Channel: cipher 'AES-256-GCM', peer-id: 0
```

The client was assigned VPN IP `10.8.0.6`, and the log confirms AES-256-GCM on the data channel.

![OpenVPN client active and running](images/fig12_openvpn_client_running.jpg)
*OpenVPN client active and running.*

### Tunnel Verification

**Connectivity test:**

```
$ ping -c 4 10.8.0.1
64 bytes from 10.8.0.1: icmp_seq=1 ttl=64 time=5.91 ms
64 bytes from 10.8.0.1: icmp_seq=2 ttl=64 time=5.89 ms
64 bytes from 10.8.0.1: icmp_seq=3 ttl=64 time=41.2 ms
64 bytes from 10.8.0.1: icmp_seq=4 ttl=64 time=9.06 ms
4 packets transmitted, 4 received, 0% packet loss
```

![Ping from client via OpenVPN tunnel](images/fig13_openvpn_ping_tunnel.jpg)
*Ping from client to server via OpenVPN tunnel (10.8.0.1), 0% packet loss.*

**Encryption verification:**

```bash
sudo tcpdump -i wlan0 -n udp port 1194 -c 10
```

```
04:35:38.473730 IP 192.168.0.106.57387 > 192.168.0.102.1194: UDP, length 40
04:35:48.696750 IP 192.168.0.106.57387 > 192.168.0.102.1194: UDP, length 108
04:35:49.736811 IP 192.168.0.106.57387 > 192.168.0.102.1194: UDP, length 108
04:35:50.761983 IP 192.168.0.106.57387 > 192.168.0.102.1194: UDP, length 108
04:35:54.031365 IP 192.168.0.102.1194 > 192.168.0.106.57387: UDP, length 108
```

![tcpdump on server wlan0 during OpenVPN test](images/fig14_tcpdump_openvpn_wlan0.jpg)
*tcpdump on server wlan0 showing encrypted UDP packets on port 1194.*

Only opaque UDP packets visible on the wire — no ICMP content readable, confirming encryption is working.

---

## 5. Hardening

### WireGuard Hardening

#### Config file permissions

When I checked the config file permissions, I noticed something I had not paid attention to during setup: both files were `644` by default, meaning any local user on the system could read them.

```bash
$ sudo ls -la /etc/wireguard/wg0.conf
-rw-r--r-- 1 root root 246 Jun  9 22:38 /etc/wireguard/wg0.conf  # server
-rw-r--r-- 1 root root 390 Jun  9 22:53 /etc/wireguard/wg0.conf  # client
```

This is a real problem because the config file contains the machine's private key. I fixed it on both machines:

```bash
sudo chmod 600 /etc/wireguard/wg0.conf
```

Verified:

```bash
$ sudo ls -la /etc/wireguard/wg0.conf
-rw------- 1 root root 246 Jun  9 22:38 /etc/wireguard/wg0.conf  # server
-rw------- 1 root root 390 Jun  9 22:53 /etc/wireguard/wg0.conf  # client
```

#### Pre-Shared Key (PSK)

I added a symmetric pre-shared key on top of the Curve25519 key exchange. The idea is that even if the asymmetric key exchange were broken in the future (for example by a quantum computer), an attacker would still need the PSK to decrypt the traffic. This is WireGuard's built-in mechanism for post-quantum resistance.

```bash
wg genpsk | sudo tee /etc/wireguard/psk.key
sudo chmod 600 /etc/wireguard/psk.key
```

Added to the `[Peer]` section on both sides — a PSK mismatch causes the handshake to fail silently, so both sides must have the same key:

```ini
[Peer]
...
PresharedKey = bQhS2n5tNE5ylVLHRkPDoEB51XgHOST0KZ2LmrEzyJ0=
```

![WireGuard PSK active on both sides](images/fig15_wireguard_psk_active.jpg)
*wg show confirming preshared key is active on both client (left) and server (right).*

#### Cryptographic primitives

One thing I appreciated about WireGuard is that its algorithm set is fixed and non-negotiable. There is no cipher negotiation at all — you cannot configure it to use a weaker cipher even if you tried.

| Primitive | Algorithm |
|-----------|-----------|
| Key exchange | Curve25519 (ECDH) |
| Data encryption | ChaCha20-Poly1305 (AEAD, 256-bit) |
| Hashing | BLAKE2s |

All of these are strong, modern algorithms, so no configuration changes were needed for cryptographic compliance.

### OpenVPN Hardening

The initial config had four things I wanted to fix:

1. **TLS version minimum was 1.2.** Changing `tls-version-min` to `1.3` eliminates TLS 1.2 connections and enforces the current recommended standard.

2. **No explicit data cipher list.** OpenVPN 2.6 replaced the legacy `cipher` directive with `data-ciphers`. Adding `data-ciphers AES-256-GCM` locks it to a single strong AEAD cipher and prevents fallback to weaker options.

3. **No TLS 1.3 cipher suite restriction.** Adding `tls-ciphersuites TLS_AES_256_GCM_SHA384` locks the TLS 1.3 handshake to a single strong cipher suite.

4. **Missing `remote-cert-tls server` on the client.** Without this, the client does not verify that the server's certificate is marked for server use. An attacker with a client certificate could potentially present it as a server certificate. This was the most security-relevant fix.

**Hardened server config** (`/etc/openvpn/server/server.conf`):

```
port 1194
proto udp
dev tun

ca   /etc/openvpn/server/ca.crt
cert /etc/openvpn/server/server.crt
key  /etc/openvpn/server/server.key
dh   /etc/openvpn/server/dh.pem
tls-crypt /etc/openvpn/server/ta.key

server 10.8.0.0 255.255.255.0
keepalive 10 120

data-ciphers AES-256-GCM
cipher AES-256-GCM
auth SHA256
tls-version-min 1.3
tls-ciphersuites TLS_AES_256_GCM_SHA384

persist-key
persist-tun
status /var/log/openvpn-status.log
verb 3
```

**Hardened client config** (`/etc/openvpn/client/client.conf`):

```
client
dev tun
proto udp
remote 192.168.0.102 1194

ca   /etc/openvpn/client/ca.crt
cert /etc/openvpn/client/client1.crt
key  /etc/openvpn/client/client1.key
tls-crypt /etc/openvpn/client/ta.key

remote-cert-tls server

data-ciphers AES-256-GCM
cipher AES-256-GCM
auth SHA256
tls-version-min 1.3
tls-ciphersuites TLS_AES_256_GCM_SHA384

persist-key
persist-tun
verb 3
```

**Verification** — server journal on every new connection:

```bash
sudo journalctl -u openvpn-server@server --no-pager | grep -i tls
```

```
Control Channel: TLSv1.3, cipher TLSv1.3 TLS_AES_256_GCM_SHA384,
peer certificate: 2048 bits RSA, signature: RSA-SHA256,
peer temporary key: 253 bits X25519
```

![Server journal confirming TLS 1.3](images/fig16_openvpn_hardening_verified.jpg)
*Server journal confirming TLS 1.3 and TLS_AES_256_GCM_SHA384 on every connection.*

All four hardening changes confirmed:
- **TLS 1.3** is being negotiated
- **TLS_AES_256_GCM_SHA384** is the handshake cipher suite
- **AES-256-GCM** is the data channel cipher
- **X25519** (Curve25519) used for ephemeral key exchange, providing Perfect Forward Secrecy

**Cryptographic parameters after hardening:**

| Parameter | Configured value |
|-----------|-----------------|
| TLS version | 1.3 minimum |
| Data cipher | AES-256-GCM (AEAD) |
| Handshake cipher | TLS_AES_256_GCM_SHA384 |
| Key exchange | X25519 (ECDH, ~3000-bit equivalent) |
| Certificate key | RSA 2048-bit |
| HMAC auth | SHA-256 |

### Post-Hardening Verification

![Post-hardening ping through both tunnels](images/fig17_post_hardening_ping.jpg)
*Post-hardening ping through both tunnels from client, 0% packet loss.*

**OpenVPN tunnel** (10.8.0.1):
```
4 packets transmitted, 4 received, 0% packet loss
rtt min/avg/max/mdev = 8.385/11.513/13.442/1.895 ms
```

**WireGuard tunnel** (10.0.0.1):
```
4 packets transmitted, 4 received, 0% packet loss
rtt min/avg/max/mdev = 7.821/9.736/12.911/1.906 ms
```

Both tunnels remained fully operational after hardening.

---

## 6. Conclusions

### Answers to Questions

**1. How do WireGuard and OpenVPN differ?**

WireGuard is significantly simpler to set up — a working tunnel needs roughly 10 lines of configuration per side, no PKI, and no certificate management. OpenVPN needs a full PKI built before you can even write the config file. In terms of performance, WireGuard runs entirely in the Linux kernel and uses ChaCha20-Poly1305, giving it slightly lower latency (~8–10 ms in this lab). OpenVPN runs in userspace with TLS handshake overhead, putting it at ~10–13 ms here — though on a local LAN this difference is minimal. The more meaningful difference is in security posture: WireGuard's fixed algorithm set means there is nothing to misconfigure, while OpenVPN's flexibility means security depends entirely on getting the config right.

**2. Are the default cryptographic settings strong enough without changes?**

WireGuard has no negotiable cipher settings at all. It uses ChaCha20-Poly1305 for encryption, Curve25519 for key exchange, and BLAKE2s for hashing — and none of these can be changed. This turns out to be a strength, since the defaults are already secure and there is nothing to misconfigure.

OpenVPN is the opposite. My initial config only enforced TLS 1.2 as the minimum, which still allows weaker cipher suites to be negotiated. After checking what OpenVPN actually uses by default, I added explicit settings to enforce TLS 1.3, restrict the data cipher to AES-256-GCM, and lock down the handshake cipher suite. The short answer is that WireGuard is secure out of the box, while OpenVPN needs explicit hardening to get there.

**3. What does a minimal, hardened VPN config look like?**

For WireGuard: generate key pairs, write a minimal config, set file permissions to `600`, and optionally add a PSK. Nothing else is needed.

For OpenVPN: build a PKI with easy-rsa, configure `tls-crypt`, enforce TLS 1.3, restrict `data-ciphers` to AES-256-GCM, pin the cipher suite with `tls-ciphersuites`, and add `remote-cert-tls server` on the client. Config files need `600` permissions too.

**4. How do you verify that traffic is actually encrypted?**

I used a three-layer approach: (1) confirm the virtual interface exists (`ip addr show wg0` or `tun0`), proving the software is running; (2) ping the peer's VPN IP, proving end-to-end connectivity and successful authentication; (3) run `tcpdump` on the physical interface during a ping — if only opaque UDP packets appear with no visible ICMP content, the tunnel is encrypting correctly. For OpenVPN, the server journal adds a fourth check, showing the exact TLS version and cipher suite negotiated on each connection.

### Protocol Comparison

| Criterion | WireGuard | OpenVPN |
|-----------|-----------|---------|
| Configuration complexity | Low — ~10 lines per side, no PKI | High — PKI setup, cert management, longer configs |
| Default cipher suite | ChaCha20-Poly1305 (fixed, non-negotiable) | Negotiable — AES-256-GCM configured explicitly |
| Key exchange | Curve25519 (ECDH, static + ephemeral) | X25519 ephemeral (TLS 1.3) |
| Perfect forward secrecy | Yes, ephemeral keys per session | Yes, via TLS 1.3 ephemeral key exchange |
| Performance (this lab) | ~8–10 ms avg latency | ~10–13 ms avg latency |
| TLS used | No | Yes (TLS 1.3) |
| Adding new clients | Add public key to server config | Issue new certificate signed by CA |

### Recommendations

- **Choose WireGuard** when simplicity and a small attack surface matter. It is a natural fit for site-to-site tunnels, IoT device connectivity, and any setup where the peer list is small and known in advance. The fixed cryptography removes one entire class of misconfiguration errors.

- **Choose OpenVPN** when you need to manage a larger number of clients, when you need certificate revocation (WireGuard has no built-in revocation mechanism), or when you need to integrate with an existing PKI.

- **In either case:** set file permissions to `600` on all key material, use `tls-crypt` or an equivalent for OpenVPN, and always verify with tcpdump after setup rather than just trusting the service status output.

---

## 7. References

1. OpenVPN Inc., "OpenVPN Community How-To," *OpenVPN Community Resources*. Available: https://openvpn.net/community-resources/how-to/

2. OpenVPN Project, "easy-rsa Quickstart README," *GitHub, OpenVPN/easy-rsa*. Available: https://github.com/OpenVPN/easy-rsa/blob/master/README.quickstart.md

3. Debian Wiki Contributors, "OpenVPN," *Debian Wiki*. Available: https://wiki.debian.org/OpenVPN

4. WireGuard Project, "WireGuard: fast, modern, secure VPN tunnel," *WireGuard.com*. Available: https://www.wireguard.com/
