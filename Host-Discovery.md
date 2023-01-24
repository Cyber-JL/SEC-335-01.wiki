## Commands

Ping: 
```
bash
for i in $(seq 1 50)
do
    echo "10.0.5."$1
    ping -c 1 10.0.5.$i | grep -E '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}'
```

fping:
```
fping -q -a -g 10.0.5.2 10.0.5.50 > sweepfping.txt
```

Nmap scan 10.0.5.21:
```
nmap -sn 10.0.5.21
```

Nmap 10.0.5.2-50:
```
nmap -sn -oG - 10.0.5.2-50 | grep Up | cut -d ' ' -f 2 > sweep5.txt
```

## Reflection
It took me some time to figure out how to get the ping command to only show just the ip addresses. I had gotten it so that the output would go into a file using the ping command, then I thought about how grep could be used to help by using grep to search for "64 bytes" and pull the information after that. Bu that didnt quite work so I looked at the grep man page and saw that the option -E would allow me to extract using Regex and so I then made it so the it could pull any ip using ranges in regex.

For fping it was very similar to ping however fping was easier because the options used -q, -a, and -g were all already built into fping it just took some time, playing, and researching around to figure out which were the write options.

As for Nmap that was the easiest, just needed to add -oG - after -sn and then use grep Up to finally cut the unneeded information. I was able to figure this out after some research and looking at the documentation 

## References
1. https://stackoverflow.com/questions/12319836/how-to-get-only-the-reply-line-of-a-ping-test-on-windows
1. https://www.unix.com/shell-programming-and-scripting/63717-extrct-ip-ping-2.html?s=d1d576dd0e75aa7cbea3e723c335112c
1. https://social.technet.microsoft.com/Forums/lync/en-US/40a85c85-1274-4f59-9e54-ad67c4f844f6/trying-to-get-the-ip-address-out-of-a-ping-command-using-regex?forum=winserverpowershell
1. https://community.spiceworks.com/topic/1770743-write-script-to-ping-several-ip-addresses-and-output-which-ones-don-t-respond
1. https://www.linuxquestions.org/questions/programming-9/how-to-ping-and-return-only-the-ip-address-723746/
1. https://unix.stackexchange.com/questions/307895/pulling-ip-address-from-ping-command-with-sed
1. https://netbeez.net/blog/linux-how-to-use-fping/
1. https://www.tecmint.com/ping-multiple-linux-hosts-using-fping/
1. https://www.oreilly.com/library/view/regular-expressions-cookbook/9780596802837/ch07s16.html
1. https://hub.packtpub.com/discovering-network-hosts-with-tcp-syn-and-tcp-ack-ping-scans-in-nmaptutorial/

