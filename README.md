# HelloPlugin
A simple Spigot plugin for Minecraft servers.
This plugin is for learning and demonstration purposes.

Features
	•	Logs a message when the server starts and stops.
	•	Provides a basic /hello command.

Commands
	•	/hello → Displays “Hello from the plugin!” in chat.

Installation
	1.	Download the plugin JAR from the releases or build it using IntelliJ IDEA.
	2.	Place the JAR file into your Minecraft server’s plugins folder.
	3.	Start or restart your server.

Requirements
	•	Minecraft Server: Spigot 1.19.4
	•	Java: 17 or later

Files
	•	HelloPlugin.java → Main plugin code
	•	plugin.yml → Plugin configuration file

Example plugin.yml     
name: HelloPlugin
main: com.vinay.helloplugin.HelloPlugin
version: 1.0
api-version: 1.19

Update README.md
commands:
  hello:
    description: Say hello
