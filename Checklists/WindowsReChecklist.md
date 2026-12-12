## It's just the overview...
------

### Read the README FIRST!!!

#### Forensics

* Forensics first!
* Delete stuff related to it, only after you have solved it!!!
* Look through files, services, ports, etc
* Use Google to SEARCH UP STEPS to the solution.

#### Users and Groups

* Go to Computer Management
  * Through search, Admin Tools, or compmgmt.msc
* Navigate to Users and Groups, then to Users
  * Disable Unwanted users
    * Including the Guest account
  * Add unlisted users.
  * Make sure to expire all passwords.
  * Update unsafe passwords.
* Navigate to Groups
  * Make sure Admin group is secure with all requisite users.
  * Change or add any other groups from README. 

### Configurations

#### Local Security Policies
* Can be accessed through search, admin tools, or secpol.msc
* Account Policies
  * Contains Password Policies and Account Lockout policies
    * Set to recommended secure values:

* Local policies
  * Contains Audit Policies, User Rights Agreements, and Security Options
  * Make sure they are set to recommended values.
  * Look up recommended values during competition, or check the Week 9 file(long as hell!!!)

#### Firewall
* Enable it!

#### Remote Desktop
* Unless stated in README, disable with remote assistance.
* sysdm.cpl
* In the Remote tab, disable both.

#### Programs and Features
* Disable certain Windows Features and Programs
* appwix.cpl
  * Turn Windows Features on or off
    * Disable unsafe features, like SMB

#### README Stuff
* Check critical services in README, configure them correctly.
  * Stuff like configuring settings on a share, or the settings of the website on the computer.
 
### File and Software Management

* Make sure all required apps are updated!
  * NotepadPP, Gimp, LibreOffice, etc
  * Update Windows as well.
    * But it breaks stuff sometimes!
    * **Take screenshots of scores and forensics!!**
* Delete any malicious software.
  * nmap, npcap, wireshark, john the ripper, ccleaner, games, password storage, anydesk, etc.
  * On Windows Server:
    * May be a file server that has not been setup by the company.
  * Delete through Settings -> Apps - > Installed Apps or appwiz.cpl
* Malicious files should be deleted.
  * plaintext password, media files, logs.
  * Use Void Tools Everything.
 
* Check file shares.
  * Access through computer management.
  * Defaults are:
    * C$
    * ADMIN$
    * IPC$
  * Check extras, and configure them if they are allowed.
  * If not allowed, they could be a forensic help.
    * Disable or delete after.

### Misc.

#### Services

* Check services, confirm there is nothing suspicious.
* Make sure automatic services are set to automatic.
  * E.G. Windows Defender Firewall, mpssvc as it is called.

#### Group Policy

* Check here for configurations that might not otherwise be able to be disabled through other GUI.

#### Registry Editor

* Too much crap! Use a script.

#### Task Scheduler, Event Log

* Look if you have extra time, or if forensics needs them.

### Windows Server

* Make sure Server Manager is configured correctly.
  * Add or remove servers.
  * Configure roles and features.
  * Configure Tools on the Server.
  * More info in Week 8.
* Make sure Active Directory is configured correctly.
  * If the PC uses such, do your configurations in there rather than in Local Security Policies.
  * GPOs can be edited in this manner, have similar values to security policies.
