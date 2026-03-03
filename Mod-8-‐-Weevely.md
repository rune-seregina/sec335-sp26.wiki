Table of Contents:
* Intro
  * [Overview and Goals](#overview-and-goals)
* Technical Content
  * [Wireshark Capture of Traditional Webshell](#wireshark-capture-of-traditional-webshell)
  * [Fixing Weevely](#fixing-weevely)
* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### Overview and Goals
Webshells used during [Exploiting Pippin](https://github.com/rune-seregina/sec335-sp26/wiki/Mod-7-%E2%80%90-Exploiting-Pippin) are effective but not stealthy, because basic Intrusion Detection or Prevention Systems will easily detect them. Tools like Weevely give a more stealthy approach.
***
#### Wireshark Capture of Traditional Webshell
* <img width="611" height="492" alt="image" src="https://github.com/user-attachments/assets/1b380d20-0c18-4eba-b07b-834c7a61ddf5" />

  * The TCP stream shows plaintext commands and outputs
***
#### Fixing Weevely
* Guide: https://medium.com/@hackmyth24/fixing-weevely-on-kali-linux-python-3-13-complete-guide-d3c76ddd476d
```
sudo mkdir /opt/weevely
sudo chown champuser:champuser /opt/weevely
cp -r /usr/share/weevely /opt/weevely/weevely-src
cd /opt/weevely
python3 -m venv .venv
source .venv/bin/activate
pip install mako pyyaml PySocks python-dateutil telnetlib3 setuptools prettytable
echo "import telnetlib3 as telnetlib" > .venv/lib/python3.13/site-packages/telnetlib.py