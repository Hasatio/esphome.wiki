## Home Assistant can be installed in two different ways:
# 1. VM Home Assistant OS

- First we need [Oracle VM](https://www.virtualbox.org/wiki/Downloads) (next, next setup) program 

- Open the program and click New

![image](https://github.com/Hasatio/esphome/assets/17097350/4b7ae1d4-093d-47b5-8048-28a90066b8f7)

- In the name and operating system:
   - Choose any name and folder path. 
   - Choose type Linux and choose version you want

   ![image](https://github.com/Hasatio/esphome/assets/17097350/019dfc33-fc9e-410d-8dd4-4a425f2e1a07)

- In hardware:
   - Select the minimum standard setting 1 core 2gb ram or optional more
   - Enable efi (optional)

   ![image](https://github.com/Hasatio/esphome/assets/17097350/f3df1440-d291-4995-b6fe-c7b4bf32ef91)

- In hard disk:
   - Select the use an existing virtual hard disk file section and click on the "file a virtual hard disk" section to the right 

   ![image](https://github.com/Hasatio/esphome/assets/17097350/e7bc66cf-d36b-427e-98dc-d1965a7bf205)

   - Click New and select the downloaded [haos](https://github.com/home-assistant/operating-system/releases/) file

   ![image](https://github.com/Hasatio/esphome/assets/17097350/3c51c4aa-7edc-43bc-a83d-ed65512a8a7f)

- Click "Finish"

- Select the created virtual machine from the left side and open Settings

![image](https://github.com/Hasatio/esphome/assets/17097350/43525fd1-8ac1-490a-aada-d5139bdeb49a)

   - Click Network and select the attached to section bridge adapter from any adapter section
   - Select your own internet from the name section

   ![image](https://github.com/Hasatio/esphome/assets/17097350/2c80c2c8-cc6b-40d7-9794-c42bbc5b3f41)

- When all is done, Click Start and open it

![image](https://github.com/Hasatio/esphome/assets/17097350/1d70f6cd-b5b8-4425-9ac9-0b56b20411ae)

- Wait for it to open

![image](https://github.com/Hasatio/esphome/assets/17097350/8c6ca210-e840-413a-88a3-92df1a13096b)

- After opening, open the ipv4 address and ":8123" added to the end in the browser and homeassistant is ready to use

![image](https://github.com/Hasatio/esphome/assets/17097350/9d6f5608-69e0-4551-bffc-eef259465b8f)

- Finish.

# 2. Debian Home Assistant Supervised

## Setup Debian GNU/Linux

- First we need [Oracle VM](https://www.virtualbox.org/wiki/Downloads) (next, next setup) program 
- Open the program and click New

![image](https://github.com/Hasatio/esphome/assets/17097350/8559e878-dc60-49ce-b8a2-65595ef9e5e5)

- In the virtual machine name and operating system:
   - Choose any name and folder path. 
   - Select the downloaded [debian](https://www.debian.org/download) file from the ISO section

   ![image](https://github.com/Hasatio/esphome/assets/17097350/f19f5cd2-3780-4b52-8ff6-65f238f19fe5)

- In unattended guest OS install setup:
   - "Username and password" sections can be edited as desired
   - The "Additional options" section can be edited as desired

   ![image](https://github.com/Hasatio/esphome/assets/17097350/81df39fb-429f-4c31-bd80-3db4ff176766)

- In hardware:
   - Select the minimum standard setting 1 core 2gb ram or optional more
   - Enable efi (optional)

   ![image](https://github.com/Hasatio/esphome/assets/17097350/3416b174-e539-4015-a544-aa9c5aa35419)

- In hard disk:
   - Click on "Create a virtual hard disk now" and you can leave the hard disk location and size at the standard setting or change them as desired.

   ![image](https://github.com/Hasatio/esphome/assets/17097350/493aa749-19be-466f-ab90-6eb1a9c56ea3)

- Click "Finish"

![image](https://github.com/Hasatio/esphome/assets/17097350/0c873a46-8a2f-43cf-8430-23f16dba2399)

- Select the created virtual machine from the left side and open Settings 

If the virtual machine started automatically or if the installation started click on the cross and click a "turn off the machine's power". Adjust the virtual machine settings while the virtual machine is turned off

   ![image](https://github.com/Hasatio/esphome/assets/17097350/83ac93c2-38ef-4668-9aa2-7dcb457bd1bb)

   - Click Network and select the attached to section bridge adapter from any adapter section

   - Select your own internet from the name section

   ![image](https://github.com/Hasatio/esphome/assets/17097350/555b3cfd-0a2a-4526-8e39-65737cda1554)

- When all is done, Click "Start" and open it

![image](https://github.com/Hasatio/esphome/assets/17097350/c7ca8cc9-6790-4898-a776-8311357d38c2)

- Wait for the installation to complete

![image](https://github.com/Hasatio/esphome/assets/17097350/165bce71-9aed-4966-a56c-b6d045416a42)

   - If an option like the one below appears, click enter for "Finish the installation"

   If it gives an error after clicking enter, click the cross sign and click "turn off the machine", then start the machine.

   ![image](https://github.com/Hasatio/esphome/assets/17097350/72b2836d-1fe2-44d1-b1d3-e35b945b736d)

- Virtual linux debian machine ready

![image](https://github.com/Hasatio/esphome/assets/17097350/e465123b-5b20-4722-8942-692e13cf87f8)

## Commands:

- Enter the commands below one by one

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