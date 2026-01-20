Table of Contents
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
#### Troubleshooting
* nmap scanner - how to print just IPs?