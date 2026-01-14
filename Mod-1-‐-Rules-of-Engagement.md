### Rules of Engagement
#### For this assignment, you will need to review NASA's Standard Operating Procedure (SOP) for:
* [Nasa-Pentest-sop.pdf](https://champlain.instructure.com/courses/2616664/files/382816037?wrap=1)
 
**Question 1** <br></br>
**Review section 1.5.2 (a-i) Conducting the Pen Test.** <br></br>
**What is the focus and intent of these steps?  What seems to be the priorities?**
*** 
<br></br>
 	Section 1.5.2 of the NASA Pentest Scope outlines the tasks of informing the Pen Testing target of all specific objectives, the individuals involved, the testing schedule, the analysis of findings, and all other relevant information necessary for the target to be aware of before the breach begins and for reporting findings after the penetration test. This section aims to guide how to inform, discuss, and review all details regarding the penetration test, ensuring the recipient feels prepared and informed about all aspects of the procedure. The recommended steps are to include an introductory briefing, a technical and administrative meeting, an executive in-briefing, a review of IT security policies and procedures, documentation and analysis of the IT security tool site inspection, and an exit briefing. The priorities in this section include providing logistics, ensuring face-to-face meetings, specifying staff and tools involved, addressing issues and concerns, and reporting back analysis and recommendations. The overall goal is to set a specific scope, including who is allowed access to the systems, which systems they are allowed access to, the timeline for the test, and the objectives for the test. This ensures clear communication and coordination between the pentesters and the company undergoing the assessment. 


<br></br>

**Question 2:** <br></br>
**Review Appendix A. - Penetration Test Plan** <br></br>
**How does this Plan relate to the Attack Methodology we covered in class? How does it correspond to the Course Syllabus?** 
*** 
<br></br>
 	Appendix A of the NASA Pentest Scope is a Penetration Test Plan consisting of three sections, namely Planning and Enumeration, Vulnerability Analysis, and Penetration Testing, each with its own subsections. This is comparable, but more condensed, to the Attack Methodology covered in class, which consists of the sections Reconnaissance, Scanning, Exploitation, Post-Exploitation & Maintaining Access, and Reporting. The Planning and Enumeration section of NASA’s methodology covers identifying the scope, boundaries, and rules of engagement of the penetration test, which is not covered in our class’s Attack Methodology explicitly, as we set a general class scope instead of a scope for each week’s exercise, whereas a pentester would need to evaluate these things depending on each specific pentesting case. NASA’s Vulnerability Analysis section is similar to the Reconnaissance and Scanning sections of our classes’ Attack Methodology. NASA’s Penetration section covers material similar to the Exploitation, Post-Exploitation, and Reporting sections of our classes’ Attack Methodology. NASA’s Appendix A also corresponds to the Learning Objectives portion of our class syllabus, which emphasizes that a pentester’s job is to determine security vulnerabilities and document those vulnerabilities under a determined process.


<br></br>

**Question 3**<br></br>
**Review Appendix B. Rules to be Followed**<br></br>
**Identify 2 rules that may limit the testers from fully identifying all potential vulnerabilities. Briefly explain why NASA requires these limitations.**
***
<br></br>

*All network scanning procedures will be accomplished within the specified time mutually agreed upon by [Third party], the [functional representative), and NASA management.*
<br></br>

This rule specifies that all penetration testing must be performed in a specific, mutually agreed-upon time frame. This rule may limit testers from fully identifying potential vulnerabilities because some vulnerabilities may be complex, and some tools take time to scan/brute force/ etc. Pentesters may have to adhere to a specific timeframe under NASA’s limitations due to budget/resource restraints and to prevent outages during business hours.

*A full network scan will not be performed. A targeted network scan will be completed and limited to the subnets and targeted hosts, so as to control and further minimize load on the network infrastructure. Configurations of the boundary/edged routers at the points of interface of these systems with the rest of the NASA network will be checked, however. [Third party) will refrain fi·om any denial-of-service attempts.*
<br></br>

	This rule prevents full network scans and DoS attempts in order to protect the network infrastructure. This rule may limit testers because they are not able to scan and gain information on the wider network, and only on the target subnet/hosts. This rule is in place to protect the A in CIA, which is availability, ensuring that the network stays up and running for those who need to access it.

**Question 4: Optional**<br></br>
**What is War Dialing?**
***
<br></br>
War dialing describes a technique where a hacker or pentester uses an automated tool to scan a list of telephone numbers by dialing every number in a certain range (eg, area code) in order to find numbers connected to modems, computers, servers, fax machines, etc.