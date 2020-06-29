- Install Studio5000 Logix Emulate v32.  In Slot 2, create a "Emulate 5570 Controller"
![image](https://user-images.githubusercontent.com/46946127/84266469-5e017380-aad9-11ea-94a9-cbd9169e9946.png)

- In RSLinx Classic, add a new driver.  The type is "Virtual Backplane (SoftLogix58xx, USB)
![image](https://user-images.githubusercontent.com/46946127/84266141-d7e52d00-aad8-11ea-9594-620ebb17c2d9.png)

- On the Ignition Gateway webpage, add a new OPC UA device connection, using the IP address that is hosting Emulate, and Slot Number 2.
![image](https://user-images.githubusercontent.com/46946127/84266849-01eb1f00-aada-11ea-97fe-ba09664fcc29.png)