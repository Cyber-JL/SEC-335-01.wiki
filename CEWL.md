## Usage example

       cewl http://<ip>/<location> -d <depth #> | grep <regex> > <file>

### usage in lab

        cewl http://10.0.5.21/bios/frodo -d 1 | grep '[A-Z]' > frodo.small.txt

## Flags:

       -d <#>   |   depth
