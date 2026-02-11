Table of Contents:
* Intro
  * [Overview and Goals](#overview-and-goals)
* Technical Content
  * [NSLookup](#nslookup)
  * [Creating Word Lists](#creating-word-lists)
  * [Mangling the Wordlists](#mangling-the-wordlists)
  * [Finding Logins](#finding-logins)
  * [Cracking the http Passwords](#cracking-the-http-password)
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
* Then, I take out any words I don't believe give me any insight into passwords (words such as "The"). I use nano for this. These full lists of cewl-ed words can be found here:
  * [bilbo.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/bilbo/bilbo.txt)
  * [frodo.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/frodo/frodo.txt)
  * [pippin.txt](https://github.com/rune-seregina/sec335-sp26/tree/main/week5passwords/pippin/pippin.txt)
  * [samwise](https://github.com/rune-seregina/sec335-sp26/tree/main/week5passwords/samwise/samwise.txt)
* However, there are still many words in these lists that probably don't lead me any closer to their credentials (words like "Height" or words that came from scraping the page itself like "Bios". I condensed my lists further and named these lists of relevant words "(name)_trimmed.txt". I aimed to only have between 1-30 relevant words for each user.
  * <img width="446" height="175" alt="image" src="https://github.com/user-attachments/assets/963a414c-b50f-4539-b866-9a3e88e96862" />
* The final trimmed word lists are accessible here:
  * [bilbo_trimmed.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/bilbo/bilbo_trimmed.txt)
  * [frodo_trimmed.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/frodo/frodo_trimmed.txt)
  * [pippin_trimmed.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/pippin/pippin_trimmed.txt)
  * [samwise_trimmed.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/samwise/samwise_trimmed.txt)
***
#### Mangling the Wordlists
* [rsmangler](https://www.kali.org/tools/rsmangler/) - takes a wordlist and performs various manipulations such as adding leet speak, numbers, mixed case, special characters, etc.
> [!IMPORTANT]
Flags in rsmangler specifically turn OFF options, as options are on as default. Some of my screenshots may reflect my incorrect assumption that I was creating accurate wordlists of what I was trying to achieve, but all of my GitHub files under week 5 are updated.
* <img width="715" height="48" alt="image" src="https://github.com/user-attachments/assets/7f64f3e0-9adf-4245-9b6c-49c6344cb629" />
* An example process I used for mangling my files is as followed:
  * `cp bilbo_trimmed.txt bilbo_trimmed1.txt`
  * `nano bilbo_trimmed1.txt` and only leave the first 3-6 words depending on total wordlist length
  * `cp bilbo_trimmed.txt bilbo_trimmed2.txt`
  * `nano bilbo_trimmed2.txt` and only leave the next 3-6 words
  * repeat until all words in the trimmed file are in one of the smaller trimmed files.
> [!IMPORTANT]
> Leave an empty line after each _trimmed file for rsmangler to work.
* This is the command I used to mangle each numbered trimmed file.
  * `rsmangler --file bilbo_trimmed1.txt -m 9 -x 12 -r -s -e -i -a --output bilbo_mangled1.txt`
  * Remember, since flags turn off rsmangler options, this command mangles my passwords with the following options enabled
    * minimum word length of 9
    * maximum word length of 12
    * permutate words (change order of)
    * double words
    * leet and full leet words
    * capitalize he word
    * uppercase the word
    * lowercase the word
    * add common punctuation to the end of the word
    * add all years from 1990 to current year at start and end
    * add 01-09 to beginning and end of word, add 1-123 to beginning and end of word
> [!NOTE]
> If you get a warning about long mangling time, it's best to cancel the mangle and shorten the list. Sometimes the warning would pop up and the mangle would work in a few seconds as normal, but sometimes would go for an incredibly long time and I had to exit the terminal window to quit the process.
* Here's an example file length after mangling.
  * <img width="405" height="156" alt="{80B35DE9-6FE7-44AF-8894-67FA7C955EEE}" src="https://github.com/user-attachments/assets/f0ef95e7-4d68-4304-abf4-1b74264151c2" />
* I made sure to be THOROUGH in this step because I did not want to go back in previous steps to re-find words on the bios page, and then cross-reference them with things I tried. THAT BEING SAID. I got hints for **Frodo's http password** and **bilbo's ssh password** which have their own files I will talk about later on. I did not go back and change my general mangled files, so the newly made files with hints I created are instead called [frodo_b_mangled.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/frodo/frodo_b_mangled.txt) and [bilbo_f_mangled.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/bilbo/bilbo_f_mangled.txt).
* I also did screw up my rsmangler command by using the flags of mangles I wanted to use instead of those I wanted to turn off, so be warned that SOME files may include incomplete mangles but my main mangle files listed below should be fixed, complete lists. Also note that since I retroactively fixed these files, some password cracking screenshots may be inaccurate as to which files the correct passwords are found in.
* All mangled files:
  * Bilbo
    * [bilbo_mangled1.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/bilbo/bilbo_mangled1.txt)
    * [bilbo_mangled2.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/bilbo/bilbo_mangled2.txt)
  * Frodo
    * [frodo_mangled1.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/frodo/frodo_mangled1.txt)
    * [frodo_mangled2.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/frodo/frodo_mangled2.txt)
    * [frodo_mangled3.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/frodo/frodo_mangled3.txt)
    * [frodo_mangled4.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/frodo/frodo_mangled4.txt)
  * Pippin
    * [pippin_mangled1.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/pippin/pippin_mangled1.txt)
    * [pippin_mangled2.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/pippin/pippin_mangled2.txt)
    * [pippin_mangled3.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/pippin/pippin_mangled3.txt)
    * [pippin_mangled4.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/pippin/pippin_mangled4.txt)
    * [pippin_mangled5.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/pippin/pippin_mangled5.txt)
  * Samwise
    * [samwise_mangled1.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/samwise/samwise_mangled1.txt)
    * [samwise_mangled2.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/samwise/samwise_mangled2.txt)
    * [samwise_mangled3.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/samwise/samwise_mangled3.txt)
    * [samwise_mangled4.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/samwise/samwise_mangled4.txt)
    * [samwise_mangled5.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/samwise/samwise_mangled5.txt)
***
#### Finding Logins
* Which services are open on 10.0.5.21? I scanned for open tcp ports between 1-60000 with service version detection enabled.
  * `sudo nmap 10.0.5.21 -p 1-60000 -Pn -sV --open`
  * <img width="772" height="231" alt="{57F9D07D-C5E9-4949-99EE-41FA3B9D6A60}" src="https://github.com/user-attachments/assets/e0a2374a-b654-4038-bd10-e65c6ef4b481" />
  * Open services:
    * 22/tcp (ssh)
    * 80/tcp (http)
* [dirb](https://www.kali.org/tools/dirb/) is a web content scanner tool that looks for existing and hidden directories. I run this against my web server to find any suspicious directories. I turned off recursion.
  * <img width="363" height="417" alt="{07EA9CEF-2232-4749-9471-D9458E8B2382}" src="https://github.com/user-attachments/assets/b7b3dfb7-0817-421b-a8b8-609f01bb53c0" />
* http://10.0.5.21/admin ?! Sign me up let's get in
  * <img width="621" height="358" alt="{3EDB6562-A9A0-4AEE-B81E-227FCBD93121}" src="https://github.com/user-attachments/assets/66a8ad7c-ec8b-4e10-897d-e12c5c60efb3" />
  * As expected, this directory is password protected using http-post
* Now we have 2 different logins to try to crack for each user, their ssh login and http-post login. For the sake of the activity, http admin usernames are first names/nicknames and ssh logins is first.last name (no nicknames).
***
#### Cracking the http Passwords
* I started with Bilbo because I had the shortest list of relevant words.
* I used the password cracking tool [hydra](https://www.kali.org/tools/hydra/), which I had some experience using to crack an ssh password in [Exploiting Cupcake](https://github.com/rune-seregina/sec335-sp26/wiki/Mod-4-%E2%80%90-Exploiting-Cupcake#building-a-password-list).
  * `sudo hydra -l bilbo -P bilbo_mangled1.txt -t 4 http-post://10.0.5.21/admin`
    * <img width="623" height="176" alt="{44F1AFE6-7997-4D7B-88A3-9C521CD1C049}" src="https://github.com/user-attachments/assets/7fd28e81-e83e-41ce-8720-7dd9f7a6a1fa" />
    * No valid passwords :( let's try the rest of our mangles
    * <img width="590" height="187" alt="{4A6A9622-4DDD-433E-9061-382A317A2605}" src="https://github.com/user-attachments/assets/94b603fb-7f90-4e86-a878-6880f35121ea" />
* Hydra returns a valid password! Now I go to the website and try these credentials to verify that it worked.
  * <img width="594" height="327" alt="{0B919529-43DA-4D3D-8A27-9C611FE42215}" src="https://github.com/user-attachments/assets/38b6f456-5496-4141-80e0-b2ad4f59aa2a" />
* I used this same process to brute force Pippin and Samewise's password successfully.
  * Pippin:
    * <img width="596" height="202" alt="{3B208CEE-3681-4988-BEB4-ECB1B0476E7B}" src="https://github.com/user-attachments/assets/5b4e0d7d-9322-4c45-81d6-6caafbfa46b4" />
    * <img width="538" height="239" alt="{1A96970A-0758-456E-AE8D-982AFB5D832E}" src="https://github.com/user-attachments/assets/40abeb51-58a3-4794-9766-79112d46a067" />
  * Samwise:
    * <img width="588" height="159" alt="{E5839E00-FD74-403A-BAE6-9981F02E65E9}" src="https://github.com/user-attachments/assets/50f4bffd-8dd7-4a06-a745-d5e6d83d920e" />
    * <img width="593" height="308" alt="{BD629C74-EE48-462D-B574-99F65A97998D}" src="https://github.com/user-attachments/assets/5cd87023-69d8-46e4-a92b-08717d3e3d79" />
* I had a bit more trouble with Frodo, as testing all of my mangled files did not return a valid password. What this meant for me is that I deleted the word off my cewl'ed list that included Frodo's password proper noun. I got a hint from the professor that the password proper noun started with a B, so I made a new trimmed file named [frodo_b.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/frodo/frodo_b.txt). Since there were too many "b" words that I could not mangle them all on one file, I split this list into [frodo_b2.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/frodo/frodo_b2.txt). I then mangled these two files to create [frodo_b_mangled.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/frodo/frodo_b_mangled.txt) and [frodo_b2_mangled.txt](https://github.com/rune-seregina/sec335-sp26/blob/main/week5passwords/frodo/frodo_b2_mangled.txt).
  * <img width="595" height="201" alt="{AC98BCAB-5135-4F49-A667-4EBAC3B0991B}" src="https://github.com/user-attachments/assets/5700d4ed-01d8-49a6-8fa7-7fecd3eb88d6" />
  * <img width="540" height="290" alt="{90C2C123-EDF2-4C15-B80C-EC34EC5F0A98}" src="https://github.com/user-attachments/assets/1182c179-3d47-4671-bda7-0582b1841159" />