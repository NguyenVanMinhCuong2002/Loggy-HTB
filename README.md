# Loggy 
![alt text](assets/image.png)

# Static Analysis 
## Tools:
- Virus total
- Cutter

## Analysis 
### Virus Total
Hashing Malware
<pre>
$ sha256sum Loggy.exe
</pre>
==> hash: 6acd8a362def62034cbd011e6632ba5120196e2011c83dc6045fcb28b590457c 
![alt text](assets/image-2.png)

### Cutter
![alt text](assets/image-3.png)
=> malware with file write function 
![alt text](assets/image-4.png)
=> looks like the malware is written in golang
![alt text](assets/image-5.png)
=> The malware is written in Golang 1.22.3

=> There are a few github repos that require

## Summary 
- Malware detected by AliCloud, Google and Kaspersky
- Malware built with Golang
- Malware can use FTP and can write files to the system, can take screenshots
# Dynamic Analysis 
## Tools 
- Virtual Box
- WireShark 
- Process Monitor

## analysis
![alt text](assets/image-6.png)

=> Domain getthem.htb 

![alt text](assets/image-7.png)
=> Continuously take screenshots to monitor users

![alt text](assets/image-8.png)

=> Suspicious Keylog File (Eavesdropping on keyboard information)


## Summary 
- domain to which malware sends information: getthem.htb 
- malware activity: screenshot, keyboard eavesdropping