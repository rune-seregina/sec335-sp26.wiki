Table of Contents:
* Intro
  * [Overview and Goals](#overview-and-goals)
* Technical Content
  * Part 1
    * [TCP Handshake](#tcp-handshake)
    * [Port Scanner Script](#port-scanner-script)
    * [/dev/tcp/](#devtcp)
    * [Nmap](#nmap)
      * [Nmap on a single port](#nmap-on-a-single-port)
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
#### Overview and Goals
Now that I have a list of hosts on my target network (10.0.5.0/24), I want to practice the basics of port scanning as part of my active recon to learn more about them. I practice these techniques on my Windows host (10.0.17.49) to learn what tools to use and what their outputs mean. I aim to utilize a variety of tools, including initiating TCP connections from the CLI/bash scripts using /dev/tcp/, and using nmap to gain information about specific ports.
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