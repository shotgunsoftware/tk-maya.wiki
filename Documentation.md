The Shotgun engine for Maya contains a standard platform for integrating Shotgun Apps into Maya.
It is lightweight and straight forward and adds a Shotgun menu to the Maya menu.

<center>
![Maya Menu](images/maya_menu.png) 
</center>
    

    
# Information for App Developers
    
## PySide

The Shotgun engine for Maya contains a PySide installation, and will activate this whenever this is necessary. 

## Maya Project Management

Whenever the Shotgun engine for Maya starts, it will set the Maya Project to point at a location defined
in the settings for this engine. This means that the Project may also change when a new file
is opened. The details relating to how the maya project is set based on a file can be 
configured in the configuration file, using the template system.

