Welcome to the kicad-xml2csv.rb wiki!

Example of command line in Kicad BOM window:

`ruby "path-to-your-scripts/xml2csv.rb" -i "%I" -g "TME" -s ";" -o "%O.TME.csv"`

The above command extracts fields for each component listed in the XML file and produce a CSV file with semi-colon separator ";", grouped by the field named "TME" and the amount of components for each "TME" value.

Below is an extract of the generated CSV file:

`"CL31C102JBCNNNC";4`

`"CL31B104KBCNNNC";7`

`"CL31B103KBCNNNC";1`

`"CL31B225KBHNNNE";1`

`"CL31B472KBCNNNC";1`

`"UCD1E101MCL1GS";2`

`"CL31C331JBCNNNC";2`

`"CL31B105KBHNNNE";1`

`"UWT1H2R2MCL1GB";1`

`"CL31C561JBCNNNC";2`

`"CL31C101JBCNNNC";2`

`"1N4148WS-DIO";8`

`"MM3Z9V1-DIO";1`

`"";27`

`(...)`

![](https://c2.staticflickr.com/2/1723/42810099191_d24c003077_o.png)