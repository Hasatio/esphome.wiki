## Home Assistant can be installed in two different ways:

- <details><summary><h1>VM Home Assistant OS</h1></summary>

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

    - Click New and select the downloaded [haos](https://github.com/home-assistant/operating-system/releases/) file (Download the file with vdi.zip extension and extract it)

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
  </details>

- <details><summary><h1>Debian Home Assistant Supervised</h1></summary>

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
      - If it gives an error after clicking enter, click the cross sign and click "turn off the machine", then start the machine.

    ![image](https://github.com/Hasatio/esphome/assets/17097350/72b2836d-1fe2-44d1-b1d3-e35b945b736d)

  - Virtual linux debian machine ready

  ![image](https://github.com/Hasatio/esphome/assets/17097350/e465123b-5b20-4722-8942-692e13cf87f8)

  ## Commands:

  - Log in to the machine and run the terminal in "Activities"

  ![image](https://github.com/Hasatio/esphome/assets/17097350/6f4bf7d7-c679-499e-aaa8-d7c147906e87)

  ![image](https://github.com/Hasatio/esphome/assets/17097350/db88a775-6fbe-4019-b92b-1782cf2a4493)


  - Enter the commands below one by one

  ```bash
  sudo -i
  ```
  or 
  ```bash
  su -
  ```
  <details>
    <summary>Error solution: "User is not in the sudoers file"</summary>

  - Run command and in the editor that opens

  ```bash
  sudo nano /etc/sudoers
  ```

  - Run command and in the editor that opens
  - Find the "root ALL=(ALL: ALL) ALL" line, write the same string as your username in the bottom line, save and exit with the <b> CTRL+O - ENTER - CTRL+X </b> keys.
  Example:

  ```bash
  Root ALL=(ALL: ALL) ALL
  Username ALL=(ALL: ALL) ALL
  ```
  </details>

  ```bash
  sudo apt-get update && sudo apt-get upgrade -y
  ```

  ```bash
  sudo apt-get install apparmor jq wget curl avahi-daemon udisks2 libglib2.0-bin network-manager dbus systemd-journal-remote resolvconf -y
  ```

  ```bash
  sudo apt --fix-broken install
  ```

  ```bash
  sudo reboot
  ```

  ```bash
  curl -fsSL get.docker.com | sh
  ```

  ```bash
  curl -fsSL get.docker.com -o get-docker.sh
  ```

  ```bash
  sudo usermod -aG docker <username> 
  ```

  - Copy the [link](https://github.com/home-assistant/os-agent/releases/) to the latest version of the os-agent file 
  > example: wget https://github.com/home-assistant/os-agent/releases/download/1.4.1/os-agent_1.4.1_linux_x86_64.deb
  ```bash
  wget file-link
  ```

  - Copy the name of the downloaded os-agent file 
  > example: sudo dpkg -i os-agent_1.4.1_linux_x86_64.deb
  ```bash
  sudo dpkg -i file-name
  ```

  - Copy the [link](https://github.com/home-assistant/supervised-installer/releases/) to the latest version of the homeassistant-supervised file 
  > example: wget https://github.com/home-assistant/supervised-installer/releases/download/1.4.1/homeassistant-supervised.deb
  ```bash
  wget link -O homeassistant-supervised.deb
  ```

  - Copy the name of the downloaded homeassistant-supervised file
  > example: sudo dpkg -i homeassistant-supervised.deb
  ```bash
  sudo dpkg -i file-name
  ```

  <details>
    <summary> Error solution: "lsb_release: command not found" </summary>

  ```bash
  apt-get update && apt-get install -y lsb-release && apt-get clean all
  ```

  and try again

  ```bash
  sudo dpkg -i file-name
  ```
  </details>

  </details>