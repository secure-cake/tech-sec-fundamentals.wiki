What could be more fun than a glossary of cybersecurity terms? Almost anything! However, communicating clearly and accurately during cybersecurity crisis, otherwise known as "incident response" is ABSOLUTELY CRITICAL! Check the links for "extensive" glossaries of terms or review the DFIR keywords below (prioritized by category)!
***

NIST Computer Security Resource Center: [Glossary](https://csrc.nist.gov/glossary?index=A) (it's searchable, many are not!)

NICSS: [Glossary](https://niccs.cisa.gov/resources/glossary) (it's NOT searchable, but it IS downloadable in CSV!)

Palo Alto: [Glossary](https://www.paloaltonetworks.com/cyberpedia/glossary) (it's NOT searchable/downloadable, but it's NOT a gov site, so different perspective!)

***
### General Incident-Response Terminology (Priority 1...not in alphabetical order)

_Adversary_: The "adversary" is our enemy, the "antagonist" in our IR story, sometimes referred to as a "threat actor," shortened as a "TA."

_DFIR_: Digital Forensics and Incident Response...these are NOT the same thing, though often closely related. DF is the process of acquiring, retaining, and analyzing digital evidence. IR is the process of responding to and recovering from a cybersecurity incident. 

_PICERL_: Pronounced "pick earl" (more or less!) is an "incident response methodology," sort of a high-level standard operating procedure. P = Prepare; I = Investigate; C = Contain; E = Eradicate; R = Remediate; L = Lessons Learned. See individual definitions above/below!

_Containment_: Stopping the bleeding! This is often an urgent part of dealing with an active attack/intrusion and entails stopping the ongoing attack. 

_Eradication_: This is usually two-pronged: mitigating vulnerabilities that allowed this incident to occur, and undoing the unauthorized activity/changes to your environment, in anticipation of moving towards "recovery."

_Recovery_: This is the process of returning to "business as usual" by restoring systems, services, and data to "production," while simultaneously ensuring their integrity and security.

_Kill Chain_: The "Lockheed Martin Cyber Kill Chain" is a model for the typical stages of a cyber attack: recon-->weaponization-->delivery-->exploitation-->installation-->command and control-->actions on objective (see additional definitions below).

_MITRE ATT&CK Framework_: A knowledgebase of adversary tactics and techniques...[MITRE ATT&CK](https://attack.mitre.org/)

***
### General Adversary (Threat Actor) Behaviors/Standard-Operating-Procedures (Priority 2...in "attack" order)

_Exploitation_: Taking advantage of a vulnerability to gain (initial access) or extend (pivot/escalate) unauthorized access and/or make unauthorized changes. 

_Escalation_: The process of increasing access/capabilities by elevating permissions and/or acquiring additional access, e.g. going from "local admin" to "domain admin."


