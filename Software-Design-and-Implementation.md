Currently the HLS has been designed and developed into a working prototype that
could possibly be tested and trialed in a classroom setting. There are issues and bugs that still 
need to be fixed, but at this point in time there is a working product. The next paragraphs will
break up the completed work and describe in detail the processes that have been completed.
The software systems in the current version of HLS will be continued as a separate project, and
in this report there will summaries of work that will be passed along.
# 2.1 HLS Network, Receiver and Nodes
## 2.1.1 Network Configuration
The network is designed as a star Wi-Fi network with a central receiving unit or router
(Raspberry Pi), and multiple nodes (ESP8266) that communicate with the receiver to fetch and
send data. This system is built to be entirely plug and play. This means a teacher can plug the
receiver in, turn on the mats, and the system will work. The Wi-Fi subnet created is independent
of the classrooms network, although the teacher can connect if needed. The nodes host their own
webserver with the data from the mat buttons, which is then fetched by the receiver every
200ms, processed and displayed client side with JavaScript.
## 2.1.2 HLS Receiver
The design of the HLS system is a Raspberry Pi 2 configured and programmed as both a
router and an access point. This receiver is key to the system because it hosts the web server
and runs the web application. The Pi is configured with a wireless dongle as a network interface
that route the incoming IP addresses from the connected devices to the external internet. If
necessary, the teacher can plug an Ethernet cord into the Pi from the wall port. This allows the
teacher to browse the web as well as have the HLS web app running. If he/she ever needed to
show a video online or look up some information, the teacher still has access without
disconnecting from the application.

The process of setting up the access point on the Raspberry Pi consisted of using hostapd
Linux package which allows us to set our network interface cards (wireless dongles) as access
points and authentication servers2
. The required driver for the RTL8192cu chipset was already
installed on the Pi, so we had to configure the hostapd.conf file as seen in figure 1 of appendix
A.

Because the system is entirely set to be plug and play, the receiver must be able to find
any nodes connected in the network. There is a set of scripts that run whenever a quiz is going
to start, which run the Linux Nmap command to search the Pi’s subnet for any connected
devices. If a device’s MAC address matches the first 48 bits of the ESP8266’s manufacturer,
we know that the device is a connected HoppoRoo! Mat. This script pulls all the IP addresses
for mats into a file and is parsed whenever we search for mats to pull data from. This allows the
system to add/remove mats and assign them to different kids.

Being a webserver to host the web application, the Raspberry Pi had to also be configured
to use WSGI. WSGI is the Web Server Gateway Interface. It is a specification that describes
how a web server communicates with web applications, and how web applications can be
chained together to process one request3
.
 Configuration of the WSGI was required because we
are running a web application and we are using Apache for the webserver. Without this
configuration we could only serve static files and have no Django server functionality. The web
application will be discuss further in the next section, but being able to link the webserver and
the web application requires the configuration seen in figure 2 of Appendix A.
## 2.1.3 HLS Node
Each node on the network is a mat in the system. When a child presses on one of the
buttons the node updates the data that can be accessed by the receiver. The ESP8266 is the
brains of the mat and is an 80 MHz microcontroller SoC with an integrated TCP/IP stack and
1MB of flash memory. Each ESP has been flashed with NodeMCULua firmware which allows
us to run scripts written in Lua. To flash each node and write scripts, we can use the LuaLoader
software that can be seen in figure 34. The primary control of the ESP is a Lua script called
init.lua, which runs when the device is powered on. The script, which can be seen in figure 4,
continuously attempts to connect to the Raspberry Pi’s access point, and when it does connect,
it runs the script we configured to handle the input of the mats. This script can be seen in figure
5.

Note how only one value for a button can be set at a time. This reduces the ability to have
errors when a child steps on half a button or two buttons at once. Also note how there is a set
specific device ID that is returned with the JSON object. This allows the system to keep track
of each device, and allows the teacher to assign different devices to different students. 
