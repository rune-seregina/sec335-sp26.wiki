Table of Contents:
* Intro
  * [Overview and Goals](#overview-and-goals)
  * [Nmap Guide](#nmap-guide)
* Technical Content
  * Part 1
    * [TCP Handshake](#tcp-handshake)
    * [Port Scanner Script](#port-scanner-script)
    * [/dev/tcp/](#devtcp)
    * [Nmap](#nmap)
      * [Nmap on a Single Port](#nmap-on-a-single-port)
      * [Limiting Nmap's Host Discovery](#limiting-nmaps-host-discovery)
  * Part 2
    * [Windows IP and RDP Setup](#windows-ip-and-rdp-setup)
      * [Nmap from Kali](#nmap-from-kali)
    * [Nmap Version Detection](#nmap-version-detection)
      * [Windows Open Ports](#windows-open-ports)
* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### Nmap Guide
* Default scan: `sudo nmap XX.XX.XX.XX`
* [Host Discovery](https://nmap.org/book/man-host-discovery.html)
  * Recommended command for scanning one host OR network: 
    * `sudo nmap -n -vv -sn XX.XX.XX.XX`
    * `sudo nmap -n -vv -sn XX.XX.XX.XX/XX`
    * Flags:
      * `-n` means no DNS resolution
      * `-vv` means double verbosity, increases amount of info provided in output
      * `-sn` means no port scan, only for host discovery
    * Output: 
      * <img width="525" height="184" alt="{FC385287-C64C-443D-9467-89A7E4FCE325}" src="https://github.com/user-attachments/assets/fb4e3b94-735c-446d-8630-4b72dd11e508" />
  * Other important flags:
    * `-Pn` means no ping
* [Port Scanning](https://nmap.org/book/man-port-scanning-techniques.html)
  * Scanning one TCP port: `sudo nmap XX.XX.XX.XX -p XXXX`
  * Scanning a range of TCP ports: `sudo nmap XX.XX.XX.XX -p X-XXXX`
  * Scanning specific TCP ports: `sudo nmap XX.XX.XX.XX -p X,XX,XXX,XXXX`
  * Output:
    * <img width="593" height="259" alt="image" src="https://github.com/user-attachments/assets/e79e9870-dcea-4c1d-ad72-217b97eb4b4d" />
  * Other important flags:
    * `-sV` means service and version detection
    * `-A` means enable OS detection, version detection, script scanning, and trace route
***
#### Overview and Goals
Now that I have a list of hosts on my target network (10.0.5.0/24), I want to practice the basics of port scanning as part of my active recon to learn more about them. I practice these techniques on various hosts on my target network and my Windows host (10.0.17.49) to learn what tools to use and what their outputs mean. I aim to utilize a variety of tools, including initiating TCP connections from the CLI/bash scripts using /dev/tcp/, and using nmap to gain information about specific ports.
***
#### TCP Handshake
* I use Wireshark to capture a TCP handshake connection between my Kali (10.0.17.28) and 10.0.5.21 on TCP port 80.
  * `bash -c "echo >/dev/tcp/10.0.5.21/80"`
  * <img width="857" height="141" alt="{A8F85577-7000-4ADC-BFBB-0315B85F5EB2}" src="https://github.com/user-attachments/assets/e3b105a1-b8b1-42e3-99ea-9becf71d0b04" />

    * The Wireshark capture features TCP flags during both setup and teardown of the connection
      * SYN --> SYN/ACK --> PSH(push)/ACK --> FIN/ACK --> ACK --> FIN/ACK --> ACK
***
#### Port Scanner Script
* [portscanner.sh](https://github.com/rune-seregina/sec335-sp26/blob/main/mod2/portscanner.sh)
```
hostfile=$1
portfile=$2
```
* sets two user inputs: one for host file and one for port file (what to try to tcp connect to)
```
# error checking
if [[ $hostfile != *".txt" ]]; then
  printf "Please use a .txt file for hostfile and portfile.\nUsage: ./portscanner.sh (nameofhostfile).txt (nameofportfile).txt" && \
  exit 1
fi

if [[ $portfile != *".txt" ]]; then
  printf "Please use a .txt file for hostfile and portfile.\nUsage: ./portscanner.sh (nameofhostfile).txt (nameofportfile).txt" && \
  exit 1
fi

if [[ ! -e $hostfile ]]; then
  printf "Error: File (hosts) does not exist in current directory.\nUsage: ./portscanner.sh (nameofhostfile).txt (nameofportfile).txt" && \
  exit 1
fi

if [[ ! -e $portfile ]]; then
  printf "Error: File (ports) does not exist in current directory.\nUsage: ./portscanner.sh (nameofhostfile).txt (nameofportfile).txt" && \
  exit 1
fi
```
* for both the host file and the port file, check that the input is in the correct format before continuing. If incorrect format, explain usage to the user and exit with error code 1.
  * <img width="557" height="85" alt="{9A3A28CE-F653-422E-8C4C-23E4784C1597}" src="https://github.com/user-attachments/assets/54cd6c11-756f-47e9-9701-5264e58aa64e" />
  * <img width="624" height="77" alt="{B9890944-04B6-4D6B-92AB-080518AB88C4}" src="https://github.com/user-attachments/assets/cfd0a39f-2aa1-4e6c-9053-ef51afc9a622" />
  * <img width="628" height="73" alt="{4D4F1259-8C15-4B25-AFB9-05BB8D9A4638}" src="https://github.com/user-attachments/assets/ef0d7fc6-8fb9-4f39-81d0-e78fc9564063" />
```
# run script
echo "host,port"
for host in $(cat $hostfile); do
  for port in $(cat $portfile); do
    timeout .1 bash -c "echo >/dev/tcp/$host/$port" 2>/dev/null &&
      echo "$host,$port"
  done
done
```
* for each host listed in the host file, try to TCP connect to each port listed in the port file with a timeout of .1. If there is an error, don't print to console and instea send to /dev/null (the abyss). If the TCP handshake is successful print the host and port to the console.
  * <img width="504" height="449" alt="{AC392516-E215-42F4-89E2-FA45B2E2ABE8}" src="https://github.com/user-attachments/assets/c84db9fc-4515-46bf-8603-2c96049fd86c" />
***
#### /dev/tcp/
* About /dev/tcp/
  * https://acc3ssp0int.com/2023/10/15/back-2-basics-dev-tcp/
  * https://medium.com/@stefanos.kalandaridis/bash-ing-your-network-f7069ab7c5f4
* So...what is it?
* used for TCP connections in bash
  * provides a way to interact directly with remote servers using TCP within a CLI 
* possible to open interactive connections
* not an actual directory
***
#### Nmap
* Default scan against 10.0.5.31 - check Wireshark
  * <img width="581" height="239" alt="{78EA6C04-A8E3-47C0-9B90-09958B1B7342}" src="https://github.com/user-attachments/assets/dd823412-8cfe-4206-8f92-ed36fcd1438d" />
  * <img width="685" height="202" alt="{2087632F-B066-4823-AA7E-54E9FBAA8AAF}" src="https://github.com/user-attachments/assets/caf55a5d-0e38-455e-8899-a0ba39c9fd50" />
  * Default Nmap scans begin by sending an ICMP echo, a SYN to 80 and 443, and an ICMP timestamp request
  * then, SYN scans 1000 popular ports
  * how does it behave on a specific port?
***
#### Nmap on a Single Port
* Nmap on TCP port 80
  * <img width="686" height="47" alt="{114CA368-73FA-480F-931A-FCCC1A803836}" src="https://github.com/user-attachments/assets/6742e00f-7874-4c29-b2a0-7a27c7024fd0" />
  * This is significantly less packets is there is a connection of only one port
  * It also seems to start on ACK and not SYN?
* I also tried to see the difference between nmap with sudo (more privileges, stealthier scans) and without sudo, but I could not see a difference
  * With sudo:
    * <img width="689" height="180" alt="{22EF4183-C607-4598-B91D-194E143C3AF2}" src="https://github.com/user-attachments/assets/e8f8aef0-9790-4069-801a-96426887096c" />
  * Without sudo:
    * <img width="689" height="184" alt="{4A408FA5-D315-4A7E-BF48-71340A3E0B98}" src="https://github.com/user-attachments/assets/70c95e69-5de5-444b-be24-2de0c4cd688c" />
***
#### Limiting Nmap's Host Discovery
* Nmap with `-Pn` flag
  * <img width="687" height="39" alt="{37484955-47B0-4078-A4DA-A5A331F74D46}" src="https://github.com/user-attachments/assets/89fa078f-593b-4317-9ea7-1ebfb1a2a8fc" />
  * only 3 packets?
  * `-Pn` tells Nmap to [skip ping test and simply scan every host provided](https://nmap.org/book/port-scanning-options.html)
  * therefore, only the TCP connection for our host is shown.
***
#### Windows IP and RDP Setup
* Turn on Windows host. No network device or IP, see [troubleshooting](#troubleshooting)
  * Once this was fixed, IP address was 10.0.17.49/24
* First interaction between Kali and Windows
  * Determine your Windows 10 IP address
    * <img width="393" height="96" alt="{F4787220-B046-4B3D-BE6F-FC4E4A00C7CF}" src="https://github.com/user-attachments/assets/93cc05a3-2cd0-4deb-ad90-95541a6caf47" />
  * Ping Windows 10 from Kali (it should fail)
    * <img width="559" height="120" alt="{C18AE749-7320-4CDF-8C6A-F20ACFFB9C0C}" src="https://github.com/user-attachments/assets/e2496c61-54a4-495d-a48f-d3f1ea8808c1" />
  * Ping Kali from Windows 10 (it should work)
    * <img width="350" height="61" alt="{2EBF6C0C-94F4-4682-9499-73960456A400}" src="https://github.com/user-attachments/assets/16420ad9-8f0a-45ed-8c58-9c562c489be8" />
  * Use nmap and ARP to discover Windows host (see [Nmap from Kali](#nmap-from-kali))
* Enable RDP on Windows
  * Settings > System > Remote Desktop > Toggle On > Confirm
* Install xfreerdp on kali
  * sudo apt install [freerdp3-dev](https://www.kali.org/tools/freerdp3/)
  * start a xfreerdp session on Windows
    * `xfreerdp3 v:/10.0.17.49 u:/champuser`
    * <img width="546" height="401" alt="{088CC613-4736-41E0-8CF5-A1DABDEC35C5}" src="https://github.com/user-attachments/assets/ad47dc54-0524-4b08-8fcf-fbe01ecb29a9" />
***
#### Nmap from Kali
* Wireshark on eth0 (not wg0) using a capture filter for your windows host ip address. Nmap against tcp/9999
  * <img width="682" height="307" alt="{70C520DD-DBBD-4813-947F-0FA925265502}" src="https://github.com/user-attachments/assets/a9450304-0c4f-4279-bc63-1a3ef93832ad" />
    * (flushed to clear ARP cache because I forgot to screenshot the first time)
* display your wireshark capture, there should be an ARP request (this is how the host was found, not ICMP!)
  * <img width="687" height="74" alt="{877DCBC4-FECC-49C7-B456-1F7E3D385F96}" src="https://github.com/user-attachments/assets/d6ab17eb-b787-44b3-bb7a-6adf1b296818" />
* POST-RDP ENABLE (port 3389):
  * `sudo nmap 10.0.17.49 -p 3389`
  * <img width="581" height="205" alt="{F323CC7E-3DCA-43FD-B4C6-FBAD6D99B231}" src="https://github.com/user-attachments/assets/4e462cba-231f-4d87-911e-dbf9b1653a4a" />
    * state is now open
***
#### Nmap Version Detection
* Add `-sV` flag
  * `sudo nmap 10.0.17.49 -p 3389 -sV`
  * [-sV](https://nmap.org/book/man-version-detection.html) is service and version detection
  * <img width="684" height="194" alt="{A3CDA550-33F9-4A5D-906D-8D4CA5841AED}" src="https://github.com/user-attachments/assets/a5ae7272-75cc-4809-ad03-110d63a4c6ff" />
* Replace `-sV` with `-A`
  * `sudo nmap 10.0.17.49 -p 3389 -A`
  * [-A](https://cyberkrafttraining.com/ultimate-nmap-cheat-sheet/?srsltid=AfmBOopNTEGQbnQbh4v8IezPIBpnTKtj-qNnt8XXE7KLVLadmKjaPQAn) is enable OS detection, version detection, script scanning, and trace route
  * <img width="680" height="442" alt="{C8B26149-1390-465B-91FD-35F6C07BBF94}" src="https://github.com/user-attachments/assets/7683a125-dc80-4137-9ab0-4ec5662852ca" />
    * read: "no OS matches for host"... not very accurate
***
#### Windows Open Ports
* target TCP ports 1-6000 to find out what is open
  * `sudo nmap 10.0.17.49 -p 1-6000`
  * <img width="582" height="198" alt="{665CFE41-DE2E-479C-975C-44CE4592A5C9}" src="https://github.com/user-attachments/assets/ea7d6d3a-868b-417f-befb-f983ed331bfa" />
* now let's open some more ports on Windows to retry the scan
  * Settings > Sharing Settings > Network and Sharing Center > Advanced sharing settings > Turn on network discovery + Turn on automatic setup of netowrk connected devices + Turn on file and printer sharing
* rescan ports 1-6000 and note 3 new exposed ports
  * `sudo nmap 10.0.17.49 -p 1-6000`
  * <img width="593" height="259" alt="{C1D572AC-9650-4687-9BE1-C5C555D91CD7}" src="https://github.com/user-attachments/assets/c37b9034-3006-46ce-a987-471d73406969" />
* run a version scan against only the ports exposed above
  * `sudo nmap 10.0.17.49 -sV -p 135,139,445,3389`
  * <img width="673" height="236" alt="{8DB084A0-CB52-449F-950E-B17CA4E7C001}" src="https://github.com/user-attachments/assets/51a83e4a-2d01-4841-b5f2-4c156f80cf2e" />
* increase the output by running OS detection, version detection, script scanning, and traceroute (aka `-A`)
  * `sudo nmap -A -p 135,139,445,3389`
  * <img width="683" height="434" alt="{F3575EFB-476D-4CF6-942A-CE72279619EF}" src="https://github.com/user-attachments/assets/5601369a-dd5a-4cd0-8d85-961bdcafb880" />
    * much more information!
***
#### Troubleshooting
* I had no major troubleshooting in this lab. I could not get Nmap with sudo to show different results than with sudo, but I did some research into this topic to understand more.
* Also, my Windows machine did not automatically have an IP when I started it, but this was an easy fix as there was no network adapter set so I added one within Proxmox and set it in the correct WAN.
***
#### Reflection
While I know that it is important, I find that parsing packets in Wireshark can be a bit boring when not speficially hunting for something. However, it was good insight into TCP as I did not know that it was used as a recon tool in this way.