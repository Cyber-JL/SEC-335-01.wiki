## Usage example

       cewl http://<ip>/<location> -d <depth #> -w <file>

### usage in lab

- this example looks at the page http://10.0.5.21/bios with a depth flag of 1 which means that only page is looked at and writing the file to bios.txt

        cewl http://10.0.5.21/bios -d 1 -w bios.txt

## Flags:

       -d <#>   |   depth
       -w <file> | write to file
