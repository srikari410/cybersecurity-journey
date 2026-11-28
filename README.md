# Cybersecurity Journey

Hi, I'm Srikari, a B.Tech Computer Science (Cybersecurity) student at Sreenidhi Institute of Science and Technology, Ghatkesar.

I'm building hands-on skills in **Blue Team / SOC** and **Digital Forensics & Incident Response (DFIR)**. This repo documents everything I practise: labs, write-ups, scripts and projects.

## My home lab

| Machine               | Role                    | Specs                         |
|-----------------------|-------------------------|-------------------------------|
| Kali Linux 2026.2     | Attacker / analysis     | 4 GB RAM, 2 vCPU              |
| Windows 11 Enterprise | Target / forensics      | 8 GB RAM, 2 vCPU, TPM 2.0     | 
| Host                  | Ubuntu + VirtualBox 7.2 | Intel Core Ultra 7, 32 GB RAM |

- **Network:** private host-only network (192.168.56.0/24), isolated from the internet, plus NAT for updates
- **Snapshots** for quick rollback after every experiment

![Kali pinging Windows](ping-kali-to-windows.png.png)
![Windows pinging Kali](ping-windows-to-kali.png.png)

### Problems I solved while building it
- VirtualBox driver blocked by **UEFI Secure Boot**: enrolled a MOK signing key and rebuilt the kernel modules
- Kali VM freezing on an Intel hybrid-core CPU: diagnosed with VBox.log, fixed by tuning vCPUs and paravirtualisation
- Removed a stuck installer ISO with `VBoxManage storageattach`

## Roadmap
- [x] Level 0: Lab setup
- [ ] Level 1: Fundamentals (networking, Linux, Windows, Python, web)
- [ ] Level 2: Blue Team / SOC
- [ ] Level 3: Digital forensics & incident response
- [ ] Level 4: Portfolio projects

## Certifications
- Cisco: Introduction to Cybersecurity
- Fortinet: Getting Started in Cybersecurity, Introduction to the Threat Landscape
- Palo Alto Networks: Cybersecurity, Network Security, Security Operations and Cloud Security Fundamentals

## Connect
- LinkedIn: www.linkedin.com/in/srikari-rudrabhatla-02ba0a364
- TryHackMe: https://tryhackme.com/p/srikari410
