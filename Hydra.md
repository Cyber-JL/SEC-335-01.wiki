## Example usage 
### HTTP

        hydra -l <username> -P <wordlist> -s <port> -f <ip> http-get /<page>/

### SSH

        hydra -l <username> -P <wordlist> <ip> -t <intensity> ssh

### Flags:

        -l    | login/username
        -P  | File for wordlist
        -s  | Port
        -f   | Exit after the first found login/password pair
        -t   | Run TASKS number of connects in parallel