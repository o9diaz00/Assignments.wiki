## Project Seven – PowerShell Script Details
* In keeping with the discussions in PowerShell – Parts 3 and 5 lecture notes, that dealt with best practices and standards for scripting, you will need to follow these principles for this project. Namely, in the overall layout of the script, and naming conventions
* Use either your Mark-Server1or Mark-Server2for this project. You’ll need PowerShell Version 2 or newer.
* The script you will create will list the name and display name of all of the currently running services on the server where the script is executed. The listed names much match a specific pattern that will be user supplied (an input parameter to the script). Such as: A*, *c*, m*, A*, Micro*, or some variation).
* Your script should be named according to the verb-noun conventions we discussed (see page 38 – part 3 notes).
* Your script should follow a professional format (see pages 12-on in part 5 notes).

## Project Seven – Python Script Details
* In this part of the project you will create three different, small Python scripts that will each read strings from an input file of unknown size. There will be one input string per each line in the input file.
* The strings will be operated upon using regular expressions as implemented in Python to check for certain patterns in the input strings. Scripts such as these would be useful for a system administrator performing various searches through Active Directory user account listings or validating server IP addresses.
* You should properly document your scripts following the same conventions we discussed when looking at scripting in PowerShell. You can use any of the Python development environments that we detailed in the notes (Python interpreter, IDLE, PyScripter, or PyDev in Eclipse). You do not need to use any of your VMs for this project. You can use any system running one of the current versions of Python (either 3.5.2 or 2.7.12).
* Each of the scripts that you need to create are detailed on the following pages. Please note the names for the input files used for each script. Points will be deducted if you do not use the input file names as specified! Your script should prompt the user to enter the name of the input file.

### Project Seven – Python Script One – ipaddress.py
* This script will validate IP addresses.
* IP addresses are made up of four bytes (each with a valid range of 0-255). They are typically formatted as four sets of digits (each being 1 to 3 digits in length) separated by “.” characters.
* Example: 127.0.0.1 is valid, 1245,0.1 is invalid. 
* Source file name: ipaddress.py.
* Input file name: ipin.txt. 
* Submit your script source file ipaddress.pyand the screen shot shown on page 8.

### Project Seven – Python Script Two – naPhones.py
* This script will validate North American phone numbers.
* The North American Numbering Plan defines how North American telephone numbers are formatted. As per the plan, telephone numbers in the US, Canada, much of the Caribbean, and other areas, are made up of a three-digit area code (technically, the NPA or numbering plan area) and then a seven-digit number, which is formatted as a three-digit prefix followed by a hyphen and a four-digit line numbers.
* Any digits may be used in a phone number with two exceptions: The first digit of the area code and the first digit of the prefix may not be 0 or 1.
* The area code is often represented enclosed in parentheses, or separated from the actual phone number by a hyphen.
* Additionally, phone numbers are sometimes represented with periods between each sequence of the digits.
* Examples: (407)823-2790, (407) 823-2790, 407-823-2790, and 407.823.2790 are all valid phone numbers in North America. (012) 111-2345, 323) 123-4567, 112-223-456, and (821) 045-9876 are all invalid.
* Source file name: naPhones.py. 
* Input file name: phonesin.txt.
* Submit your script source file naPhones.py and the screenshot shown on page 11.