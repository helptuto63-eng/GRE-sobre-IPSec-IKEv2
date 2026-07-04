# 05 — VPN GRE sobre IPSec con IKEv2 Site-to-Site

> **Laboratorio de Redes y VPN** | PNetLab + Cisco IOSv
> 📌 Matrícula: 20231310 — Eliezer Junior Genao — ITLA 2026

---

## Índice

1. [Objetivo del laboratorio](#1-objetivo-del-laboratorio)
2. [Objetivo de la VPN](#2-objetivo-de-la-vpn)
3. [Conceptos clave](#3-conceptos-clave)
4. [Parámetros de configuración](#4-parámetros-de-configuración)
5. [Documentación de la red](#5-documentación-de-la-red)
6. [Scripts de configuración](#6-scripts-de-configuración)
7. [Verificación y funcionamiento](#7-verificación-y-funcionamiento)
8. [Capturas de pantalla](#8-capturas-de-pantalla)
9. [Archivos del repositorio](#9-archivos-del-repositorio)

---

## 1. Objetivo del laboratorio

Demostrar la implementación de un **túnel GRE protegido por IPSec con IKEv2**. Es funcionalmente idéntico a la práctica GRE/IKEv1 pero moderniza la negociación de Fase 1 usando el protocolo IKEv2, que ofrece negociación en 4 mensajes, arquitectura modular y mayor seguridad.

La diferencia clave respecto a GRE/IKEv1 es que el **ipsec profile agrega `set ikev2-profile`**, y la Fase 1 usa `crypto ikev2 proposal`, `keyring` y `profile` en lugar de `crypto isakmp policy`.

---

## 2. Objetivo de la VPN

| Campo | Detalle |
|-------|---------|
| **Tipo** | Site-to-Site — GRE sobre IPSec |
| **Encapsulación** | GRE (proto 47) protegido por ESP |
| **Modo IPSec** | Transport |
| **Protocolo Fase 1** | IKEv2 |
| **Plataforma** | PNetLab — Cisco IOSv |
| **Peers** | R1 (20.23.13.1) ↔ R2 (20.23.10.2) |

---

## 3. Conceptos clave

### Diferencia entre GRE/IKEv1 y GRE/IKEv2

| Componente | GRE/IKEv1 | GRE/IKEv2 |
|-----------|-----------|-----------|
| Fase 1 | `crypto isakmp policy` | `crypto ikev2 proposal` + `keyring` + `profile` |
| PSK | `crypto isakmp key` | `crypto ikev2 keyring` |
| Mensajes negociación | 6 | 4 |
| IPSec profile | `set transform-set` | `set transform-set` + **`set ikev2-profile`** |
| Tunnel0 | `tunnel mode gre ip` | `tunnel mode gre ip` (igual) |
| Transform-set modo | transport (igual) | transport (igual) |
| Verificación | `show crypto isakmp sa` | `show crypto ikev2 sa` |

### Lo que NO cambia respecto a GRE/IKEv1

```
✅ tunnel mode gre ip       — igual
✅ mode transport           — igual
✅ ip route via Tunnel0     — igual
✅ Encapsulación GRE + ESP  — igual
✅ Red del túnel 10.10.10.0/30 — igual
```

### Lo que SÍ cambia

```
❌ crypto isakmp policy 10  → ✅ crypto ikev2 proposal PROP_IKEv2
❌ crypto isakmp key        → ✅ crypto ikev2 keyring KEYRING_GRE
❌ (no existía)             → ✅ crypto ikev2 profile PROFILE_GRE
❌ crypto ipsec profile: solo set transform-set
                            → ✅ crypto ipsec profile: set transform-set
                                                     + set ikev2-profile
```

---

## 4. Parámetros de configuración

### IKEv2 Proposal

| Parámetro | Valor |
|-----------|-------|
| Cifrado | AES-CBC-256 |
| Integridad | SHA-256 |
| Grupo DH | 14 (2048 bits) |

### IKEv2 Keyring

| Parámetro | R1 | R2 |
|-----------|----|----|
| Nombre peer | `R2` | `R1` |
| Dirección peer | `20.23.10.2` | `20.23.13.1` |
| Pre-shared Key | `C1sc0VPN123!` | `C1sc0VPN123!` |

### IKEv2 Profile

| Parámetro | R1 | R2 |
|-----------|----|----|
| Match remote | `20.23.10.2 /32` | `20.23.13.1 /32` |
| Auth remote | pre-share | pre-share |
| Auth local | pre-share | pre-share |
| Keyring | KEYRING_GRE | KEYRING_GRE |

### Fase 2 — IPSec Profile

| Parámetro | Valor |
|-----------|-------|
| Transform Set | `TS_GRE` |
| Modo | **transport** |
| Cifrado | AES-256 |
| Integridad | SHA-256 |
| **ikev2-profile** | **PROFILE_GRE** |

### Tunnel0

| Parámetro | R1 | R2 |
|-----------|----|----|
| IP | 10.10.10.1/30 | 10.10.10.2/30 |
| Source | e0/1 (20.23.13.1) | e0/1 (20.23.10.2) |
| Destination | 20.23.10.2 | 20.23.13.1 |
| Mode | gre ip | gre ip |
| Protection | GRE_IPSEC_V2 | GRE_IPSEC_V2 |

---

## 5. Documentación de la red

### Topología

```
  VPC-A                   SITE A                           SITE B                VPC-B
172.20.31.10         ┌─────────────┐                 ┌─────────────┐        172.20.10.10
    │                │     R1      │                 │     R2      │              │
  [SW-A]────e0/0────>│ 172.20.31.1 │─────────────────│ 172.20.10.1 │<────e0/0─[SW-B]
                     │ 20.23.13.1  │       ISP        │ 20.23.10.2  │
                     │Tun0 GRE     │                 │Tun0 GRE     │
                     │10.10.10.1   │                 │10.10.10.2   │
                     └─────────────┘                 └─────────────┘
                            │           ┌───────┐          │
                            └───────────│  ISP  │──────────┘
                          20.23.13.2    └───────┘  20.23.10.1

          ◄═══ Túnel GRE (10.10.10.0/30) protegido por IKEv2 ═══►
```

### Tabla de direccionamiento IP

| Dispositivo | Interfaz | Dirección IP | Máscara | Descripción |
|-------------|----------|-------------|---------|-------------|
| R1 | e0/0 | 172.20.31.1 | /24 | LAN Site A |
| R1 | e0/1 | 20.23.13.1 | /30 | WAN hacia ISP |
| R1 | Tunnel0 (GRE) | 10.10.10.1 | /30 | Túnel GRE IKEv2 |
| ISP | e0/1 | 20.23.13.2 | /30 | Enlace hacia R1 |
| ISP | e0/0 | 20.23.10.1 | /30 | Enlace hacia R2 |
| R2 | e0/1 | 20.23.10.2 | /30 | WAN hacia ISP |
| R2 | e0/0 | 172.20.10.1 | /24 | LAN Site B |
| R2 | Tunnel0 (GRE) | 10.10.10.2 | /30 | Túnel GRE IKEv2 |
| VPC-A | eth0 | 172.20.31.10 | /24 | Host Site A |
| VPC-B | eth0 | 172.20.10.10 | /24 | Host Site B |

---

## 6. Scripts de configuración

### 6.1 R1 — GRE sobre IPSec IKEv2

```bash
enable
configure terminal
hostname R1
no ip domain-lookup

interface ethernet0/0
 description LAN-Site-A
 ip address 172.20.31.1 255.255.255.0
 no shutdown

interface ethernet0/1
 description WAN-hacia-ISP
 ip address 20.23.13.1 255.255.255.252
 no shutdown

ip route 0.0.0.0 0.0.0.0 20.23.13.2

! --- IKEv2 PROPOSAL ---
crypto ikev2 proposal PROP_IKEv2
 encryption aes-cbc-256
 integrity sha256
 group 14

crypto ikev2 policy POL_IKEv2
 proposal PROP_IKEv2

! --- IKEv2 KEYRING ---
crypto ikev2 keyring KEYRING_GRE
 peer R2
  address 20.23.10.2
  pre-shared-key C1sc0VPN123!

! --- IKEv2 PROFILE ---
crypto ikev2 profile PROFILE_GRE
 match identity remote address 20.23.10.2 255.255.255.255
 authentication remote pre-share
 authentication local pre-share
 keyring local KEYRING_GRE

! --- FASE 2: TRANSPORT MODE ---
crypto ipsec transform-set TS_GRE esp-aes 256 esp-sha256-hmac
 mode transport

! --- IPSEC PROFILE con IKEv2 ---
crypto ipsec profile GRE_IPSEC_V2
 set transform-set TS_GRE
 set ikev2-profile PROFILE_GRE

! --- TUNNEL0 GRE ---
interface tunnel0
 description GRE-sobre-IPSec-IKEv2-hacia-R2
 ip address 10.10.10.1 255.255.255.252
 tunnel source ethernet0/1
 tunnel destination 20.23.10.2
 tunnel mode gre ip
 tunnel protection ipsec profile GRE_IPSEC_V2
 no shutdown

ip route 172.20.10.0 255.255.255.0 tunnel0

end
write memory
```

### 6.2 R2 — GRE sobre IPSec IKEv2

```bash
enable
configure terminal
hostname R2
no ip domain-lookup

interface ethernet0/0
 ip address 172.20.10.1 255.255.255.0
 no shutdown

interface ethernet0/1
 ip address 20.23.10.2 255.255.255.252
 no shutdown

ip route 0.0.0.0 0.0.0.0 20.23.10.1

crypto ikev2 proposal PROP_IKEv2
 encryption aes-cbc-256
 integrity sha256
 group 14

crypto ikev2 policy POL_IKEv2
 proposal PROP_IKEv2

crypto ikev2 keyring KEYRING_GRE
 peer R1
  address 20.23.13.1
  pre-shared-key C1sc0VPN123!

crypto ikev2 profile PROFILE_GRE
 match identity remote address 20.23.13.1 255.255.255.255
 authentication remote pre-share
 authentication local pre-share
 keyring local KEYRING_GRE

crypto ipsec transform-set TS_GRE esp-aes 256 esp-sha256-hmac
 mode transport

crypto ipsec profile GRE_IPSEC_V2
 set transform-set TS_GRE
 set ikev2-profile PROFILE_GRE

interface tunnel0
 description GRE-sobre-IPSec-IKEv2-hacia-R1
 ip address 10.10.10.2 255.255.255.252
 tunnel source ethernet0/1
 tunnel destination 20.23.13.1
 tunnel mode gre ip
 tunnel protection ipsec profile GRE_IPSEC_V2
 no shutdown

ip route 172.20.31.0 255.255.255.0 tunnel0

end
write memory
```

---

## 7. Verificación y funcionamiento

```bash
# Tunnel0 GRE/IP con protección IKEv2
show interface tunnel0

# IKEv2 SA en estado READY
show crypto ikev2 sa

# Detalle completo con algoritmos negociados
show crypto ikev2 sa detail

# Contadores en modo transport
show crypto ipsec sa | include encaps|decaps

# Ruta vía Tunnel0
show ip route

# Ping
ping 172.20.10.10
```

### Salida esperada — show crypto ikev2 sa

```
IPv4 Crypto IKEv2  SA
Tunnel-id  Local            Remote           Status
1          20.23.13.1/500   20.23.10.2/500   READY
  Encr: AES-CBC, keysize: 256, PRF: SHA256, Hash: SHA256, DH Grp:14
```

### Salida esperada — show interface tunnel0

```
Tunnel0 is up, line protocol is up
  Tunnel source 20.23.13.1 (Ethernet0/1), destination 20.23.10.2
  Tunnel protocol/transport GRE/IP
  Tunnel protection via IPSec (profile "GRE_IPSEC_V2")
```

---

## 8. Capturas de pantalla

### 8.1 Topología en PNetLab
```
[CAPTURA 1] — Todos los nodos activos.
```
### 8.2 Tunnel0 GRE/IP con protección IKEv2
```
[CAPTURA 2] — R1# show interface tunnel0
Confirma: GRE/IP y profile GRE_IPSEC_V2 aplicado.
```
### 8.3 IKEv2 SA en READY
```
[CAPTURA 3] — R1# show crypto ikev2 sa
Estado READY, algoritmos AES-256/SHA256/DH14.
```
### 8.4 Contadores modo transport
```
[CAPTURA 4] — R1# show crypto ipsec sa
Encaps/decaps subiendo, modo transport confirmado.
```
### 8.5 Ping exitoso VPC-A → VPC-B
```
[CAPTURA 5] — VPC-A> ping 172.20.10.10
```

---

## 9. Archivos del repositorio

```
20231310_GRE-sobre-IPSec-IKEv2/
├── README.md
├── 20231310_GRE-sobre-IPSec-IKEv2_Documentacion.pdf
├── capturas/
│   ├── 01_topologia_pnetlab.png
│   ├── 02_tunnel0_gre_ikev2.png
│   ├── 03_ikev2_sa_ready.png
│   ├── 04_ipsec_sa_transport.png
│   └── 05_ping_exitoso.png
└── scripts/
    ├── 20231310_GRE-sobre-IPSec-IKEv2_R1.txt
    ├── 20231310_GRE-sobre-IPSec-IKEv2_R2.txt
    └── 20231310_GRE-sobre-IPSec-IKEv2_ISP.txt
```

---

> 📹 **Video:** Ver `links.txt`
> 📄 **PDF:** `20231310_GRE-sobre-IPSec-IKEv2_Documentacion.pdf`

*Matrícula: 20231310 — Eliezer Junior Genao — ITLA 2026*
# GRE-sobre-IPSec-IKEv2
