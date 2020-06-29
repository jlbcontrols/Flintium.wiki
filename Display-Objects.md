The Flintium library includes templates called "Display Objects". Display Object templates can be used to create P&ID style operator displays. They show device status, and can be clicked to navigate to device faceplates.

# DisplayObjectBase Template
All display object templates in the Flintium library use a common "DisplayObjectBase" template that provides common functionality. There is no template inheritance in Ignition, so all Display Object templates simply include a DisplayObjectBase instance in the background. The DisplayObjectBase template includes
* a script to show the device's faceplate on mouse click,
* an alarm border and icon to show alarm status,
* a maintenance bypass indicator icon,
* a label to display the device name (optionally hidden), and
* background colors (optionally transparent).  

![DisplayObjectBase Template](https://user-images.githubusercontent.com/46946127/85929984-cb0d5b00-b886-11ea-918f-f646278dadda.png)

# Display Object Types
There are two styles of display objects in the Flintium library, "Graphic Style" and "Block Style".

### Graphic Style
The template instances shown below are Graphic Style. Although there appears to be many variations, each template is either a "GenericVertFlow", or "GenericHorizFlow" template instance. The GenericVertFlow template is used when process flow lines need to be drawn vertically, and the GenericHorizFlow template makes room for horizontal flow lines.  

The graphic style templates use properties to further customize the appearance: 
* graphicAlignment (left, right, or center)
* graphicAngle
* graphicPath (path to the device graphic to display)
* instancePath (path to the UDT instance for the device being displayed)

Each UDT that is compatible with graphic style templates includes a top-level folder called "Display". The Display tag folder contains expression tags that provide the template with color, status text, and display value information (if applicable).

![Graphic Style Template Examples](https://user-images.githubusercontent.com/46946127/84944200-4195a600-b09a-11ea-9008-1c7840d3ec18.png)

### Block Style
The Block Style display object templates are created for a specific UDT. Example instances are shown below for P_AIn and P_PIDE UDTs. The Block Style templates only have one property:
* instancePath (path to the UDT instance for the device being displayed)

![Block Style Template Examples](https://user-images.githubusercontent.com/46946127/84943592-6ccbc580-b099-11ea-8a61-16977408916b.png)