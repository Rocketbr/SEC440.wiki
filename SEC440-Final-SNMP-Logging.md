# SNMP Logging and Viewing device activity

For this final project I have decided to go with an SNMP viewer for connected devices on the network. Once configured the target devices should send event logs to the windows server based on the event configuration file.

## Links to parts:

**[Video Link Here](https://drive.google.com/file/d/14PychWpKjEz98jrY6WTWOq-w43Tk8nGm/view?usp=sharing)**

[Presentation Video Link Here](https://drive.google.com/file/d/1-X0BWdkVTENb4y3PP-_NgGtigIeSlldO/view?usp=sharing)

## Devices in use

Ad01-connor (Windows Server 2016)

IP: 10.0.5.5
Gateway:10.0.5.1

Finalsnmp (Windows Server 2016)

IP: 10.0.5.50

Gateway: 10.0.5.5

finalwin10 (Windows 10)

IP:10.0.5.160

Gateway:10.0.5.5

Each device is on connor.local domain.

## Configuration of SNMP Service

On the Windows server device go to add roles and features. Then click next until you see "Features", From here add the SNMP Services and SNMP WMI option. Wait for the feature to download then right-click windows key and click run. Type "services" Make sure SNMP Service is running and right-click it and go to properties. Next you want to go to Community and add community name to list. The set trap destination as the location you want to files to go to. In this example the second windows server will be collecting the SNMP logs (10.0.5.5). 

### Configuring SNMP Trap logs

Open up run "evntwin". This program allow you to pick the events that you wish to trap and send to the SNMP server. When the application is open click "Custom" then "Edit". From here you can specify the exact events you wish to be sent to the SNMP server and what will be caught. Once you have selected the events you want click the "Add" button above the option. In the project, I selected each file that included "Account was successfully logon..." and "User initiated logoff" When completed click Export and save the configuration file to documents as events. Finally click "Apply" and "OK".

Next comes the part where we have to register the events as SNMP Traps. To start open Command Prompt as administrator and change the directory to the location the events.cnf is saved. Now add the command "evntcmd -s localhost events.cnf" This is set the configuration files in the the events.cnf to find other logs like it as send it to the ip under the community section of SNMP. If you want the files to go to a different location you can swap "localhost" in the command for the IP you wish the logs to go to.

## Viewing the logs

To view the SNMP logs windows event viewer is required. Open up windows event viewer and rigth-click on the "Custom Views" option. From here create a new custom view. Select the option to view "By source" and add every SNMP Option. If it includes SNMP in the name add it to the list. Also add "WMI" to the list. Once that is complete give the custom view a name and click "OK". You should now have a custom view event viewer which will tell updated information about each of the target devices. Clicking Detail will show more information about the log including the device that uses it.

## Reflection:

 The reason I choose SNMP logging is because I have only heard of SNMP in the use of packet tracer but not how to full set it up in a active environment. Originally, I thought that this project could be completed with the use of the server dashboard only however it turns out that the dashboard only adds the program and does not include a setup window for you to use.


