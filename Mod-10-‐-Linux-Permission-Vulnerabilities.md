Table of Contents:
* Intro
  * [Overview and Goals](#overview-and-goals)
  * [Resources](#resources)
* Technical Content
  * [Print Effective Username](#print-effective-username)
  * [Searching for SUID Programs](#searching-for-suid-programs)
  * [Hidden SUID Program](#hidden-suid-programs)
  * [User Created File under /etc](#user-created-file-under-etc)
  * [Hidden World Writable File](#hidden-world-writable-file)
* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### Overview and Goals
I want to gain some familiarity with "C" programs/SUID programs.
***
#### Resources
* https://stackoverflow.com/questions/8953424/how-to-get-the-username-in-c-c-in-linux
* https://docs.oracle.com/cd/E19683-01/816-4883/6mb2joatb/index.html
***
#### Print Effective Username
* This script will print of the effective username of the running process, and not the user to invoked the process. The owner of the file will be printed if the SUID bit is set.
  * [effective_user.c](https://github.com/rune-seregina/sec335-sp26/blob/main/week10/effective_user.c)
* Executing the file as normal user and sudo user:
  * <img width="438" height="151" alt="{A49EAF91-22A2-46FE-AEB8-0822FB070D2A}" src="https://github.com/user-attachments/assets/4916deec-8a66-4037-980d-edde53ebae83" />
  * Current permissions: -rwxr-xr-x aka 755
  * <img width="460" height="56" alt="{036B791D-C82A-46E6-BFFD-485E3E1AF425}" src="https://github.com/user-attachments/assets/0fc9d733-7eb0-4307-a6d0-63634b4dd6ad" />
* The /usr/bin/passwd program has the suid bit set which means that the program runs with the owner's permissions (root). 
  *  change ownership of `effective_user` too root
    * `chown root:root effective_user`
    * `sudo chmod u+s effective_user`
      * <img width="563" height="325" alt="{FE8B7446-4808-49D7-BEED-402161B98230}" src="https://github.com/user-attachments/assets/e810c843-e75c-4279-af72-d44cc851f083" />
***
#### Searching for SUID Programs
* `find / -type f -perm -4000 2>/dev/null`
  * find in any directory (/)
  * type is a file
  * perm - file's permission bits are exactly as followed
  * 4000 - the octet permissions to match
  * 2>/dev/null - direct errors to nothing (don't print)
* <img width="416" height="587" alt="{4283D0BA-22D3-4F08-ACD1-429E7B929C05}" src="https://github.com/user-attachments/assets/b74e0905-5d39-4715-86f3-a77b0d41918d" />
***
#### User created file under /etc
* What if a user created a writable file under /etc?
  * `sudo nano /etc/test.txt`
  * `sudo chmod o+w /etc/test.txt`
* finding the file
  * `find /etc/ -type f -writable 2>/dev/null`
    * <img width="350" height="59" alt="{CD5711FB-35B4-4243-86EF-E8B8F1395839}" src="https://github.com/user-attachments/assets/6fb5284c-078c-45de-9bfc-68b74dfd3e8f" />
***
#### Hidden SUID Program
* I got information that a SUID program was 
* Same command as before, add ls to view more info
  * `find / -type f -perm -4000 -ls 2>/dev/null`
  * <img width="961" height="423" alt="image" src="https://github.com/user-attachments/assets/a163fa23-493c-422b-8115-50de3cbad3ca" />
***
#### Hidden World Writable File
* A world writable file has also been hidden on rocky.
  * /sys and /proc directories give a lot of false positives
  * `find / -type f -writable 2>/dev/null | grep -v sys | grep -v proc | more`
  * <img width="916" height="99" alt="image" src="https://github.com/user-attachments/assets/e1cebf25-0498-4eb2-b449-330688be3b46" />
    * finds in all directories, file type is file
    * looks for writable files
    * doesn't print errors
    * prevents reverse/non-matches of sys and proc
    * more to be able to scroll
  * solitaire?
***
#### Troubleshooting
No real troubleshooting, just research!
***
#### Reflection
I had fun, but don't feel like the lab taught me enough about what suid programd actually are and how to use them for ethical hacking.