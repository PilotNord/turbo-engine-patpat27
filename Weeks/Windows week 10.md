# Windows time 11/30/26
TODO: 
Script things in regedit/configs
Script Config Security Policies
Checklist should say 
- "check windows check scheduler, make and delete tasks as README states"
- "Check GPedit for exclusions"
- "Do RegEdit IF given specific configs, from forns or whatever"
- "Do RegEditor and look for funky names, look for sus names, search Google and kill if bad"


# Windows Task Scheduler 
- General tab shows general stuff about tasks
- Triggers tab shows any and all triggers for a task
- Actions tab shows the action to do

## Making a task

- Create basic task > fill out boxes > select what you want to run > what action to do > choose program > confirm

- Note: can only start a program

## Deleting a task

- find task > R-C > disable or delete

## Notes

- Main usage is to stop programs
- Sometimes CyPat adds a program constantly being run, and messing w/VM
- Also could be used for forensics
- "there is a task running every minute..."
- Spend ~10 min, not too long
- Use to find bad tasks

## Group Policy Editor
- similar to local security policies, both change
- Gpedit has more configs than LSP

In trees, 3 different subsections
- software - application
- windows - security
- admin - admin stuff
- more folders in each

- To edit one of these policies:

- find path > go to config > select config state

## GPedit Notes

- used if an off-case config cannot be changed in other ways, like .exe exclusion
- don't spend too much time, again
- Google is a friend
- "Gpedit path to disable extension exclusions"

## Windows Registry Editor

- "mother of all configs"
- a datavbase
- go into it knowing what to change; there are too many to care about
- To open:

- Search bar
- OR
- Win + R > regedit.exe
- Two components, keys and values

- three thingss to do:
- create value
- go to location > R-C > Value type > give name
- modify value setting
- double click value to modify > enter new value > OK
- remove
- Navigate to location > R-C > Delete > Yes

## RegEdit notes
- critical configs, know what you doing
- too many configs
- how we script some configs
- DON'T scan regedit to change
### Values
- 6 types:
- String (REG_SZ)
- Binary (REG_BINARY)
- DWORD (32-bit) Value (REG_DWORD)
- QWORD (64-bit) Value (REG_QWORD)
- Multistring value (REG_MULTI_SZ)
- Expandable String Value (REG_EXPAND_SZ)

### Keys
- 5 types
- HKEY_CLASSES_ROOT (HKCR)
- manages file-type associations
- shortcut to HKLM\Software\Classes

HKEY_CURRENT_USER (HKCU)
- Holds user settings for the current signed-in user
- Shortcut to HKEY_USERS\<CURRENT-USER-SID>

HKEY_LOCAL_MACHINE (HKLM)
- System-wide settings
- HKCU\Software
- system-wide settings for software
- Holds user-level settings for most software

HKEY_USERS
- Settings for all users

HKEY_CURRENT_CONFIG
- current hardware config

## Services
- application to see all services and configure them
- To access:
- Search bar
- Admin tools
- Win + R > services.msc
- Four types:
- automatic
- automatic (delayed)
- manual
- disabled
- Look for automatic and disabled

- Some may need to be started or stopped:
- R-C > click start/stop
- To disable or automatic
- R-C service > properties
- To sort:
- just click what to sort by

## Important Services
- WDefenderFirewall
- WEventLog
- WUpdate
- most Windows applications are fine, but if sus check w/google
- Bad guys
- PrintSpooler
- Xbox Live Auth Manager, gave save, networking service
- even though they are default services, anything not needed goes

## RegEditor Notes
- Scanning is a good thing here
- bad guys have funky names
- medium priority
- cypat can make a bad guy in there or disable a good guy
- look it up w/google
- README it; any services in there stated as critical keep, check others

# More Active Directory

- To access:
- Win + R > dsa.msc or search bar
- No longer config local users and groups
- any configs readme done here (?)

## Users, computers, and groups
- OU = organizational units
- container objects
  - 5 default
- builtin
- computers
- domain controllers (DC)
- users
- managed service accounts

### Security groups vs OUs
- OUs apply policies for users and computers; very specific
- Groups grant permissions

### Security policy for domain environment
- GPOs = Group Policy Objects
- a collection of settings that can be applied to OUs
- in state you will be configuring a local group; you'll do OUs.
- Win + R > gpmc.msc
- Windows search > "Group policy"
### Config Security Policy
- Scripts here: go to a blank VM, set policies, export to script
- STIGS are bad
- CIS is good for GP configs
- To do manually:
- GP Objects > create GPO > link to OU
- To edit settings in GPO
- R-C given GPO > edit > apply configs 
- To sync immediately, do

[something, under Active Directory in slides]
