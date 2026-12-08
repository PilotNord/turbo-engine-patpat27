# cisco week 12 - REVIEW 
# Ryan lock in we had to sub in justin and vincent to cover your notes, go to the meetings
# Note: notes are fragmeted, check the GC for the slides

## basic config
- `reload` - reboots the cisco switch/router
- `hostname <name>` - sets a hostname to current cisco device
- `copy <from-location> <to-location>`
- `ip address ip-address mask`
- `shutdown | no shutdown`
- `ip default-gateway <ip>`
- `show running-config`
- `description string` - assigns specified desc to interface
- `show running-config interface <interface slot/number>`
- `<show ip interface <type>` - displays status of a network interface
- `ip name-server <serverip-1> <serverip-2>` names server
- `show mac address-table` - display mac addy table
- `show cdp` - shows wheter cdp is enabled globally
- `show interfaces switchport` - displays many config settings
- `show interfaces trunk` - lists info about currently opperational trunks
- `ping` - a ping sent from an end device in one VLAN to another in a diff VLAN
- `ip nat` - Config NAT, allows Private IP addresses on a local network to be translated into public
- `ip nat inside source static` - Establishes a static translation between local and global addresses
- `vlan` - Creates a VLAN and enters VLAN config mode for further definitions
- `switchport access vlan` - Sets VLAN that interface belongs to
- `switchport access` - configs a given Ethernet port on a switch to operate in access mode to take an end device such as a printer. Port must be assigned to a single VLAN
- `vlan vlan-id [name of vlan]` - names vlan
- `switchport mode {access | trunk}` - Configures VLAN membership mode of a port
- `Switchport trunk [encapsulation {dotiq}]` - sets trunk characteristics when in trunking mode, switches supports simultaneous tagged and untagged traffic on a port
- `encapsulation dotiq vlanid` - defines matching criteria to map 802.1Q frames ingress on an interface to service instance
- `show spanning-tree` - info from a tree for all VLANs
- `ip address dhcp` - Acquires an IP address on an interface via DHCP
- `ip dhcp [pool name]` - Used to config a dhcp address pool and enter config mode
- `domain-name domain` - specifies domain name on dhcp client
- `ip dhcp excluded-address ip-address [last-ip-address]` - Specifies that dhcp server shouldn't assign to dhcp clients
- `password pass-value` sets a password value
- `ip domain-name name` - configs a name
- `transport input {telnet|ssh}`
