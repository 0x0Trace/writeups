# Certification Journey

### CCNA

The CCNA is a cornerstone certification for anyone looking to enter the cybersecurity field. Understanding how networks actually function is critical every attack surface, every detection system, and every mitigation method sits on top of networking fundamentals. Without this knowledge, you’re guessing.

Some people choose to start with CompTIA Network+, which covers the same fundamentals but at a higher conceptual level. The main difference is that Network+ focuses more on theory and broad vendor-neutral understanding, while CCNA dives into practical, Cisco-specific implementations routing, switching, VLANs, subnets, and real CLI configuration. CCNA pushes you into hands-on problem solving, and that’s what makes it invaluable for a cybersecurity professional. You need to know how packets move, how devices communicate, and where misconfigurations become attack vectors.

For my preparation, I watched the entire **Jeremy’s IT Lab** series, took detailed notes, and completed all the final large lab configurations. To practice, I used **Cisco Packet Tracer** it’s the free network simulator from Cisco that lets you build virtual topologies and run CLI commands exactly like on real routers and switches.

I also invested in the **Boson ExSim** practice exams. My method was simple: I took the first exam cold, no review, and scored 52%. Then I went question by question, analyzed my mistakes, and reviewed the related topics. This approach let me target weak spots efficiently. As I worked through each exam, my scores climbed steadily I finished the last one at 82%.

After finishing all the Boson exams, I reset and did them again from the beginning, logging every question I still got wrong. In parallel, I re-did the Packet Tracer labs and all the practice scenarios provided by Jeremy. Finally, I bought Jeremy’s own exam, which included unique questions not found in Boson those helped a lot for the real test.

Another massive help was **Anki flashcards** Jeremy provides them for free. After each video, I imported the related deck and reviewed them at least once. Consistency was key: I studied around 2 hours on weekdays and about 6 hours on weekends. In about two and a half months, I earned my CCNA.

#### Recommended Resources

- [Jeremy’s IT Lab YouTube Series](https://youtu.be/H8W9oMNSuwo) — Complete free CCNA video course.
- [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) — Official Cisco simulator for hands-on lab practice.
- [Boson ExSim for CCNA](https://www.boson.com/practice-exam/200-301-cisco-ccna-practice-exam) — High-quality practice exams.
- [Jeremy’s Anki Flashcards and Labs](https://sendfox.com/jeremysitlab) — Free flashcard decks for each video and labs.
- [Cisco Learning Network](https://learningnetwork.cisco.com/) — Official documentation and community discussions.

### CompTIA Security+

For Security+, I followed a similar system. I watched every **Professor Messer** video, kept organized notes, and bought his practice exams. The method was identical to what worked for CCNA test first, identify weak areas, review deeply, and repeat until I mastered the material. Security+ gives you the big picture of security concepts policies, risk, cryptography, and system hardening which complements the network-level skills from the CCNA perfectly.

#### Recommended Resources

- [Professor Messer Security+ (SY0-701) Resources](https://www.professormesser.com/sy0-701-certification-course/) — Free full video series.
- [CompTIA Security+ (SY0-701)](https://assets.ctfassets.net/82ripq7fjls2/6TYWUym0Nudqa8nGEnegjG/0f9b974d3b1837fe85ab8e6553f4d623/CompTIA-Security-Plus-SY0-701-Exam-Objectives.pdf) — Exam objectives and updates.

### PNPT

The **Practical Network Penetration Tester (PNPT)** was a major step forward a true hands-on certification that simulates a real penetration test from start to finish. I completed all the required courses from TCM Security: **Practical Ethical Hacking (PEH)**, **OSINT**, **External Penetration Testing**, and both **Windows and Linux Privilege Escalation**. Throughout, I kept detailed notes and focused on understanding every technique not just how, but why it works.

I built a full **Active Directory lab** with two Windows clients joined to a domain controller and executed every attack manually: enumeration, Kerberoasting, lateral movement, and privilege escalation. This setup made everything click theory met reality.

One of the most valuable lessons the PNPT teaches is troubleshooting. Tools change, break, or behave differently than the course demos. You learn to adapt, debug, and think critically skills that separate good pentesters from button-pushers. If something doesn’t work, analyze it, check dependencies, verify paths, and figure it out yourself. That’s the essence of this certification.

When preparing for the exam, have a clear attack plan and know your tools inside out. I recommend **NetExec** it’s an extremely powerful network exploitation tool and a must-know for internal engagements. Keep your documentation tight: take screenshots of every step, keep logs clean, and structure findings in a way that someone else could reproduce your process. When writing your report, align your remediation recommendations with recognized frameworks like **NIST SP 800-53** and **MITRE ATT&CK** to give professional credibility and structure to your findings.

Approach the PNPT with an open mind and disciplined methodology it rewards understanding, not memorization.

#### Recommended Resources

- [PNPT Certification Overview](https://academy.tcm-sec.com/p/pnpt-certification) — Official Site.
- [NetExec Wiki](https://www.netexec.wiki/) — Advanced network exploitation tool.
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
- [NIST SP 800-53 (Security and Privacy Controls)](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf)
