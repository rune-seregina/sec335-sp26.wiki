Table of Contents:
* Intro
  * [Overview and Goals](#overview-and-goals)
* Technical Content
  * [TCP and UDP Scan Against DNS Server](#tcp-and-udp-scan-against-dns-server)
  * [Wireshark Captures](#wireshark-captures)
* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### Overview and Goals
I've learned in my classes that DNS uses port 53 on both TCP and UDP. I have not explored this, as usually TCP is the default option. The goal of this lab is to view the differences between TCP and UDP when it comes to DNS and to observe how both are used.
***
#### TCP and UDP Scan Against DNS Server
* Nmap defaults to TCP, but it can do UDP DNS scans as well using the `-sU` flag (`-sS` for TCP)
  * <img width="926" height="292" alt="image" src="https://github.com/user-attachments/assets/65537801-dae4-4a27-b129-5afd198ca23c" />
***
#### Wireshark Captures
* UDP Nmap Scan:
  * <img width="626" height="254" alt="image" src="https://github.com/user-attachments/assets/a6729712-f63e-44b6-a2ce-20b2b90e3dd2" />

* TCP Nmap Scan:
  * <img width="1208" height="722" alt="image" src="https://github.com/user-attachments/assets/657d0138-dc65-4efd-8a12-6e25d7f917ca" />

* TCP Stream of a DNS Zone Transfer:
  * <img width="936" height="778" alt="image" src="https://github.com/user-attachments/assets/ac1c8515-b5a3-4e40-a4e0-a948c30d84e4" />
***
#### Troubleshooting
I was initially NOT sure how to do a capture filter as opposed to a display filter on Wireshark, but I learned that the option is before starting a capture with slightly different syntax: (ex: port 53 instead of tcp.port==53).
***
#### Reflection
I think it would have been helpful in this lab to do a bit more digging into the packet captures to understand how the TCP and UDP scans differed, or at least have some research questions to answer.