When conducting passive reconnaissance the information you want to gather is as follows:
- Company subdomains
- Websites
- Public IP addresses (including the one on the cloud AWS/Azure)
- Leaked internal IP addresses
- Public DNS records (MX mail records, etc.)
- Leaked credentials (mainly on GitHub or Pastebin)
- Previous breaches
- Significant business change (e.g., acquisitions)
- Business financial information (this can reveal a secret partner)
- Business phone numbers (for social engineering)
- Employee public information (for social engineering)
- A company presence on social media (e.g., LinkedIn)


***
Tools for passive reconnaissance
## Internet Search Engines
  - ### Google search engine: [google.com](http://google.com/)
    - google dorking
        - intitle:
        - inurl:
        - intext:
        - define:
        - site:
        - phonebook:
        - maps:
        - book:
        - info:
        - movie:
        - weather:
        - related:
        - link:
  - ### Shodan online scanner: [shodan.io](http://shodan.io/)
     - an online tool that scans the internet

      ![2023-01-21 13_09_10-CHAPTER 4_ Internet Information Gathering _ Kali Linux Penetration Testing Bible](https://user-images.githubusercontent.com/70959569/213880953-b2fed18a-fa5e-4faa-a28b-efc355353558.png)

   1. DuckDuckGo search engine: [duckduckgo.com](http://duckduckgo.com/)

## Kali Linux
  - ### Whois Database

            $whois [domain]
       - the command will output: 
           - Registrant name
           - Contact phone number
           - E‐mail address
           - Entity physical address
           - Domain expiry date
           - NS (Name Servers) servers

  - ### TheHarvester
      -  email accounts, subdomain names, virtual hosts, open ports / banners, and employee names related to a domain

       ![2023-01-21 13_18_59-theharvester _ Kali Linux Tools](https://user-images.githubusercontent.com/70959569/213881326-cb17286b-07f5-4e39-b550-cb72646dc45d.png)

  - ### DMitry
     - Run a domain whois lookup (w), an IP whois lookup (i), retrieve Netcraft info (n), search for subdomains (s), search for email addresses (e), do a TCP port scan (p), and save the output to example.txt (o) for the domain example.com:
    
     ![2023-01-21 13_20_24-dmitry _ Kali Linux Tools](https://user-images.githubusercontent.com/70959569/213881396-78179fb0-65f7-4b4b-8ac5-78a5f266f7c1.png)

 