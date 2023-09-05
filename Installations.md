> Esphome can be installed in two different ways:

# <sub> Home Assistant can be installed in two different ways:</sub>
# 1. VM Home Assistant OS

First we need [Oracle VM](https://www.virtualbox.org/wiki/Downloads) (next, next setup) program 
Open the program and click New




In the name and operating system:
Choose any name and folder path. 
Choose type Linux and choose version you want 




In hardware:
Select the minimum standard setting 1 core 2gb ram or optional more
Enable efi




In hard disk:
Select the use an existing virtual hard disk file section and click a virtual hard disk file section 




Click New and select the downloaded [haos](https://github.com/home-assistant/operating-system/releases/) file from the 




Click Finish




Select the created virtual machine from the left side and open Settings




Click Network and select the attached to section bridge adapter from any adapter section
Select your own internet from the name section




Optionally choose the pc sound controller from the Sound section




When all is done, Click Start and open it




Wait for it to open




After opening, open the ipv4 address and ":8123" added to the end in the browser and homeassistant is ready to use



Finish.

# 2. Debian Home Assistant Supervised

## Setup Debian GNU/Linux

###

###

## Commands:

sudo -i or su -
If "User is not in the sudoers file" error try the command:
Sudo nano /etc/sudoers komutunu çalıştır ve açılan editörde
root ALL=(ALL: ALL) ALL satırını bulup, alt satırına kullanıcı adınla aynı dizilimi yazıp CTRL+O - ENTER - CTRL+X tuşları ile kaydedip çıkış yap.
Örnek:
Root ALL=(ALL: ALL) ALL
Kaan ALL=(ALL: ALL) ALL
sudo apt-get update && sudo apt-get upgrade -y
sudo apt-get install apparmor jq wget curl avahi-daemon udisks2 libglib2.0-bin network-manager dbus systemd-journal-remote resolvconf -y
sudo apt --fix-broken install
sudo reboot
curl -fsSL [get.docker.com](http://get.docker.com/) | sh
curl -fsSL [get.docker.com](http://get.docker.com/) -o [get-docker.sh](http://get-docker.sh/)
sudo usermod -aG docker <username> 
wget https://github.com/home-assistant/os-agent/releases/download/1.4.1/os-agent_1.4.1_linux_x86_64.deb
latest file link: https://github.com/home-assistant/os-agent/releases/
sudo dpkg -i os-agent_1.4.1_linux_x86_64.deb
Error solution: System has not been booted with systemd as init system (PID 1). Can't operate
[First solution](https://unix.stackexchange.com/questions/573102/debian-buster-terminal-autologin/573609#573609)
Correct Symlink
The correct output would be:
root@vpstest:~# ls -la /sbin/init
lrwxrwxrwx 1 root root 20 Jan 29 19:07 /sbin/init -> /lib/systemd/systemd
Missing Symlink
If it shows that, there may be something wrong:
root@vps1:~# ls -la /sbin/init
-rwxr-xr-x 1 root root 53016 Feb 14  2019 /sbin/init
Fix
To fix that, I just remove that file and rebuild the symbolic link:
rm /sbin/init && ln -s /lib/systemd/systemd /sbin/init
When you're using virsh you need to destroy and then start the guest:
virsh destroy vps1 && virsh start vps1
	              
[Another](https://askubuntu.com/questions/1379425/system-has-not-been-booted-with-systemd-as-init-system-pid-1-cant-operate) [solution](https://askubuntu.com/questions/1379425/system-has-not-been-booted-with-systemd-as-init-system-pid-1-cant-operate) (Method: How to enable Systemd in Ubuntu/WSL)
To enable, start your Ubuntu (or other Systemd) distribution under WSL (typically just wsl ~ will work).
sudo -e /etc/wsl.conf
Add the following:
[boot]
systemd=true
Exit Ubuntu and again:
wsl --shutdown
Then restart Ubuntu.
sudo systemctl status
... should show your Systemd services.
try again
dpkg -i os-agent_1.4.1_linux_x86_64.deb
wget https://github.com/home-assistant/supervised-installer/releases/download/1.4.1/homeassistant-supervised.deb  -O homeassistant-supervised.deb
latest file link: [https://github.com/home-assistant/supervised-installer/releases/](https://github.com/home-assistant/supervised-installer/releases/download/1.4.1/homeassistant-supervised.deb)
sudo dpkg -i homeassistant-supervised.deb
Error solution for lsb_release: command not found
apt-get update && apt-get install -y lsb-release && apt-get clean all
and try again
sudo dpkg -i homeassistant-supervised.deb