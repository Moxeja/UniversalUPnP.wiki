# Using Universal UPnP
1. Create a Mapping by clicking the "New Mapping" button:
	* Name - This can be anything. Just used to identify mapping on router page and in the UI.
	* Add Port - Use this to add a single port to the mapping.
	* Add Port Range - Use this to add a range of ports to the mapping.
	* Delete Port - Use this to remove an entry from the ports list.
	* Protocol - This is the protocol you want to use with the port(s).
2. Select the newly made mapping and click the "Start Mapping" button. This will open the port(s).
3. The entry in the list should now show that it is running.
4. When done using the port(s), select the mapping and click the "Stop Mapping" button.
5. If needed, for running a server for example, click the "Show External IP" button to see what your external IP is.
# Note
* The program will close all ports when it is closed/exitted, so it needs to remain running while the port is in use.
* You **can** open multiple ports all at once.
* If you only want to open one port, set both **Port Begin** and **Port End** to the same value.