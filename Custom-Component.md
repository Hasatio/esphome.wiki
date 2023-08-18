# First there should be a yaml file based on the device.
For this, open a notepad, copy the text in the example below and edit it according to your needs, go to the "Save as" option from the "File" tab, add ".yaml" to the "File name" section, in addition to any name, and select the "save type" section as "all files". Save to where you want to save by selecting. Or it can be created as described in the "New Yaml" section [here](https://app.clickup.com/20452079/v/dc/kg4qf-2645/kg4qf-15480).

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

## "[ESPHome Homeassistant](https://app.clickup.com/20452079/v/dc/kg4qf-2645/kg4qf-15500)" or "[ESPHome Cli](https://app.clickup.com/20452079/v/dc/kg4qf-2645/kg4qf-15480)" be used to upload programs on the device.

# Create/Edit Component Files

## There are two ways to generate esphome custom component files:
1. Creating the custom component file
   - If the path doesn't exist, create an "esphome/components" path on Github.
In "esphome/components" create the component file (mycomponent) and inside it the required file "__init__.py". For this, go to "esphome/components" from github and press the "create new file" button from the "add file" section at the top right and write it as "mycomponent/__init__.py". "mycomponent" can be anything.
![image](https://github.com/Hasatio/esphome/assets/17097350/f2698c4b-4a0e-47d7-a790-a5c39a9e12f0)
![image](https://github.com/Hasatio/esphome/assets/17097350/1d8b5696-477c-4800-9234-d8f61a4373e8)
![image](https://github.com/Hasatio/esphome/assets/17097350/95c6d272-9557-448a-b123-69b8d299336c)

   - Click "commit changes" and click "commit changes" again.
![image](https://github.com/Hasatio/esphome/assets/17097350/22d28afa-0b1e-4384-9074-8601f59446fa)

   - Enter the "mycomponent" file and create the "component.h" and "component.cpp" files here in the same way we created the previous "__init__.py" file. The "component" can be anything.
![image](https://github.com/Hasatio/esphome/assets/17097350/2f313939-c3ca-428f-8716-209022ca26c7)
![image](https://github.com/Hasatio/esphome/assets/17097350/79517c5e-17af-4e24-84d2-ffc982712009)

   - It should look like this at the end.
![image](https://github.com/Hasatio/esphome/assets/17097350/54369617-7281-4ebe-a21c-41fc6cdd0872)

2. Using repository or clone files of existing custom component from github
   - .

## Start by editing "component.h" file:

- Include "esphome.h" as the esphome library will be used
```c++
#include "esphome.h"
```

- For component usage, esphome and component(mycomponent) namespaces are needed in it, create them. "mycomponent" optional text can be written.
```c++
namespace esphome {
namespace mycomponent {
```

- Define a class with polling component definition from which base and custom functions will run
```c++
class myclass : public PollingComponent
{
public:
```

- Edit the function (get_setup_priority) to set the running priority in the esphome already, and set it as you wish. It can be used optionally from the variables specified in the "setup_priority" function in the library in the [link](https://github.com/esphome/esphome/blob/dev/esphome/core/component.h#l15), set it as the highest (PROCESSOR) degree in the code.
```c++
  float get_setup_priority() const override { return esphome::setup_priority::PROCESSOR; }
```

- Create the functions needed and basic function inside the class
```c++
  void setup() override;
  
  void loop() override;
  
  void update() override;
```

- Close the class and namespaces opened
```c++
}; //class myclass
} //namespace mycomponent 
} //namespace esphome
```

## Edit "component.cpp" file:

- Include "component.h" as the library will be used
```c++
#include "component.h"

- Write the namespaces defined in "component.h"
```c++
namespace esphome {
namespace mycomponent {
```

- Write the functions defined in "component.h", for now set it to empty.
```c++
void myclass::setup()
{
}

void myclass::loop()
{
}

void myclass::update()
{
}
```

- Close the namespaces opened
```c++
} //namespace mycomponent 
} //namespace esphome
```

## Now edit "__init__.py" file for the component definition: 

- Import as "cg" as functions and definitions from "esphome.codegen" library will be used
```python
import esphome.codegen as cg
```

- Import as "cv" as functions and definitions from "esphome.config_validation" library will be used
```python
import esphome.config_validation as cv
```

- Import "CONF_ID" variable as component ID from "esphome.const" library will be used
```python
from esphome.const import (CONF_ID)
```

- Using the function (esphome_ns) available in esphome, define the variable "component_ns" that represents the component name to be used in yaml and the namespace name defined in the library
```python
component_ns = cg.esphome_ns.namespace("mycomponent")
```

- Using the "component_ns" created above, define the variable "Myclass" that specifies the component class (myclass) defined in the library
```python
Myclass = component_ns.class_("myclass", cg.Component)
```

- Set what will be contained in the component and the structure. Since creating an empty component for now, only add the id information of the "mycomponent" defined above.
```python
CONFIG_SCHEMA = (
    cv.Schema(
        {
            cv.GenerateID(): cv.declare_id(Myclass),
        }
    )
    .extend(cv.COMPONENT_SCHEMA)
)
```

- Create a component main function
```python
async def to_code(config):
```

- Using the function (new_Pvariable) in esphome, assign the component id from esphome to the variable "var"
```python
var = cg.new_Pvariable(config[CONF_ID])
```

- Create custom component with "register_component" function in esphome using variable(var) created above
```python
await cg.register_component(var, config)
```

### The latest file content should look like this:

- component.h:
```c++
#include "esphome.h"

namespace esphome {
namespace mycomponent {

class myclass : public PollingComponent
{
public:
  float get_setup_priority() const override { return esphome::setup_priority::PROCESSOR; }

  void setup() override;
  
  void loop() override;
  
  void update() override;
  }

} //namespace mycomponent 
} //namespace esphome

- component.cpp:
```c++
#include "component.h"

namespace esphome {
namespace mycomponent {

void myclass::setup()
{
}

void myclass::loop()
{
}

void myclass::update()
{
}

} //namespace mycomponent 
} //namespace esphome
```

- __init__.py:
```python
import esphome.codegen as cg
import esphome.config_validation as cv
from esphome.const import (CONF_ID)

component_ns = cg.esphome_ns.namespace("mycomponent")
Myclass = component_ns.class_("myclass", cg.Component)

CONFIG_SCHEMA = (
    cv.Schema(
        {
            cv.GenerateID(): cv.declare_id(Myclass),
        }
    )
    .extend(cv.COMPONENT_SCHEMA)
)

async def to_code(config):
    var = cg.new_Pvariable(config[CONF_ID])
    await cg.register_component(var, config)
```

### By adding the following to the yaml file, the component will be added
```yaml
external_components:
    - source: github://Hasatio/esphome@main
      components: [mycomponent]
      refresh: always


mycomponent:
```

