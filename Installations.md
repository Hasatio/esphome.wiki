# ESPHome
ESPHome can be installed in two different ways:

# 1. ESPHome Cli

## Setup

### Windows

- Download Python from [the official site](https://www.python.org/downloads/).

![image](https://github.com/Hasatio/esphome/assets/17097350/cc7558b6-0a6c-4edd-bc46-1085bec090eb)

- Make sure you check “Add Python to PATH”, and go all the way through the installer.
Log out and back in, or restart your computer. Whichever is easiest.
Open the start menu and type cmd. Press the enter key.
In the terminal that comes up, check that Python is installed:
Note: Do not copy the command containing ">". It shows that this is a command output from the console
```bash
python --version
> Python 3.10.1
```

![image](https://github.com/Hasatio/esphome/assets/17097350/172103eb-2dbb-4b07-b283-49ea9c7ecf8c)

- Looks good? You can go ahead and install ESPHome:
```bash
pip3 install wheel
pip3 install esphome
```

- And you should be good to go! You can test that things are properly installed with the following:
```bash
esphome version
> Version: 2021.12.3
```

![image](https://github.com/Hasatio/esphome/assets/17097350/145e8417-2c31-4550-a500-2d69544d6246)

### Mac

- There are no tested installation instructions for Mac. ESPHome does support Mac & will run with no problem. Contributions are welcome!
- The process will likely be similar to Windows. You can install Python from the official site, and then install ESPHome with pip3 install esphome. You can then test that things are properly installed with the following:
```bash
esphome version
> Version: 2021.12.3
```

### Linux

- Your distribution probably already has Python installed. Confirm that it is at least version 3.9:
```bash
python3 --version
> Python 3.9.15
```

- Looks good? Now create a virtual environment to contain ESPHome and it’s dependencies.
```bash
python3 -m venv venv
source venv/bin/activate
```

- You may or may not see (venv) at the beginning of your prompt depending on your shell configuration. This indicates that you are in the virtual environment.
- You can go ahead and install ESPHome:
```bash
pip3 install esphome
```

   Caution:
   - Don’t use sudo with pip. If you do, you’ll run into trouble updating your OS down the road.
   - For details, see DontBreakDebian. pip install is equivalent to make install in this context. The advice in the article applies to all Linux 
   distributions, not just Debian.
   - Some people install ESPHome without the virtual environment, which can lead to issues with PATHs etc. Non virtual environment installations are 
   considered not “supported” as people end up having to know your exact system setup.
- At this point, you should be able confirm that ESPHome has been successfully installed:
```bash
esphome version
> Version: 2022.11.4
```

If you get an error like “Command not found”, you need to add the binary to your PATH using export PATH=$PATH:$HOME/.local/bin.
To set this permanently, you can run echo 'export PATH=$PATH:$HOME/.local/bin' >> $HOME/.bashrc, then log out and back in.

## New Yaml/Project file

- Open terminal by typing "cmd" on run or start 
- Run the command below and write where you want the file to be created in the "folder path" section.
```c++
cd /d "folder path"
```

- Run the code below. "test" can be replaced with the name of the file and anything optional.
```c++
esphome wizard test.yaml
```

You can give any name

![image](https://github.com/Hasatio/esphome/assets/17097350/3049f14a-2ea6-4846-af39-71c8cad8f205)

Choose your esp model

![image](https://github.com/Hasatio/esphome/assets/17097350/575ae50f-394c-464f-aef4-19890acc87aa)

Choose your board, example: esp32dev

![image](https://github.com/Hasatio/esphome/assets/17097350/5ae88114-2779-4a6a-ba5b-4e21cc1ca48c)

Type the wifi name

![image](https://github.com/Hasatio/esphome/assets/17097350/781971a1-fe18-40e6-b5fc-8fdfce03bb93)

Type the wifi password

![image](https://github.com/Hasatio/esphome/assets/17097350/4574af38-3ba7-4d3d-bbd7-dff7b2784249)

Optional, encryption for connection is possible.

![image](https://github.com/Hasatio/esphome/assets/17097350/8896724a-a23d-4111-b717-6f6398081fe1)

Yaml file has been created

![image](https://github.com/Hasatio/esphome/assets/17097350/038c4ab6-5ee7-47c9-a499-6d0a9e103e14)

## Upload device

- Open terminal by typing "cmd" on run or start 
- Run the command below and write where you want the file to be created in the "folder path" section.
```c++
cd /d "folder path"
```

- It can be loaded into esp by typing the command below.
```c++
esphome run test.yaml
```

- When the compile process is completed, if the device is connected to both usb and wifi, it asks which one to use to install the program. preference is personal, desired can be chosen. if it is not connected to usb or wifi connection, it will automatically install using the other option, it does not ask for selection. 

![image](https://github.com/Hasatio/esphome/assets/17097350/9910607d-b035-4fcd-b139-5f4fd2e93333)

# 2. ESPHome Homeassistant

## Setup ([Homeassistant](https://github.com/Hasatio/esphome/wiki/Home-Assistant) is needed)

- Click for add-on [link](https://my.home-assistant.io/redirect/supervisor_addon/?addon=5c53de3b_esphome&repository_url=https%3A%2F%2Fgithub.com%2Fesphome%2Fhome-assistant-addon)
   - Click "OPEN LINK"

   ![image](https://github.com/Hasatio/esphome/assets/17097350/4be2958d-021a-4b6b-86f3-ddfccb181861)

   - Click "INSTALL" and wait for it to end

   ![image](https://github.com/Hasatio/esphome/assets/17097350/5d8b1a43-acbe-4e1d-be40-2a76fbc2b75f)

   - Open all features as an option and click start

   ![image](https://github.com/Hasatio/esphome/assets/17097350/4ed5b5f9-ffa5-4ae5-822f-55c631e2f769)


## Add Device

- Open Home Assistant - ESPHome and Click "NEW DEVICE"

![image](https://github.com/Hasatio/esphome/assets/17097350/410477a7-fae8-4c30-ad78-974252cb4862)

- Click one of the 2 options

![image](https://github.com/Hasatio/esphome/assets/17097350/51b7ea62-2cd7-43e2-9284-d4072f47d6d0)

### Click "OPEN ESPHOME WEB" to go to [link](http://web.esphome.io/?dashboard_wizard)
- Click "CONNECT"

![image](https://github.com/Hasatio/esphome/assets/17097350/cf3f1814-9165-422e-a180-c45815b89622)

- Select device

![image](https://github.com/Hasatio/esphome/assets/17097350/ea274957-aa26-493f-b1a3-5120e2a3d745)

- Click "PREPARE FOR FIRST USE"

![image](https://github.com/Hasatio/esphome/assets/17097350/70276ed0-b933-4bfa-887e-c115187b4e3b)

- Click "INSTALL"

![image](https://github.com/Hasatio/esphome/assets/17097350/fe1b04d9-e2ae-49a4-822d-8d1ba062a8f5)

- Wait for end

![image](https://github.com/Hasatio/esphome/assets/17097350/f798feaa-42d6-4804-a111-a0d98725c3c5)

- Click "CLOSE"

![image](https://github.com/Hasatio/esphome/assets/17097350/36f7eb38-4efe-4aed-a937-803e7e5ce354)

- Click "CONNECT TO WIFI"

![image](https://github.com/Hasatio/esphome/assets/17097350/10dfcd42-5fd4-4522-85b5-148b70289591)

- Select the network, type its password and click "CONNECT"

![image](https://github.com/Hasatio/esphome/assets/17097350/b6f18e86-185b-4ffc-aede-581f609b3352)

- Click "CLOSE" and go back to homeassistant-esphome

![image](https://github.com/Hasatio/esphome/assets/17097350/a9786493-f6e2-42df-9fbd-2201c482b82a)

- Click "ADOPT"

![image](https://github.com/Hasatio/esphome/assets/17097350/07158dee-0e7a-463d-a27e-0527b132ad56)

- Click "ADOPT"

![image](https://github.com/Hasatio/esphome/assets/17097350/5d924058-433c-45eb-ae8f-e7d1e35e17e8)

- Change name or stay with default name and click "INSTALL"

![image](https://github.com/Hasatio/esphome/assets/17097350/b569a25a-06e2-4ce0-8d12-812897a24d74)

- Wait for it to end

![image](https://github.com/Hasatio/esphome/assets/17097350/e19dd05b-2e46-4426-a3ea-180a3080ccf6)

- Click "STOP" and finish

![image](https://github.com/Hasatio/esphome/assets/17097350/9076c2fe-a618-4694-8efb-8ca1c8a09779)


### Click "CONTINUE"
- Any name and click "NEXT"

![image](https://github.com/Hasatio/esphome/assets/17097350/1a53238a-74cb-44ba-b1bc-3bfc5925dd64)

- Select device type and click "NEXT"

![image](https://github.com/Hasatio/esphome/assets/17097350/98ebaf35-36b9-4d30-97e9-4f89b5fc404a)

- Click the Encription Key, copy it and click "INSTALL"

![image](https://github.com/Hasatio/esphome/assets/17097350/6a097964-c9c5-495e-83d0-5f5df8ce77be)

- Click on one of the 4 options

![image](https://github.com/Hasatio/esphome/assets/17097350/a3e401e8-7484-4119-855b-e700c4e44e88)

   - Click "Wirelessly" and wait for it to end

   ![image](https://github.com/Hasatio/esphome/assets/17097350/b8c6cd35-107d-4c45-bd95-c7fa87bbb3d7)


   - Click "Plug into this computer"
      - Click "Download project" and click "Open ESPHome Web" to go to https://web.esphome.io/?dashboard_install

      ![image](https://github.com/Hasatio/esphome/assets/17097350/6c40361c-a7dd-46ff-9b2b-4f92475abc80)

      - Select device

      ![image](https://github.com/Hasatio/esphome/assets/17097350/1057372b-15f6-4edc-8305-98e8644f63b7)

      - Wait for it to end

      ![image](https://github.com/Hasatio/esphome/assets/17097350/da72f933-e4f4-49b2-bbca-9cab02567e31)

      - Click "CLOSE"

      ![image](https://github.com/Hasatio/esphome/assets/17097350/bc00eebe-bfe2-4cda-829b-3c4c3ae16671)

   - Click "Plug into the computer running ESPHome Dashboard"
      - Select device

      ![image](https://github.com/Hasatio/esphome/assets/17097350/be206aa5-0f2a-43d0-982d-60309551e5a4)

      - Click "INSTALL"

      ![image](https://github.com/Hasatio/esphome/assets/17097350/fd3cfdae-b154-4043-82c2-6291d2213c1b)

      - Select the downloaded file and click "INSTALL"

      ![image](https://github.com/Hasatio/esphome/assets/17097350/8995d3f3-f1af-4acf-b94b-a0a22dca65aa)

      - Wait for it to end

      ![image](https://github.com/Hasatio/esphome/assets/17097350/dae5bc16-2018-4adc-9c82-979c0783d223)

      - Click "CLOSE"

      ![image](https://github.com/Hasatio/esphome/assets/17097350/45159226-6fd9-4e76-9947-1d6630f2e784)

   - Click "Manual download"
      - Click "Open ESPHome Web" to go to https://web.esphome.io/?dashboard_install and go back and click one of the two options to download the file

      ![image](https://github.com/Hasatio/esphome/assets/17097350/948d6368-78c2-491e-9563-62714d88876f)

      - Select device

      ![image](https://github.com/Hasatio/esphome/assets/17097350/6e3026a3-7817-430f-867a-e9df7922eb62)

      - Click "INSTALL"

      ![image](https://github.com/Hasatio/esphome/assets/17097350/8aba3a0f-e639-43e3-92d6-1fae1fe74497)

      - Select the downloaded file and click "INSTALL"

      ![image](https://github.com/Hasatio/esphome/assets/17097350/2783969b-a404-40fa-b3e0-57d9138aa6d5)

      - Wait for it to end

      ![image](https://github.com/Hasatio/esphome/assets/17097350/fd9bbb7c-6050-4799-9356-2e35dd3798fb)

      - Click "CLOSE"

      ![image](https://github.com/Hasatio/esphome/assets/17097350/1bfedd55-0416-422c-97f7-1fe6491377ad)

# Home Assistant
##Home Assistant can be installed in two different ways:
1. VM Home Assistant OS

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

2. Debian Home Assistant Supervised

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