Table of Contents:
* Intro
  * [Overview and Goals](#overview-and-goals)
* Technical Content
  * [DNS Enumeration Using Bash](#dns-enumeration-using-bash)
  * [DNS Reverse Lookup](#dns-reverse-lookup)
  * [Using Nmap](#using-nmap)
  * [Reverse Lookup with Nmap](#reverse-lookup-with-nmap)
  * [Zone Transfer](#zone-transfer)
* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### Overview and Goals
The goal of this lab is to learn how to use DNS Enumeration as a tool for penetration testing. DNS enumeration is the process of mapping an organization's network infrastructure by identifying it's DNS server(s) and querying them to identify domain names and subdomains within the network. In this lab, I will practice DNS enumeration on the 10.0.5.0/24 target network using Bash and Nmap.
***
#### DNS Enumeration
* [portscanner2.sh](https://github.com/rune-seregina/sec335-sp26/blob/main/mod3/portscanner2.sh)
  * I revised my [port scanner script](https://github.com/rune-seregina/sec335-sp26/blob/main/mod2/portscanner.sh) from module 2 to take a user input of a single network and single port instead of a host and port file.
```
ip=$1
port=$2

# error checking
if [[ ! $ip =~ ^[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}$ ]]; then
  printf "Please use the following syntax for network IP: 10.0.5" && \
  exit 1
fi

if [[ ! $port =~ ^[+-]?[0-9]+$ ]]; then
  printf "Please enter a number for the port." && \
  exit 1
fi
```
  * the error checking now uses regex to check that the (assumed /24) network address is in the format XX.XX.XX and that the port is a numerical number
  * the script part is the same. The usage is as follows:
    * <img width="337" height="100" alt="image" src="https://github.com/user-attachments/assets/6c430426-9907-4079-a159-36e29db5ef55" />

      * **Our target DNS server is located at 10.0.5.20/24**
***
#### DNS Reverse Lookup
* Next, I attempt a zone transfer using dig
  * Zone Transfer: the process of replicating a DNS zone's data (domain names, IP addresses)
  * dig (Linux): "Domain Information Groper", used to gather DNS information
  * <img width="485" height="149" alt="image" src="https://github.com/user-attachments/assets/446bfcf9-e615-4d8d-847f-462b4aa177f4" />

    * looks like 10.0.5.20 is a secured DNS server
  * let's pivot to a reverse nslookup bash script that queries our target network's DNS server. Here's what that nslookup command looks like:
  * <img width="477" height="86" alt="image" src="https://github.com/user-attachments/assets/77c91ab1-db39-46ec-9f20-b8c4979d5e8e" />

  * Syntax:
    * `nslookup [IP to look up] [Server IP]`
* [dns-resolver.sh](https://github.com/rune-seregina/sec335-sp26/blob/main/mod3/dns-resolver.sh)
```
ip=$1
server=$2

# error checking
if [[ ! $ip =~ ^[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}$ ]]; then
  printf "Please use the following syntax for network IP: 10.0.5" && \
  exit 1
fi

if [[ ! $server =~ ^[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}.[0-9]{1,3}$ ]]; then
  printf "Please enter a valid IP address for the DNS server." && \
  exit 1
fi
```
  * takes two user inputs, `$ip` and `$server`
  * uses regex to check that `$ip` is a valid /24 network address in the syntax XX.XX.XX and that `$server` is a valid IP address.
```
# run script
echo "dns resolution for $ip"
  for i in {1..254}; do
    host="$ip.$i"
    hostUp=$(nslookup $host $server | grep "=")

    if [[ -n $hostUp ]]; then
	echo $hostUp
    fi
  done
```
  * prints which network address the dns resolution is being performed for
  * iterates over host address .1 - .254 in the host network in a nslookup scan querying the server
  * saves successful results to `$hostUp` by grep-ing for an equal sign (successful attempts have "name = (hostname)"
  * if `$hostUp` isn't empty for a certain IP, print the line including the reverse address and the hostname to the console.
  * Output:
    * <img width="559" height="341" alt="image" src="https://github.com/user-attachments/assets/215ad43b-ecaa-4486-ba3f-d68297c4b876" />
***
#### Using Nmap
* Nmap can also be used to find a DNS server. Here's how I did it:
  * <img width="699" height="229" alt="image" src="https://github.com/user-attachments/assets/86d6b2d1-0be7-4e08-90f8-e16ba629f8b0" />

    * my specified target was the entire 10.0.5.0/24 network
    * `--open` only reports on "open" ports (skips error messaging)
    * `-Pn` skips the ping test and simply scan all target hosts
    * `-p 53` scans only port 53 on the target hosts (TCP port 53 by default)
  * In the case that there were multiple servers, it could be helpful to save the IP addresses of DNS servers to a file. Here's how I did that with some parsing:
  * <img width="810" height="61" alt="image" src="https://github.com/user-attachments/assets/cc5cf049-9cbe-46cc-b8af-b4cb96e78d4e" />

    * `grep` with the flag `-oG` means to **o**nly retrieve exact matches using re**g**ex. In this case I saved any addresses that matched the `10.0.5.*` pattern (`*` means wildcard/anything), but I could use a more general IP address regex if I had a different network. I save all of the grepped IP addresses to dns-servers2.txt.
      * <img width="256" height="74" alt="image" src="https://github.com/user-attachments/assets/03ad24b8-8f0d-4187-8f57-a08ec4d3f869" />
***
#### Reverse Lookup with Nmap
* Now that I found my DNS server using Nmap, I can also do reverse lookup using Nmap while specifying a DNS server.
* <img width="1275" height="319" alt="image" src="https://github.com/user-attachments/assets/67944381-5399-4631-abff-95247636dd2a" />

  * `-sL` lists targets (the entire 10.0.5.0/24 network in my case)
  * `--dns-servers` specifies the DNS server(s) to query
  * I use cut to separate the output into fields that had a space in between them, and display only the 5 and 6 fields (hostname and IP address)
  * I cut the first and last lines of the file using sed (random Nmap output/summary information)
  * I used grep to only get lines that started with a letter 
  * grep uses color by default which made my color ugly so I used `--color=never`
***
#### Zone Transfer
* In case the DNS server wasn't secured, this is how a zone transfer might look and how to parse it
* <img width="449" height="93" alt="image" src="https://github.com/user-attachments/assets/4afcb24f-296c-4b05-b595-da619c0e3cc0" />

  * `@8.8.8.8` is the DNS server to query (google's DNS server)
  * `+short` provides a short answer to the query
  * `NS` looks up authoritative name servers for the specified domain
  * `zonetransfer.me` is how we will perform the dnz zone transfer.
  * the output is the authoritative nameservers 
* <img width="593" height="54" alt="image" src="https://github.com/user-attachments/assets/fa31e717-2b67-42e7-876c-bb2c8bb86593" />
* <img width="606" height="71" alt="image" src="https://github.com/user-attachments/assets/6bc4144d-2d24-4e4b-b915-76eed2a47fdd" />

  * for both authoritative name servers, use query to request all information (axfr) from the servers and save/append to zt.txt 
* <img width="932" height="635" alt="image" src="https://github.com/user-attachments/assets/a16e475a-7823-4e8c-b983-1e19e4895bbc" />

  * this is just some fancy file parsing. the first grep matches any hostname starting with a letter or number (any number of occurrences) followed by a period and then 2+ occurrences of any letter. This output is piped to:
  * the next part matches any IP address by checking for a match of an integer 1-9 followed between 1-3 times and a dot (3 occurrences of this pattern in a row) plus another occurrence of a 103 digital integer (an IP address)
  * now that the hostnames and IP addresses are matched, awk is used to print the the first and fifth field on the line with a comma to separate
  * the next line ensures that only lines without a semicolon are printed (`-v` being invert match)
  * the last part trims (deltes) the space characters
#### Troubleshooting
I had no major troubleshooting during this lab, just some tweaking of my Regex/file parsing as I was doing it!
***
#### Reflection
I had a lot of fun in this lab as it was a lab where I got freedom to figure out how to get to an end product without specific instructions. I also learned a lot about how DNS enumeration is helpful for ethical hacking and the type of information it gives someone alongside some of the tools available.