Table of Contents:
* Intro
  * [Overview and Goals](#overview-and-goals)
* Technical Content
  * [Dumping shadow and passwd](#dumping-shadow-and-passwd)
  * [unshadow](#unshadow)
  * [John the Ripper](#john-the-ripper)
  * [Reverse Engineering Salts](#reverse-engineering-salts)
  * [Hashcat](#hashcat)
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
  * `tail -n 3 /etc/shadow`
  * `tail -n 3 /etc/passwd`
  * <img width="802" height="190" alt="image" src="https://github.com/user-attachments/assets/d60fcd28-35c0-4bee-99d6-ef9dc53134a3" />
* In my own Kali box, I copied these two files and named them [etc_shadow.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week6/etc_shadow.txt) and [etc_passwd.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week6/etc_passwd.txt)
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
* I saved the combined files to a file called [unshadow.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week6/unshadow.txt)
  * `unshadow etc_passwd.txt etc_shadow.txt > unshadow.txt`
  * <img width="590" height="72" alt="image" src="https://github.com/user-attachments/assets/ce74da72-4dd5-457a-bcf3-79cad951bb04" />
  * <img width="621" height="116" alt="image" src="https://github.com/user-attachments/assets/39bc7c34-0ee0-4fab-a615-114dc3049a3b" />
***
#### John the Ripper
* [john](https://www.kali.org/tools/john/)- view man page by searching "john -h"
  * specify a wordlist using `--wordlist=`
  * there are other helpful commands but they get pretty complex.
  * specify the file of hashes
  * `john --wordlist="usr/share/wordlists/rockyou.txt" unshadow.txt`
  * <img width="624" height="71" alt="image" src="https://github.com/user-attachments/assets/4a700e47-d10d-4894-9780-85ca176163c5" />

    * This took 1.5-2 hours.
    * the "ETA" shows the time of day the password crack is approximately going to be finished at.
    * the cracked salted passwords pop up as they are cracked
  * <img width="625" height="83" alt="image" src="https://github.com/user-attachments/assets/1dfacf5e-ae31-46ad-bb5f-38b7632a563c" />
  * <img width="617" height="96" alt="image" src="https://github.com/user-attachments/assets/0dd4068a-2d87-4ba0-bad2-55c5b8d20607" />
  *<img width="626" height="59" alt="image" src="https://github.com/user-attachments/assets/2d6762c7-d909-469d-9a49-c6dd4a147cf6" />
***
#### Reverse Engineering Salts
* Now that I have obtained the passwords, I want to see if I can recreate the salted hashes by reverse engineering the results.
* From python3, I import a sha512 encryption algorithm and run it against Boromir's cracked password.
  * `python3 -c "from passlib.hash import sha512_crypt print(sha512_crypt.hash('(password),rounds=(rounds),salt='(salt)'))"
  * <img width="622" height="70" alt="image" src="https://github.com/user-attachments/assets/eb9d7659-7cba-406e-ae16-590bd57a4989" />

* I then compared this with my unshadow.txt file which contains the salted hash of boromir's password.
  * <img width="620" height="60" alt="image" src="https://github.com/user-attachments/assets/9cd3275e-96c2-4829-82db-e92f735a1f29" />

  * Upon inspection, it is the same!
***
#### Hashcat
* [Hashcat Wiki](https://hashcat.net/wiki/doku.php?id=hashcat)
* important flags
  * `-m` (hash type) - specify hash type from list on wiki
    * 1800 for sha512
    * <img width="336" height="26" alt="image" src="https://github.com/user-attachments/assets/51e3bd60-b962-4d4d-b2cf-ce80f9c8713f" />

  * `-a` (attack mode) - specify attack mode from list on wiki
    * 0 for straight
    * <img width="264" height="201" alt="image" src="https://github.com/user-attachments/assets/902077f9-a0b1-40e6-872f-472ee648110c" />

  * `-o` (outfile) - specify output file for cracked hashes
* Also specify unshadowed hashes to crack and wordlist
  * I saved the cracked hashes to a file called [cracked.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week6/cracked.txt)
  * <img width="619" height="235" alt="image" src="https://github.com/user-attachments/assets/fb2aed02-91cb-4596-a0c7-94927851fc57" />
* This took also pretty long, a bit over two hours.
  * <img width="356" height="49" alt="image" src="https://github.com/user-attachments/assets/9f96f76e-1e8f-4daf-8913-887f7eb9f0fc" />
* Here are the cracked hashes (listed at the end of the password contents)
  * <img width="624" height="116" alt="image" src="https://github.com/user-attachments/assets/f4e0a9d1-48a2-4fd8-b2a4-e76a6b8f5578" />
* I also made a spreadsheet with all the cracked passwords to keep track of them. I highlighted any that I knew had more privileged access.
  * <img width="623" height="195" alt="image" src="https://github.com/user-attachments/assets/1bf2aa24-e4ac-4587-ad72-30102e34ae85" />
***
#### Troubleshooting
No real troubleshooting here, just a lot of waiting for the password cracking tools. I did get hasty and tried the "checkpoint" option of hashcat, which I didn't realize would stop my instance, and could not recover the checkpoint as I immediately started a new instance but I only lost 10 or so minutes because of that. I also had trouble reading some of the documentation for the password cracking tools as they are quite verbose/complex but I am sure I'll get the hang of them.
***
#### Reflection
This felt like an intro lab into some more password cracking activities later on, but I could be wrong. Overall, it was not too difficult as password cracking is pretty hands off, and I'd like to learn more.
