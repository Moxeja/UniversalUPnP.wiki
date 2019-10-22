# Using Universal UPnP in GUI Mode
Start the program by double clicking the .jar or by calling it with java on the console and then:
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

# Using Universal UPnP in Command Line Mode
Start the program with java in a console like so:
```
java -jar <path-to-jar> <command>
```
This will show a list of commands that can be used:

| Commands	 | Explanation								   |
|--------------- | :---------------------------------------------------------------------: |
| -list		 | Shows a list of mappings present in file 				   |
| -startall	 | Starts all mappings present in file					   |
| -start [index] | Starts a specific mapping, see -list to know what indexes are available |
| -create	 | Creates a template file that can be edited 				   |
| ? 		 | Lists all commands 							   |

# Note
* The program will close all ports when it is closed/exited (only GUI mode), so it needs to remain running while the port is in use.
* You **can** open multiple ports all at once.
* To make using command line mode easier, you can make all of your port mappings in GUI mode and then copy the file over to whatever system you are using command line mode on.
* If you don't specify any commands when trying to run the application in command line mode, it will start in GUI mode.
