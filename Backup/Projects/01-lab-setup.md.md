---
title:
description: Challenge room to investigate a compromised host.
pubDate: 2026-11-03
categories:
  - SOC
  - Walkthrough
  - TryHackMe
  - Network
tags:
  - Lessons
image: /image/networksecess.png
---
---


---


OPNSENSE

![](Pasted%20image%2020261122172202.png)

![](Pasted%20image%2020261122172325.png)

name: root
pass: SocLab2026!


![](Pasted%20image%2020261122195948.png)

So, we can do it in the settings, also we need network adapters.
![](Pasted%20image%2020261122200132.png)

![](Pasted%20image%2020261122200324.png)

![](Pasted%20image%2020261122200901.png)

![](Pasted%20image%2020261122201007.png)

![](Pasted%20image%2020261122203035.png)


Pentru a configura interfețele opționale (`OPT1`, `OPT2` și `OPT3`), procesul este identic cu cel de la `LAN`, cu o singură diferență: OPNsense nu îți va mai pune la final întrebările legate de interfața Web GUI (HTTPS, certificat, anti-lockout), ci te va întoarce direct la meniul principal după setarea DHCP-ului.

Iată pașii exacți pentru fiecare dintre cele trei rețele:

**1.Configurează OPT1 (SOC-DMZ - em2):**IP Static, fără DHCP.

Din meniul principal, tastează `2` (Set interface IP address) și apasă **Enter**.

- **Available interfaces:** Tastează numărul din dreptul **OPT1** (de obicei `2`) și apasă **Enter**.
    
- `Configure IPv4 address OPT1 interface via DHCP? [y/N]` -> tastează `n` și apasă **Enter**.
    
- `Enter the new OPT1 IPv4 address:` -> tastează `192.168.20.1` și apasă **Enter**.
    
- `Enter the new OPT1 IPv4 subnet bit count:` -> tastează `24` și apasă **Enter**.
    
- `For a WAN, enter the new OPT1 IPv4 upstream gateway address. For a LAN, press <ENTER> for none:` -> apasă direct **Enter** (fără să scrii nimic).
    
- `Configure IPv6 address OPT1 interface via WAN tracking? [y/N]` -> tastează `n` și apasă **Enter**.
    
- `Configure IPv6 address OPT1 interface via DHCP6? [y/N]` -> tastează `n` și apasă **Enter**.
    
- `Enter the new OPT1 IPv6 address. Press <ENTER> for none:` -> apasă direct **Enter**.
    
- `Do you want to enable the DHCP server on OPT1? [y/N]` -> tastează `n` și apasă **Enter** (serverul Ubuntu va avea IP static). _Verification:_ Te întoarce în meniul principal, unde în dreptul `OPT1 (em2)` apare acum `v4: 192.168.20.1/24`.
    

**2.Configurează OPT2 (SOC-Users - em3):**IP Static + Server DHCP activ.

Din meniul principal, tastează din nou `2` și apasă **Enter**.

- **Available interfaces:** Tastează numărul din dreptul **OPT2** (de obicei `3`) și apasă **Enter**.
    
- `Configure IPv4 address OPT2 interface via DHCP? [y/N]` -> tastează `n` și apasă **Enter**.
    
- `Enter the new OPT2 IPv4 address:` -> tastează `192.168.30.1` și apasă **Enter**.
    
- `Enter the new OPT2 IPv4 subnet bit count:` -> tastează `24` și apasă **Enter**.
    
- `Upstream gateway address:` -> apasă direct **Enter**.
    
- `IPv6 via WAN tracking? [y/N]` -> tastează `n` și apasă **Enter**.
    
- `IPv6 via DHCP6? [y/N]` -> tastează `n` și apasă **Enter**.
    
- `Enter the new OPT2 IPv6 address:` -> apasă direct **Enter**.
    
- `Do you want to enable the DHCP server on OPT2? [y/N]` -> tastează `y` și apasă **Enter** (ca mașina Windows 11 să primească IP automat).
    
- `Enter the start address of the IPv4 client address range:` -> tastează `192.168.30.100` și apasă **Enter**.
    
- `Enter the end address of the IPv4 client address range:` -> tastează `192.168.30.200` și apasă **Enter**. _Verification:_ În meniul principal, în dreptul `OPT2 (em3)` apare `v4: 192.168.30.1/24`.
    

**3.Configurează OPT3 (SOC-Management - em4):**IP Static + Server DHCP activ.

Din meniul principal, tastează `2` și apasă **Enter**.

- **Available interfaces:** Tastează numărul din dreptul **OPT3** (de obicei `4`) și apasă **Enter**.
    
- `Configure IPv4 address OPT3 interface via DHCP? [y/N]` -> tastează `n` și apasă **Enter**.
    
- `Enter the new OPT3 IPv4 address:` -> tastează `192.168.40.1` și apasă **Enter**.
    
- `Enter the new OPT3 IPv4 subnet bit count:` -> tastează `24` și apasă **Enter**.
    
- `Upstream gateway address:` -> apasă direct **Enter**.
    
- `IPv6 via WAN tracking? [y/N]` -> tastează `n` și apasă **Enter**.
    
- `IPv6 via DHCP6? [y/N]` -> tastează `n` și apasă **Enter**.
    
- `Enter the new OPT3 IPv6 address:` -> apasă direct **Enter**.
    
- `Do you want to enable the DHCP server on OPT3? [y/N]` -> tastează `y` și apasă **Enter** (pentru ca Wazuh OVA să își ia IP automat la pornire).
    
- `Enter the start address of the IPv4 client address range:` -> tastează `192.168.40.100` și apasă **Enter**.
    
- `Enter the end address of the IPv4 client address range:` -> tastează `192.168.40.200` și apasă **Enter**. _Verification:_ În meniul principal, în dreptul `OPT3 (em4)` apare `v4: 192.168.40.1/24`, iar toate cele 5 interfețe au acum IP-urile alocate.



---

Windows Server 2022

![](Pasted%20image%2020261122204038.png)

![](Pasted%20image%2020261122204501.png)

![](Pasted%20image%2020261122204531.png)

![](Pasted%20image%2020261122204548.png)

![](Pasted%20image%2020261122204606.png)

![](Pasted%20image%2020261126185018.png)

![](Pasted%20image%2020261126185552.png)

![](Pasted%20image%2020261126190230.png)


![](Pasted%20image%2020261126190414.png)

![](Pasted%20image%2020261126190510.png)

![](Pasted%20image%2020261126190535.png)


![](Pasted%20image%2020261126191204.png)


![](Pasted%20image%2020261126191142.png)

instalam ad

![](Pasted%20image%2020261126191430.png)

![](Pasted%20image%2020261126191439.png)

![](Pasted%20image%2020261126191452.png)

![](Pasted%20image%2020261126191506.png)

ADD FEATURES

![](Pasted%20image%2020261126191616.png)

![](Pasted%20image%2020261126191520.png)

![](Pasted%20image%2020261126191531.png)

![](Pasted%20image%2020261126191652.png)

![](Pasted%20image%2020261126191658.png)

![](Pasted%20image%2020261126191813.png)

![](Pasted%20image%2020261126191848.png)

![](Pasted%20image%2020261126191951.png)

![](Pasted%20image%2020261126192039.png)

![](Pasted%20image%2020261126192051.png)

![](Pasted%20image%2020261126192119.png)

![](Pasted%20image%2020261126192129.png)

![](Pasted%20image%2020261126192154.png)





![](Pasted%20image%2020261127153056.png)

![](Pasted%20image%2020261127153233.png)

![](Pasted%20image%2020261127154257.png)

![](Pasted%20image%2020261127154226.png)

![](Pasted%20image%2020261127155249.png)


NEW REINSTALL
UBUNTU 24.04 SERVER

![](Pasted%20image%2020261127230003.png)


TAKE 3
![](Pasted%20image%2020261128034340.png)

192.168.22.137

![](Pasted%20image%2020261128035541.png)

admin
54NeNeCkvWD.A4wnmLod3t896c*ymKup

![](Pasted%20image%2020261128040608.png)


![](Pasted%20image%2020261128042128.png)

![](Pasted%20image%2020261128042301.png)

![](Pasted%20image%2020261128163503.png)


User
newuser
![](Pasted%20image%2020261128170530.png)

![](Pasted%20image%2020261128173138.png)

![](Pasted%20image%2020261128174517.png)

instalare sysmon

`sysmonconfig.xml` de la SwiftOnSecurity

.\Sysmon64.exe -accepteula -i sysmonconfig.xml
![](Pasted%20image%2020261128175216.png)

![](Pasted%20image%2020261128175234.png)

![](Pasted%20image%2020261128175540.png)

![](Pasted%20image%2020261128175525.png)

![](Pasted%20image%2020261128175653.png)



KALI

![](Pasted%20image%2020261202170701.png)

![](Pasted%20image%2020261202175330.png)


DE ACTIVAT SECURITY
