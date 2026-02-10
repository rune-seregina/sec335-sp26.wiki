Table of Contents:
* Intro
  * [Overview and Goals](#overview-and-goals)
* Technical Content
  * [NSLookup](#nslookup)
  * [Creating Word Lists](#creating-word-lists)
  * [Mangling the Wordlists](#mangling-the-wordlists)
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