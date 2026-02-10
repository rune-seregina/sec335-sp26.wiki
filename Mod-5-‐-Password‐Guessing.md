Table of Contents:
* Intro
  * [Overview and Goals](#overview-and-goals)
* Technical Content
  * [NSLookup](#nslookup)
  * [Creating Word Lists](#creating-word-lists)
* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### Overview and Goals
This week, I am expanding on last week's lab by continuing an informed guessing attack against another target. My target is located at 10.0.5.21. I want to acquire easy to guess usernames and passwords as a first step in my exploitation stage. This will be entirely made up of brute-force attempts, which will be processor intensive and take a very long time while also not guaranteed to yield results.

<br></br>
**Scenario** <br></br>
* **10.0.5.21** has a listing of **bios** that can in turn be used in information gathering.  If successful, I  can gain access to hidden resources and possibly a login or two.
***
#### Nslookup
* Who is our target?
  * Located at 10.0.5.21
* `nslookup 10.0.5.21 10.0.5.22`
  * <img width="551" height="84" alt="image" src="https://github.com/user-attachments/assets/54fe1baa-d0c1-4bca-a75e-98d826b08b57" />
  * bios.shire.org
* Here is the layout of the website
  * <img width="874" height="633" alt="image" src="https://github.com/user-attachments/assets/bb5538c5-339d-4bae-81ca-cba865f6ff0c" />
* It includes bios of four different staff members.
  * This is some juicy juicy info for password guessing
***
#### Creating Word Lists
* [cewl](https://www.kali.org/tools/cewl/) is a custom word list generator.
  * It "crawls" a website and creates lists of words. Users can specify a depth to generate lists.
* I will use cewl to create four separate word lists for the four users I am looking to gain credentials for under http://10.0.5.21/bios.
  * `cewl http://10.0.5.21/bios/frodo -w frodo.txt -d 2`
  * `cewl http://10.0.5.21/bios/pippin -w pippin.txt -d 2`
  * `cewl http://10.0.5.21/bios/bilbo -w bilbo.txt -d 2`
* From these wordlists, I want to keep only proper nouns (names of family or friends, places they grew up, etc.)
  * `cat frodo.txt | grep -oP '^[A-Z][a-z]*$' > frodo.txt`
    * <img width="635" height="570" alt="image" src="https://github.com/user-attachments/assets/4cfa9a63-34bf-4b19-b233-81690448bd23" />
* Then, I take out any words I don't believe give me any insight into passwords (words such as "The"). I use nano for this and then save my compiled list of words to "(name)_trimmed.txt". I don't want too many words for each character, so I aimed to only save between 10-30 words.
  * <img width="446" height="175" alt="image" src="https://github.com/user-attachments/assets/963a414c-b50f-4539-b866-9a3e88e96862" />