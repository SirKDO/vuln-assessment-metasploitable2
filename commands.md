# Commands used

Run from Kali (10.0.5.3). Target: Metasploitable 2 at 10.0.5.6.

## Setup
```
mkdir ~/vuln-assessment
cd ~/vuln-assessment
```

## Discovery
```
nmap -sn 10.0.5.0/24
nmap -sV -p- 10.0.5.6 -oN full-scan.txt
```

## Vulnerability scanning
```
nmap -sV --script vuln -p 21,22,23,25,80,139,445,3306,5432,8180 10.0.5.6 -oN vuln-scan.txt
nmap -sV --script "vuln and not vulners" --host-timeout 10m -p 3632,6667,6697,2121 10.0.5.6 -oN vuln-scan-extra1.txt
nmap -sV --script "vuln and not vulners" --host-timeout 10m -p 111,512,513,514,1099,2049,5900,8009,8787 10.0.5.6 -oN vuln-scan-extra2.txt
nikto -h http://10.0.5.6 -maxtime 10m -o nikto-80.txt -Format txt
nikto -h http://10.0.5.6:8180 -maxtime 5m -o nikto-8180.txt -Format txt
```

## Verification (safe checks only)
```
showmount -e 10.0.5.6
nmap -p 6667 --script irc-unrealircd-backdoor 10.0.5.6 -oN unrealircd-check.txt
nmap -p 445 --script smb-os-discovery 10.0.5.6 -oN samba-version.txt
```

## Looking up known exploits (nothing was run)
```
searchsploit vsftpd 2.3.4
searchsploit distcc
searchsploit unrealircd
searchsploit samba 3.0
searchsploit proftpd 1.3.1
```
