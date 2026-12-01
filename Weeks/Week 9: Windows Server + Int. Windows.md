# Windows Server time!!!
# 11/9: Week 9
## More Forensics Examples
- Most Forensics are low-key easy IF you search w/google correctly
- DELETE ANYTHING MALICIOUS AFTER FORENSICS IS COMPLETE
### Windows Forensic 1
A backdoor running on this machine under "bd". What port is this backdoor configured to listen on?
### 2
A .exe file makes a goose run around. What is the absolute path to it?

## Helpful Apps
- Voidtools Everything: finds things much faster than goober ahh File Explorer
- Malwarebytes: can help identify bad things; niche and will flag scoring system; DO NOT DELETE
- TCPView: allows users to close connections manually and is useful for identifying remote access points on a VM
- Sigcheck: checks if files have a valid digital signature
Commands for Sigcheck:
1. Sigcheck.exe C:\path\file.exe - check
2. Sigcheck -u -e C:\Users - lists .exe
3. sigcheck -h file.exe - shows hashes

Note that these are niche; only use if in a pinch
voidtools are godly tho get that

## Local Security Policies


## Windows Event Viewer
How to Open Event Viewer

• Start Menu: Click the Start button, type Event Viewer, and press Enter.
• Run Dialog: Press Windows Key + R, type eventvwr (or eventvwr.msc), and press Enter.

- 5 Types of events: Application, Security, Setup, System, Forwarded Events
- All are useful, but most are application and security logs
- 4 levels of severity, in increasing order: Information, Warning, Error, Critical
- You can filter logs by logged time period, event level, task category, and keywords
- Repeating errors are possible. This means there is a recurring issue, and the simple solution is to disable it.

1. There are many different errors and warnings, but not all mean the computer is broken
2. Don't waste a bunch of time sifting through it
3. Event Viewer can be tricky; low priority
4. Use in cases: to quickly scan for big/reoccuring issues and when you have some time
5. ## Programs and Features
Used to uninstall or change programs
Windows + R, then appwiz.cpl
This shows a bunch of folders; consult README
box w/nothing in it = disabled, vice versa
## Windows browser settings
Browser in README should be set to default
settings > apps > default apps > [browser] > set as default

## Persistence/Startup apps
Most applications shouldn't be on startup apps; only things like Windows Defender and Windows default stuff on
Task Manager> Startup apps

## Windows Defender Firewall
Windows search or open Control Panel to access
By default, allows all out; blocks all in unless communicating
If the firewall is off, it shows up red
To turn it on, use recommended settings
To access the rules section, open Advanced Settings in WDF
## Blocking a program
New rule > select [program] > Block/allow connection > skip profiles > give name
## Blocking a port
Outbound rules > new rule > port and next > enter port # > block/allow communication > all profiiles > give name > finish
## More port info
Sometimes you need to find what door a backdoor is on; use commands in PowerShell
netstat -ano | findstr LISTEN
need help? Look up netstat command prompts and go to the Microsoft website
# Intro to Active Directory
## Active Directory
1. Windows Domains
Domains are a group of users/computers managed by a business, used for ease of sharing user info and security policies
2. Active Directory
An application that is a centralized approach to administer components.
3. Domain Controller
applies GPOs globally
## Active Directory domain services
- catalogue of info of all objects, like users or machines
- you can look up objects, find attributes, and modify them
- Security principals are objects

## Active Directory users
- Two types: people, real beings, and services
- Services only get certain permissions
## Active Directory Users and Computers
Every computer that joins a domain will have a machine object with $
By default, all machines that are on a domain will be put in a container called Computers
## Security Groups
- used to manage users and machines
- made by default to grant privileges
- scope says which users and where: Local, Domain Local, Global, Universal
- global is what we focus on
IMPORTANT GROUPS
- Domain Admins
admin over domains
- Server Operators
  Administer DCs
- Backup Operators
  Access any file ignoring permissions
  perform data backups
- Account Operators
  create/modify other accounts in domain
- Domain users/computers/controllers
  existing users, computers, DCs on domain
