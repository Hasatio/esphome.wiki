Welcome to the esphome wiki!

## First there should be a yaml file based on the device. for this, open a notepad, copy the text in the example below and edit it according to your needs, go to the "Save as" option from the "File" tab, add ".yaml" to the "File name" section, in addition to any name, and select the "save type" section as "all files". Save to where you want to save by selecting. 
## Or it can be created as described in the "New Yaml" section [here](https://app.clickup.com/20452079/v/dc/kg4qf-2645/kg4qf-15480).

```yaml
substitutions:
  devicename: "devkit-s"
  
esphome:
  name: $devicename
  friendly_name: $devicename


esp32:
  board: esp32dev
  framework:
    type: arduino

# Enable logging
logger:

# Enable Home Assistant API
api:

ota:


wifi:
  ssid: wifi_ssid
  password: wifi_password

  # Enable fallback hotspot (captive portal) in case wifi connection fails
  ap:
    ssid: $devicename
    password: $devicename
  reboot_timeout: 0s
  fast_connect: true
  # power_save_mode: none # If bluetooth is to be used, "none" should not be set.

captive_portal:
```

## For the custom component running in the background, the methods in the subpages should be followed.


## "[ESPHome Homeassistant](https://app.clickup.com/20452079/v/dc/kg4qf-2645/kg4qf-15500)" or "[ESPHome Cli](https://app.clickup.com/20452079/v/dc/kg4qf-2645/kg4qf-15480)" be used to upload programs on the device.