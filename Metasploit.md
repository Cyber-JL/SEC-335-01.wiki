# Metasploit Overview
- A tool for developing and executing exploit code against a remote target machine
- Used to demonstrate exploit capabilities of announced vulnerabilities
   - Many vulnerability announcements include Metasploit exploit as proof/demonstration=
- Used by Security Professionals to audit systems
- Used by Network/Security engineers to develop/test intrusion detection signatures
- Used by malicious folks – an efficient, stable, and flexible tool
- Also includes anti-detection/anti-forensic capabilities
- Released by HD Moore in 2003
- Working for a security firm,
   - “HD was spending most of his time validating and sanitizing public exploit code, he began to create a flexible and maintainable framework for the creation and development of exploits.”

## Basically – Metasploit:
 - Lets users assemble and deliver an attack from component parts
   - identify a target
   - pick an exploit
   - add a payload 
   - and launch

## Highly Modular
- The basic steps for exploiting a system using the Framework include:
- Choosing and configuring an exploit 
   - code that enters a target system by taking advantage of one of a vulnerability
   - about 900 different exploits for Windows,Unix/Linux and Mac OS X systems are included
- Optionally checking whether the intended target system is susceptible to the chosen exploit;
- Choosing and configuring a payload 
   - code that will be executed on the target system upon successful entry
   - E.g. a remote shell or a VNC server
- Choosing the encoding technique so that the intrusion-prevention system (IPS) ignores the encoded payload;

## Module Types
- Everything (scripts, files, programs etc) in Metasploit is a module. Types include:
   - auxiliary - Modules for helping the attacker in various tasks, like port scanning, version detection or network traffic analysis
   - exploit - The code that takes advantage of a vulnerability and allows the execution of the payload, like triggering buffer overflow or bypassing authentication
   - payload - The thing that has to be done right after a successful exploit, like establishing a remote connection, starting a meterpreter session or executing some shell commands
   - post - Various programs that can be run after successful exploitation and remote connection, like collecting passwords, setting up keyloggers or downloading files
   - encoder - Programs for performing encryption

- Using the “search” function is key
- Two main types:
   - BIND:  The attacker “binds” a listening port on the target and connect to it
   - Reverse: The attacker opens/binds a listening port on their server and the target connects back to the attacker
   - Firewalls and IDS can influence which payloads are effective.

- With the root credentials obtained, Metasploit is used to obtain a foothold. By uploading the exploit into Metasploit, setting the username and credentials to the ones that were used to login to phpmyadmin, and setting the target ip and the ip of the machine being used the exploit is able to be ran.
![image](https://user-images.githubusercontent.com/70959569/232115604-fdacbc21-028a-41a0-8baa-63e8afcd789f.png)

![image](https://user-images.githubusercontent.com/70959569/230743607-9bec3222-4659-4e39-90bf-90456d2abce1.png)

- there were a few steps involved here:
1. run searchsploit with the name and number correlated with the exploit in exploit db
2. as root create the file path the correlates with the searchsploit results in `~/.msf#/modules/exploits/` in the case `~/.msf#/modules/exploits/php/webapps`and put the exploit file in the directory
3. use the `updatedb` command to load the exploit into the exploit database for Metasploit
4. run `sudo msfconsole` to launch metasploit
7. use the `search` command to look for the exploit by its number
6. running `options` will tell you the options that can be used with the exploit
8. use the `use` command with the path to the exploit to load it
9. fill in the needed information in this case `set USERNAME`, `set PASSWORD`, `set RHOST`, and `set LHOST`
10. use the `exploit` command to run the exploit
11. using `sessions -1` show the exploit session information
12. using `getuid` will show more session information
13. using `shell` opens a shell
14. while using the shell other commands can be run such as what is in the image below to have a more interactive shell
15. while exploiting something you can also install other exploits onto your host system that can be uploaded to the target through metasploit using the `upload` command and the path to the exploit on the host system and the path to store the exploit on the target

![image](https://user-images.githubusercontent.com/70959569/232117185-d8b80403-5448-4ab3-b396-642212768419.png)


- Once exploited the shell command can be used to give access and run commands as seen below.

![image](https://user-images.githubusercontent.com/70959569/230743899-e0afba48-79b8-4554-b14d-b2d273cb79f9.png)


