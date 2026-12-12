-----
## Linux in Sum
-----
### Vulnerabilities and Commands

#### User Management
- sudo getent passwd {1000..6000} -- To list all regular human users
- sudo cat /etc/passwd -- list all users
- sudo deluser "user" -- delete user
- sudo adduser "user" -- add user
- sudo getent group sudo -- list admins
- sudo deluser "user" sudo -- remove admin status
- sudo usermod -aG sudo "user" -- add admin status
- sudo passwd "user" - change user password

#### Password Conf
- sudo nano /etc/pam.d/common-password
- Look for pam_unix.so and add minlen=12 ucredit=-1 lcredit=-1 dcredit=-1
ocredit=-1 to the end of the line

- sudo nano /etc/login.defs
- Set: PASS_MAX_DAYS 90 | PASS_MIN_DAYS 7 | PASS_WARN_AGE 7

- sudo nano /etc/lightdm/lightdm.conf

[Seat:*]
allow-guest=false
greeter0hide-users=true
greeter-show-manual-login=true
autologin-user=none

sudo systemctl restart lightdm

- sudo nano /etc/sysctl.conf

net.ipv4.tcp_syncookies=1
kernel.randomize_va_space = 2
net.ipv4.icmp_echo_ignore_broadcasts = 1
net.ipv4.tcp_max_syn_backlog = 20480
net.ipv4.ip_forward = 0

- sudo nano /etc/ssh/sshd_config

PermitRootLogin no
PermitEmptyPasswords no
LoginGraceTime 60
Protocol 2
PasswordAuthentication yes
X11Fowarding no
UsePAM yes
UsePrivilegeSeparation yes

- FTP configs (in /etc/vsftpd.conf)

anonymous_enable=NO
anon_upload_enable=NO
anon_mkdir_write_enable=NO
anon_other_write_enable=NO
local_enable=YES
write_enable=YES
chroot_local_user=YES

#### Software, Satz, N Stuff

sudo apt list --installed -- View installed packages

sudo apt purge <package> -- Delete a package

sudo apt update -- Update package list

sudo apt upgrade -- Update packages

sudo apt autoremove -- Remove unused packages

sudo reboot -- Reboot the computer

systemctl list-units --type=service --state=active -- View active services

sudo apt install ufw -- Install ufw (firewall)

sudo systemctl start ufw -- Start ufw (firewall)

Sudo find / -name ‘*.<file type>’ --- Finds files of file type

sudo rm path/to/file Remove file

#### Account lockout

- /etc/security/faillock.conf
- Set to:
deny = 3
fail_interval = 900
unlock_time = 600

- sudo nano /etc/pam.d/common-account
  - account required line, change pam_permit.so to
pam_faillock.so
- sudo nano /etc/pam.d/common-auth
  - auth required to same as above.

#### Directories
- ls -l "directory" to check file permissions, use sudo chmod 640 "directory/file" to secure.
- Update gives no points? Sources probably broken.
- Check crontabs.
- Only secure ssh/vsftp if they are critical, remove otherwise.
- Check all filetypes!
