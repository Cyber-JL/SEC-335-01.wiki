### -p
- the -p flag allows us to specify a port number
-  the nmap command below is used to scan a specified ip address on a specified port

 `sudo nmap ipaddress -p port#`

- the nmap command below is used when scanning against the rdp tcp port 

`sudo nmap ipaddress -p 3389`

### -A
- the -A flag is used to enable the detection of the targets OS, version, script scanning, and traceroute, this flag can be used on its own or with other flags as well

`sudo nmap -A ipaddress `

`sudo nmap -A ipaddress -p port# `

### -sn
`nmap -sn [IP Address / Range]`

## TCP Port SYN Scan Port Scanning 
### - sS
`nmap -sS [IP address / Range]`

- A quicker TCP scan

`nmap –-top-ports 100 -T5 [IP Address / Range]`

- To scan for the HTTP port 80 on the network

`nmap -p 80 [IP Address / Range]`

- scan all ports

`nmap -p- -T5 [IP Address]`

## UDP port scan
### -sU 
`nmap -sU [IP Address / Range]`

`nmap -sU -T5 [IP Address / Range]`

## Services Enumeration
### -sV
- the -sV flag is used to prob open ports to determine the service and version info of a specified port(s)

`sudo nmap -sV ipaddress -p port# `

`nmap -p- -T5 -sV [IP Address]`

`nmap -p [port(s)] -T5 -sV [IP Address]`

## Operating System Fingerprinting
### -O
`nmap -sV -O -T4 [IP Address]`

## NSE Category Scan
### -sC
`nmap -sV -sC [IP Address]`

## DNS Resolution and Enumeration
- The DNS port 53, can be used in nmap to identify DNS servers
### --dns-servers
- this tag is used to specify a dns server 
### -sL 
- the sL flag is used to when providing a list to targets to scan


