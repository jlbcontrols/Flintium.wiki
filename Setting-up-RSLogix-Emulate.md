## Connecting Ignition with Studio 5000 Emulate
The following procedure only works with Emulate v32, and has been tested using Windows 10. Problems have been reported when using Windows 7. Please share your experience connecting with Emulate (successful or not) by responding to [Issue #178](https://github.com/jlbcontrols/Flintium/issues/178). For Emulate versions less than v32, it is possible to connect Ignition with Emulate using FactoryTalk Linx Gateway as an OPC-UA Server, as demonstrated [here](https://godboutpcs.com/blog/f/ignition-tips-tricks-and-cheats).

* Install Studio 5000 Logix Emulate v32.  In Slot 2, create a "Emulate 5570 Controller". The default configuration settings may be used.  
![image](https://user-images.githubusercontent.com/46946127/84266469-5e017380-aad9-11ea-94a9-cbd9169e9946.png)  
![image](https://user-images.githubusercontent.com/46946127/86922591-bc723f80-c0e1-11ea-811e-5eb1439cebec.png)
![image](https://user-images.githubusercontent.com/46946127/86922672-d4e25a00-c0e1-11ea-8274-ae1396864c78.png)

* In RSLinx Classic, add a new driver. The type is "Virtual Backplane (SoftLogix58xx, USB)." Slot Number = 0.  
![image](https://user-images.githubusercontent.com/46946127/84266141-d7e52d00-aad8-11ea-9594-620ebb17c2d9.png)
![Configure VirtualBackplane](https://user-images.githubusercontent.com/46946127/86924016-baa97b80-c0e3-11ea-8ab8-53508fe07dd7.png)

* On the Ignition Gateway webpage, add a new OPC UA device connection. The type is "Allen-Bradley Logix Driver." Use the IP address that is hosting Emulate, and Slot Number 2.  
![image](https://user-images.githubusercontent.com/46946127/84266849-01eb1f00-aada-11ea-97fe-ba09664fcc29.png)