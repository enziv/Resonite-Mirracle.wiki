> Work in progress, see [#44](https://github.com/enziv/Resonite-Mirracle/issues/44)

Format:
**dynvarname** (data type)
* Default (out of box) value
* Location in slot hierarchy
* (If so) name of slot/system driving this dynvar

short description

# SETTINGS

## Camera

### **myr/camera.Angle** (float)
* Default Value: 55
* Location(s):
* Driven by: 

height offset of the camera target slot positioned at the user, 0-100 value fed to ValueGradientDriver which outputs float3 y-1 to y+0.25

### **myr/camera.Height** (float)
* Default Value: 40
* Location(s):
* Driven by: 

height of 2D Camera relative to Camera Anchor, 0-100 value fed to ValueGradientDriver which outputs float3 y-1024 to y+1024

### **myr/camera.FOV** (float)
* Default Value: 90
* Location(s):
* Driven by: 

FOV value of 2D Camera

***

### **myr/camera.ResolutionMultiplier** (float)
* Default Value:
* Location(s):
* Driven by: 



### **myr/camera.Resolution** (float)
* Default Value:
* Location(s):
* Driven by: 




### **myr/camera.Shadows** (bool)
* Default Value:
* Location(s):
* Driven by: 




### **myr/camera.FarClip** (bool)
* Default Value:
* Location(s):
* Driven by: 


## Quickbar

### **myr/quickbar.Enabled** (bool)
* Default Value:
* Location(s):
* Driven by: 



### **myr/quickbar.hasDecoupledToggle**
* Default Value:
* Location(s):
* Driven by: 



### **myr/quickbar.hasPresets**
* Default Value:
* Location(s):
* Driven by:  



# STATE

### **World/myr.PivotMode** (bool)
* Default Value: False
* Location(s): Logic/Camera/Camera Root/Camera Anchor
* Driven by: ValueVariableDriver

Global state of decoupled mode

### **myr/Power** (bool)
* Default Value:
* Location(s):
* Driven by: 




# COMMON DATA

### **myr/facetRoot**
* Default Value:
* Location(s):
* Driven by:  



### **myr/facet.isNotInUserspace**
* Default Value:
* Location(s):
* Driven by:  



***

### **myr/Version** (float)
* Default Value:
* Location(s):
* Driven by: 



### **myr/majorUpdate**
* Default Value:
* Location(s):
* Driven by: 



### **myr/isOutOfDate**
* Default Value:
* Location(s):
* Driven by: 



# SAVING DATA

### **myr/settingsBools1**
* Default Value:
* Location(s):
* Driven by: 




### **myr/data.DefaultPresets1**
* Default Value:
* Location(s):
* Driven by: 



### **myr/data.DefaultSettings1**
* Default Value:
* Location(s):
* Driven by: 



### **myr/data.CloudPresets1**
* Default Value:
* Location(s):
* Driven by: 



### **myr/data.CloudSettings1**
* Default Value:
* Location(s):
* Driven by: 



## Preset 1

### **myr/preset1.FOV** (float)
* Default Value:
* Location(s):
* Driven by: 



### **myr/preset1.Angle** (float)
* Default Value:
* Location(s):
* Driven by: 



### **myr/preset1.Height** (float)
* Default Value:
* Location(s):
* Driven by: 



## Preset 2

### **myr/preset2.FOV** (float)
* Default Value:
* Location(s):
* Driven by: 



### **myr/preset2.Angle** (float)
* Default Value:
* Location(s):
* Driven by:  



### **myr/preset2.Height** (float)
* Default Value:
* Location(s):
* Driven by: 



## Preset 3

### **myr/preset3.FOV** (float)
* Default Value:
* Location(s):
* Driven by: 



### **myr/preset3.Angle** (float)
* Default Value:
* Location(s):
* Driven by: 



### **myr/preset3.Height** (float)
* Default Value:
* Location(s):
* Driven by: 



## Preset 4

### **myr/preset4.FOV** (float)
* Default Value:
* Location(s):
* Driven by: 



### **myr/preset4.Angle** (float)
* Default Value:
* Location(s):
* Driven by: 



### **myr/preset4.Height** (float)
* Default Value:
* Location(s):
* Driven by: 




cloud
U-Engi.publicFolder

U-Engi.mirracle.currentVersion

U-Engi.mirracle.presetData1
U-Engi.mirracle.settingsData1