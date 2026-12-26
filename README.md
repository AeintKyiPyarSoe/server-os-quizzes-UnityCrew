# Unity Crew - Server OS Group Quizzes

192-442 Server Operating System, International College, Siam University

This repository contains the group submissions of Unity Crew for Lab 3 and Lab 4.

## Group Members

| Name | Student ID |
| --- | --- |
| Aeint Kyi Pyar Soe | 6705140003 |
| Khun Maung Aye | 6705140019 |
| Htet Soe Lin | 6705140023 |
| Thida Khaing | 6705140024 |
| Kaung Khant Htoo | 6705140027 |
| Laphasrada Tusitanont | 6705140060 |

## Group Submissions

| Lab | Topic | File |
| --- | --- | --- |
| Lab 3 | Domain Name System (DNS) | [Lab03_dns_UnityCrew.pdf](lab3/Lab03_dns_UnityCrew.pdf) |
| Lab 4 | Web Server with Apache2 | [Lab04_apache_UnityCrew.pdf](lab4/Lab04_apache_UnityCrew.pdf) |

### Previous Submission

Both labs were already submitted by Unity Crew before being added to this repository:

- **Lab 3:** submitted via email as "Lab03 Submission UnityCrew"
- **Lab 4:** submitted via the Google Form shared in the LINE group

### Lab 3: Domain Name System

Manual DNS lookups with `dig`, starting from a root server and following each referral to the final answer.

- **github.com:** root server, `.com` TLD server, then GitHub's authoritative server
- **www.canva.com:** root server, `.com` TLD server, and Canva's authoritative server, which returns a CNAME. The lookup is then repeated from the root for the CNAME until the final IP addresses are found.

### Lab 4: Web Server with Apache2

The Apache in-class exercise, with commands, results and answers.

- **Task 1:** status codes in the access log and User-Agent comparison
- **Task 2:** HTTP methods (GET, POST, PUT and DELETE)
- **Task 3:** how GET and POST send data
- **Task 4:** diagnosis of five faults: file permissions, missing index file, disabled virtual host, stopped service and configuration typo
- **Review questions**
