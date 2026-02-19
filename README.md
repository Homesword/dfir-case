\## Incident Background



A simulated security incident occurred in a fictional company

"Umbrella Corp.", where suspicious network activity indicated

a targeted intrusion attempt allegedly originating from Germany.



Attackers were suspected of stealing confidential design documents

and a file containing sensitive internal data.



The DFIR team was tasked with reconstructing the attack timeline

using network traffic analysis and identifying techniques used

across the Cyber Kill Chain.



---



\## Reconnaissance Phase



Initial TCP SYN scanning activity was detected originating from

47.67.7.8 targeting host 47.1.16.3.



!\[TCP SYN scan from 47.67.7.8 to 47.1.16.3](images/screen1.png)



A separate scanning attempt was observed from 47.19.147.66

against host 47.142.18.1.



!\[TCP SYN scan from 47.19.147.66 to 47.142.18.1](images/screen2.png)



---



\## Initial Access



Successful authentication was observed from host 47.19.147.66.



!\[Successful login activity](images/screen3.png)



Host 47.67.7.8 demonstrated abnormally high traffic volume,

indicating potential exploitation attempts.



!\[High activity traffic](images/screen4.png)



---



\## Exploitation



Evidence indicates successful compromise via the EternalBlue exploit

with installation of the DoublePulsar backdoor using anonymous SMB access.



!\[EternalBlue exploitation evidence](images/screen5.png)



---



\## Command and Control (C2)



An abnormally large number of packets were observed establishing

a reverse shell connection to 47.15.3.8:277.



!\[Reverse shell traffic](images/screen6.png)



---



\## Data Exfiltration



The attacker accessed sensitive files.



\### secret.txt



!\[secret.txt exfiltration](images/screen7.png)



\### secret\_agents.txt



!\[secret\_agents.txt exfiltration](images/screen8.png)

