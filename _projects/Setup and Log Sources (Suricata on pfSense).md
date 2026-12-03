---
layout: default
title: Trace Lab Phase 1
permalink: /_projects/tracelab/phase-1/
---

## Phase 1 — Setup and Log Sources (Suricata on pfSense)

**Date:** 2026-10-17

### Environment
- Host OS: Windows 11 Pro, connected to home router.
- pfSense (VM) configured as the router/gateway connecting Kali Linux and Metasploitable2 on an internal network.
- Tools in lab: pfSense + Suricata (IDS), Metasploitable2, Kali Linux.

### Initial access issue
Could not reach the pfSense webConfigurator at first — URL was entered as `https://192.168.1.1/24`, which is invalid (the `/24` is a CIDR prefix, not a URL path). Corrected to `https://192.168.1.1`. Confirmed Kali's IP (192.168.1.101/24) was on the correct subnet via `ip a`.

### Suricata installation issues
Package Manager install attempt failed repeatedly with "unable to retrieve package information." Troubleshooting, in the order performed:

1. Ran `ping 8.8.8.8` (Diagnostics > Ping, not DNS Lookup) from pfSense to test raw WAN connectivity — initially showed intermittent loss, later a direct test showed 100% packet loss.
2. Checked Diagnostics > DNS Lookup for `pkg.freebsd.org` — failed to resolve; only the local resolver (127.0.0.1) responded, upstream servers (8.8.8.8, 8.8.4.4) gave no response.
3. Disabled the DNS Resolver and enabled the DNS Forwarder instead — did not fix the issue.
4. Verified System > General Setup DNS server settings were correct (8.8.8.8, 8.8.4.4 listed, override unchecked) — not the cause.
5. Checked Status > Interfaces > WAN — found DHCP status showing "down" despite the link being up, meaning WAN had no lease and no gateway.
6. Clicked "Renew WAN" — this restored the DHCP lease. DNS Lookup for `pkg.freebsd.org` then resolved successfully with multiple A/AAAA records.
7. Package Manager still failed after the DHCP fix. Ran `pkg update -f` directly from the pfSense shell (console option 8) — this succeeded ("All repositories are up to date"), confirming the repo itself was reachable and the GUI was likely showing a stale error.
8. Root cause of the remaining GUI failure was the system clock being out of NTP sync (not just the displayed date, which looked correct) — causing TLS certificate validation to fail on package fetches. Once time sync was corrected, the GUI-based install proceeded further.
9. Even after the clock fix, one install attempt failed mid-way with `pkg-static: An error occured while fetching package` on a specific package (nss-3.93) — treated as transient/intermittent fetch failure, likely related to host resource contention (multiple VMs running on a 16GB laptop) rather than a configuration issue.
10. Installed Suricata directly from the pfSense shell instead of the GUI, which succeeded:
    ```
    pkg install pfSense-pkg-suricata
    ```

### Suricata configuration
1. Services > Suricata > Interfaces — added LAN (em1), the interface facing Metasploitable2.
2. On enabling the LAN interface, pfSense warned that Suricata requires Hardware Checksum Offloading, Hardware TCP Segmentation Offloading, and Hardware Large Receive Offloading to all be disabled for proper operation on this NIC type (VirtualBox e1000). Went to System > Advanced > Networking and checked all three "Disable hardware..." boxes, saved, and rebooted pfSense for the change to take effect.
3. Left default rule categories (ET Open) enabled on the interface — no additional heavy rule sets added.
4. Started the interface and confirmed it showed "running" (green).
5. Generated test traffic from Kali: `ping -c 4 192.168.1.1` and an `nmap -sS 192.168.1.1` scan.
6. Checked Services > Suricata > Alerts for the LAN interface.

### Suricata — Result
The Nmap scan was logged under Suricata's Alerts for the LAN interface, showing TCP and ICMP entries between 192.168.1.101 (Kali) and 192.168.1.1 (pfSense) (screenshot captured).
<img width="1023" height="312" alt="Pasted image 20261017211034" src="https://github.com/user-attachments/assets/2acb6652-559c-4e19-8fbf-37228d532479" />


### Reconnaissance — Metasploitable2 target identification
Ran a full service/version scan against Metasploitable2 to confirm the target's IP and enumerate attack surface for Phase 2:

```
nmap -Pn -sV -sC 192.168.1.103
```

Key results:

```
PORT     STATE SERVICE     VERSION
21/tcp   open  ftp         vsftpd 2.3.4
22/tcp   open  ssh         OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)
23/tcp   open  telnet      Linux telnetd
25/tcp   open  smtp        Postfix smtpd
53/tcp   open  domain      ISC BIND 9.4.2
80/tcp   open  http        Apache httpd 2.2.8 ((Ubuntu) DAV/2)
111/tcp  open  rpcbind     2 (RPC #100000)
139/tcp  open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
445/tcp  open  netbios-ssn Samba smbd 3.0.20-Debian (workgroup: WORKGROUP)
512/tcp  open  exec        netkit-rsh rexecd
513/tcp  open  login
514/tcp  open  tcpwrapped
1099/tcp open  java-rmi    GNU Classpath grmiregistry
1524/tcp open  bindshell   Metasploitable root shell
2049/tcp open  nfs         2-4 (RPC #100003)
2121/tcp open  ftp         ProFTPD 1.3.1
3306/tcp open  mysql       MySQL 5.0.51a-3ubuntu5
5432/tcp open  postgresql  PostgreSQL DB 8.3.0 - 8.3.7
5900/tcp open  vnc         VNC (protocol 3.3)
6000/tcp open  X11         (access denied)
6667/tcp open  irc         UnrealIRCd
8009/tcp open  ajp13       Apache Jserv (Protocol v1.3)
8180/tcp open  http        Apache Tomcat/Coyote JSP engine 1.1
```

Notable findings:
- `vsftpd 2.3.4` on port 21 — a well-documented backdoored version (CVE-2011-2523), likely Phase 2 target.
- `UnrealIRCd` on 6667 — also known to have a backdoored version (CVE-2010-2075).
- `1524/tcp open bindshell Metasploitable root shell` — a root shell already exposed directly on this port, by design, for the lab.
- SMB signing disabled (`message_signing: disabled (dangerous, but default)`).
- Both SSL services (SMTP, PostgreSQL) presenting expired, self-signed certificates and supporting SSLv2.

### Host-side log source — Metasploitable2
Connected via SSH (`msfadmin:msfadmin`, port 22) rather than Telnet (port 23), which was left untouched as a future attack target rather than used for admin access.

Confirmed both `/var/log/auth.log` and `/var/log/syslog` exist and are actively populating. Excerpts below correspond to the Nmap scan above being run from Kali (192.168.1.101):

**auth.log** — captured SSH negotiation noise from Nmap's version/script scanning, and the subsequent legitimate SSH login:
```
Dec  3 03:38:06 metasploitable sshd[4822]: Protocol major versions differ for 192.168.1.101: SSH-2.0-OpenSSH_4.7p1 Debian-8ubuntu1 vs. SSH-1.5-Nmap-SSH1-Hostkey
Dec  3 03:38:07 metasploitable sshd[4824]: Protocol major versions differ for 192.168.1.101: SSH-2.0-OpenSSH_4.7p1 Debian-8ubuntu1 vs. SSH-1.5-NmapNSE_1.0
Dec  3 03:39:45 metasploitable sshd[4913]: Accepted password for msfadmin from 192.168.1.101 port 57542 ssh2
Dec  3 03:39:45 metasploitable sshd[4915]: pam_unix(sshd:session): session opened for user msfadmin by (uid=0)
```
Also visible: an earlier failed console login attempt unrelated to the scan (`login[4641]: FAILED LOGIN ... FOR 'UNKNOWN'`), and rsh/rlogin connection attempts on "illegal ports" from 192.168.1.101, consistent with Nmap's `-sC` default script probing.

**syslog** — captured repeated Postfix SMTP STARTTLS probe/disconnect cycles from Nmap's SMTP script enumeration:
```
Dec  3 03:38:08 metasploitable postfix/smtpd[4754]: connect from unknown[192.168.1.101]
Dec  3 03:38:08 metasploitable postfix/smtpd[4754]: SSL_accept error from unknown[192.168.1.101]: -1
Dec  3 03:38:08 metasploitable postfix/smtpd[4754]: lost connection after STARTTLS from unknown[192.168.1.101]
Dec  3 03:38:08 metasploitable postfix/smtpd[4754]: disconnect from unknown[192.168.1.101]
```

### GAPS
- Exact full Suricata alert list (beyond the screenshot) not recorded in text form.
- No packet capture (pcap) saved alongside the Suricata alerts for this test traffic — may be worth enabling for Phase 2's actual attack evidence.

---
**Status:** Both log sources (Suricata/network-side, Metasploitable2 auth.log+syslog/host-side) confirmed working and already capturing real reconnaissance traffic. **Next:** Phase 2 — generate real attack traffic (vsftpd 2.3.4 backdoor is the strongest documented starting point from the scan results) and capture the resulting evidence in both log sources. **Risk:** the intermittent pfSense package-fetch issue from setup was never fully root-caused; unrelated to attack work but worth remembering if package management comes up again.




---
**Status:** Suricata installed and generating alerts from LAN-side test traffic, after resolving a WAN DHCP lease failure and an NTP/clock sync issue that blocked package installation. **Next:** confirm Metasploitable2 is producing host-side logs as the second log source, then begin Phase 2 (generate real attack traffic against Metasploitable2). **Risk:** the intermittent package-fetch failures (step 9) were never fully root-caused — if they recur during later package installs, retry via shell rather than re-diagnosing network config from scratch.
