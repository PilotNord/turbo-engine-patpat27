Windows Server and Windows
todo: GC SMB Signing and LDAP signing

# More Active Directory
- Start with a clean slate, Default GP on Windows instance
- Go through CIS and config, 2-3 hrs
- Export backup
- Save GPO folder
- For CIS, https://downloads.cissecurity.org/#/ > Select "CIS Microsoft Windows Server 2022 Benchmark v4.0.0" > Configure Local Group Policy.
- Site shows standard benchmarks, useful
- After configuring, download the LGPO.exe utility from the Microsoft Security Compliance Toolkit.
- https://www.microsoft.com/en-us/download/details.aspx?id=55319
- Unzip it
- Drag the executable to the System32 folder
- Through Command Prompt, this allows you to export GP settings to a backup folder to use on real rounds: note that you can't USB it into any computer in comp
## Settings
- LAN Hash Manager
- LAN Hash is weak af; turn it off
- GPMEditor > Computer Config. > Policies > Windows Settings > Security Settings > Local Policies > Security Options > double-click "Network security - Do not store LM hash value onnextt password change policy" > select " define policy setting = enabled"
- SMB Signing
- 
- LDAP Signing
- (copy from GC)
# Windows Overview
- Forensics
  - Read them 2-3 times, identify problem, begin solving, input answer, DELETE ANYTHING RELATED TO FORENSICS
  - if failed, keep trying; if desperate, 
- Users and Groups
  - Look for Computer Management
    - Win + R > compmgmt.msc
  - Users and Groups > Users
  - Disable Guest and unwanted accounts
  - Add any users not listed
  - Make sure passwords are expired
  - Update unsafe passwds
    - Change admin passwd
    - all users passwd protected
    - Control panel > user accounts > manage another account
 - Local Securiity Policies / Configs
   - Win + R = secpol.msc
   - Account policies
     - set to good values, if don't know look at week 9, CIS, or ask google
   - Local Policies
     - same thing as above
   - Firewall would be on
   - Remote Desktop, remote assistance = off with Win + R > sysdm.cpl
   - Programs and features = appwiz.cpl
   - make sure readme's configs are applied
- File and Software Management
   - All Apps updated: windows, notepad, etc.
   - take pictures of scores
   - delete sus things / anything not needed in comp
     - Settings > Apps > Installed Apps
   - Delete files on computer
     - Use VTE with .exe, .mp3, etc.
   - Check File Shares
     - Deafult are C$ IPC$ ADMIN$
     - if others, make sure they are allowed. If not check if forens need it and if they're done it goes
   - Services
     - Make sure to look and confirm no sus software running and that everything permittede to run runs, like WDFirewall (service name mpssvc)
     - If don't know a service google
   - Group Policy
     - Look here IF there are configs you may need to disable ot enable thru other GUI's
   - Registry Editor
     - Only thru scripting, too many values
   - Task schedulers
  # Server Overview
  - server manager is configged good
  - includes adding or removing servers, configing roles and features, and tools on server
    - make sure AD is configged good
    - if computer uses AD go there then Local Security Policies
    - done by GPO, similar values to secpol
   
    # FREEDOM
