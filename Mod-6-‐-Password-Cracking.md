Table of Contents:
* Intro
  * [Overview and Goals](#overview-and-goals)
* Technical Content
  * [Dumping shadow and passwd](#dumping-shadow-and-passwd)
  * [unshadow](#unshadow)
  * [John the Ripper](#john-the-ripper)
* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### Overview and Goals
After exhausting password-guessing tricks, I aim to derive more user passwords from hashes after gaining initial access to the system. 
***
#### Dumping shadow and passwd
* I tested the ssh logins of my four users (frodo, bilbo, peregrin, samwise) to see if any had wheel/sudo privileges.
* peregrin.took ended up being able to escalate to root using `sudo su`
  * <img width="618" height="183" alt="image" src="https://github.com/user-attachments/assets/ae00bc79-98ed-4460-b80b-30c6a64c40da" />
* As root, I was able to view the contents of /etc/shadow and /etc/passwd
  * <img width="802" height="190" alt="image" src="https://github.com/user-attachments/assets/d60fcd28-35c0-4bee-99d6-ef9dc53134a3" />
* In my own Kali box, I copied these two files and named them etc_shadow.txt and etc_passwd.txt
* I researched the contents of /etc/shadow to understand the contents of /etc/shadow and which hashing algorithm is being used on the server.
  * <img width="802" height="36" alt="image" src="https://github.com/user-attachments/assets/f80abf99-36f0-4487-84d3-0cf3bc84a02c" />

  * `$6$rounds$salt$hashed` is the general format being used by the contents of [/etc/shadow](https://man7.org/linux/man-pages/man5/shadow.5.html#:~:text=shadow%20is%20a%20file%20which,log%20in%20to%20the%20system).
  * By looking at galadriel's shadow file line, I gained some information about their password hash.
  * `$6$` is the first field after the username, which tells me which hashing algorithm was used. For example, $1$ would be MD5 and $5$ would be SHA-256. In this file, the hashing algorithm says $6$, which means SHA-512 was used.
  * 1000 rounds were used
  * `poPWvLT/CfA/sxS/` is the salt
  * `lHbu1oMqRV2aM18fkFPbJw25U2.POqhonSmaUpbzPIPVKl2IxS86Qq8q9v3fYu5Y6qlWwbmqekbL3g1vtPmlQ` is the salted hash
***
#### unshadow
* Utility for combining the passwd and shadow files (to pass onto John the Ripper)
* Syntax: [unshadow password-file shadow-file](https://manpages.ubuntu.com/manpages/noble/man8/unshadow.8.html)
* I saved the combined files to a file called unshadow.txt
  * <img width="590" height="72" alt="image" src="https://github.com/user-attachments/assets/ce74da72-4dd5-457a-bcf3-79cad951bb04" />
  * <img width="621" height="116" alt="image" src="https://github.com/user-attachments/assets/39bc7c34-0ee0-4fab-a615-114dc3049a3b" />
***
#### John the Ripper
* [john](https://www.kali.org/tools/john/)- view man page by searching "john -h"
  * specify a wordlist using `--wordlist=`