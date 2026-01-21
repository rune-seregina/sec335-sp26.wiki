Table of Contents:
* Intro
  * [Quick Kali + Git Connection Guide](#quick-kali--git-connection-guide)
  * [Overview and Goals](#overview-and-goals)
* Technical Content
  * [Ping](#ping)
  * [Fping](#fping)
  * [Nmap](#nmap)
* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### Quick Kali + Git Connection Guide
* `sudo su`
* `ssh-keygen -t ed25519 -C "your.email@gmail.com"`
  * can use rsa
  * enter a passphrase for the key (required by GitHub)
* `eval "$(ssh-agent -s)"`
* `ssh-add /root/.ssh/id_ed25519`
* `cat /root/.ssh/id_ed25519.pub`
  * copy this output to GitHub: Settings > SSH and GPG keys > New SSH key > Authentication key
* `ssh -T git@github.com`
  * (should see "You've successfully authenticated, but...")
* `apt-get install git`
* `git clone (SSH URL found on main page)`
  * (looks like git@github.com:rune-seregina/sec335...)
* `ls`
* `cd (newdirectory`
* echo "hello." > firstfile.txt
* `git config --global user.email "your.email@gmail.com"`
* `git config --global user.email "name"`
* `git commit -m "message`
* `git add .`
* `git push`
*** 
#### Overview and Goals
I am enumerating hosts in a target network (10.0.5.0/24) with beginning techniques and then upgrading to tools. <br></br>
Tools to use:
* ping
* bash script for sweep ping/scans
* fping
* nmap
* wireshark
***
#### Ping
* test an ICMP ping via WireShark capture 
  * <img width="815" height="42" alt="image" src="https://github.com/user-attachments/assets/066b5d22-20d4-45f4-9f38-df58e0dc231b" />
* write a bash script that sweep pings IPs in the range 10.0.5.2 - 10.0.5.50 and save "up" hosts to sweep.txt
* [sweep.bash](https://github.com/rune-seregina/sec335-sp26/blob/main/mod2/sweep.bash)
```
for i in {2..50}
do
ping -c 1 "10.0.5.$i" | grep -o  "64 bytes from 10.0.5.$i" | \
grep -o -E "[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}" >> sweep.txt 
done
```
* This script iterates over the numbers 1-50 by pinging them attached to a network ID (10.0.5.). It returns only results that include the text "64 bytes from" (successful pings) and then extracts the IP out of that text using regex. Successful IP address pings are then appended to sweep.txt
* <img width="260" height="247" alt="image" src="https://github.com/user-attachments/assets/b900205f-7db3-4322-a235-d864533a04b2" />
***
#### Fping
* do a sweep ping with fping
* [Fping man page](https://fping.org/fping.8.html)
* <img width="540" height="45" alt="image" src="https://github.com/user-attachments/assets/15ddca9a-63c2-46a3-ad03-b978b58662d8" />
  * `-a` means show systems that are alive
  * `-q` means quiet (no results/error messages)
  * `-g` generate target list
* append to sweep2.txt
  * <img width="262" height="237" alt="image" src="https://github.com/user-attachments/assets/c5f9e95d-9811-47df-9304-0b77fb4efbd8" />
***
#### Nmap
* [Nmap man page](https://nmap.org/book/man-host-discovery.html)
* `sudo nmap -n -vv -sn 10.0.5.21`
  * `-n` means no DNS resolution
  * `-vv` means double verbosity, increases amount of info provided in output
  * `-sn` means no port scan, only for host discovery
* script for scanning 10.0.5.2-10.0.5.50:
  * [nmapsweep.bash](https://github.com/rune-seregina/sec335-sp26/blob/main/mod2/nmapsweep.bash)
```
for i in {2..50}
do
hostUp=$(nmap -n -vv -sn "10.0.5.$i" | grep  "Host is up")
if [[ -n $hostUp ]]; then
  echo "10.0.5.$i" >> sweep3.txt
fi
done
```
* this script iterates over numbers 2 through 50 and runs an nmap scan on them after attaching them to the network ID 10.0.5
* it saves the successful network scans to variable `$hostUp` by using grep to see if the text "Host is up" is in each network scan
* if `$hostUp` is not empty, appends the IP address to sweep3.txt
  * <img width="279" height="284" alt="image" src="https://github.com/user-attachments/assets/656338a3-e130-4f42-9580-d1e1324a8554" />
***
#### Troubleshooting
* nmap scanner - how to print just IPs?
  * This was not as easy as the pings because the IP address was not visible as the same line as the success message I was grep-ing. I had to use a combination of methods by saving the success message to a variable and then checking that the variable was or wasn't empty every time to then save the IP address to my file.
***
#### Reflection
This lab was fun and had a mix of very easy and some more complicated challenges that required scripting. I appreciated being able to apply what I learned in SYS-320 to another hands-on class.