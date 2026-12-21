# CS305
## Who was the client and what did they want?
Artemis Financial is a company that helps people plan their finances. 
Their web app holds a lot of personal financial information, so they wanted to make sure it was safe.
We basically checked what they had, found the weak spots, and made it more secure.

## What did you do well, and why does secure coding matter?
I think I did a good job going through the code myself before running any scans, so I had my own idea of the problems and could compare it to what the tool found. 
Writing secure code matters because one mistake can let someone get to customers' private information. 
For a financial company that could mean fines and customers losing trust in them, so good security really protects the whole business.

## Which part of the vulnerability assessment was challenging or helpful?
The hardest part was getting the scanning tool, Dependency-Check, to run, because I had to sign up for a key before it would work. 
Once it did, it found over 250 problems, and it took a while to go through them all. 
It was helpful though, because it showed me that a lot of the risk comes from the outside code the app uses and not just the code someone wrote for it.

## How did you increase layers of security?
I added a checksum, which works like a fingerprint for a file so you can tell if it has been changed. 
I also made a security certificate and set the app up to use HTTPS, so the information sent back and forth is encrypted. 
Going forward, I would use the same scanning tool and take care of the most serious problems first.

## How did you make sure the code was functional and secure?
After making my changes, I ran the app and opened it in my browser to make sure the checksum showed up correctly. 
I double checked that number against one I made in PowerShell, and they matched. 
Then I ran the scan one more time to make sure I had not added any new problems.

## What resources, tools, or coding practices will help in the future?
Dependency-Check, the National Vulnerability Database, and Java's built-in tools for making certificates and checksums are all things I will use again. 
I also learned how important it is to keep the outside code a project uses up to date.

## What would you show future employers?
I would show them my Practices for Secure Software Report, since it walks through how I found the security problems in the app and what I did to fix them.

