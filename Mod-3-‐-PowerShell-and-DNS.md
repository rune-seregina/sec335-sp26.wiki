Table of Contents:
* Intro
  * [Overview and Goals](#overview-and-goals)
* Technical Content
  * [DNS Resolver Script](#dns-resolver-script)
* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### Overview and Goals
While my [DNS Enumeration](https://github.com/rune-seregina/sec335-sp26/wiki/Mod-3-%E2%80%90-DNS-Enumeration) page focused on tools within Linux for DNS resolution, I wanted to see how I could achieve a similar result using PowerShell scripting instead of bash.
***
#### DNS Resolver Script
* First, what's the PowerShell cmdlet for resolving DNS with a specific DNS server?
  * <img width="898" height="103" alt="image" src="https://github.com/user-attachments/assets/362a770a-3967-4dcc-bb5c-77c05dcb60a1" />

    * `Resolve-DnsName` is the cmdlet
    * `-DnsOnly` resolves query only using DNS potocol
    * `192.16.3.100` is the DNS name to resolve
    * `-Server 192.168.4.4` sets the server to the specified IP
    * `-ErrorAction Ignore` runs the command without displaying errors
* [dns-resolver.ps1](https://github.com/rune-seregina/sec335-sp26/blob/main/mod3/dns-resolver.ps1)
```
﻿param ($IP, $server)
```
  * sets 2 user parameters: IP range (/24 prefix) to check and server
```
for ($i = 1; $i -le 254; $i++) {
    $HostAddress = "$IP.$i"
    $HostUp = Resolve-DnsName -Name $HostAddress -Server $server -ErrorAction SilentlyContinue
```
  * iterates through numbers 1 and 254 and uses the Resolve-DnsName cmdlet to test each host address with the specified /24 prefix. Saves each result to `$HostUp`
```
foreach ($h in $HostUp) {
        if ($h.NameHost) {
        Write-Host "$HostAddress $($h.NameHost)"
        }
    }
}
```
  * for each result in hostname, check if there is a property `NameHost`. If there is a hostname saved in this property, print the content of the property and the hostname it belongs to.
  * Output:
    * <img width="658" height="449" alt="image" src="https://github.com/user-attachments/assets/ee0a031f-fa79-4467-ae4b-a9e9faba141b" />
***
#### Troubleshooting
Had some issues remembering how to set files to be able to execute in PowerShell. Solved by launching PowerShell as administrator and setting the execution policy to remote signed.
***
#### Reflection
Wow, I forgot how difficult PowerShell is to learn. I referenced my SYS320 tech journal a lot to get even this small script done.
