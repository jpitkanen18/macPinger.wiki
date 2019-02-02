# Welcome to the macPinger wiki!

Here you'll find the instructions on how to use macPinger and and information about the development

macPinger, as the name implies, is only available on macOS

**macPinger will NOT work or build on any other platform**

## Building

_Note: I'm trying to release a prebuilt app package but as of now I haven't been able to due to me not being enrolled in the Apple Developer Program_

Clone the project to your computer:
```
git clone https://github.com/jpitkanen18/macPinger
```

Then build the project normally on your Mac from Xcode

**Remember to open the _macPinger{VERSION-NUMBER}.xcworkspace_ not the _macPinger.xcodeproj_ 
as the Xcode _project_ doesn't include the pods but the _workspace_ does**

## Functionality
### Main windows
<img align="right" width="223" height="269" src="https://cl.ly/1cefc5ec7697/Screenshot%202019-02-02%20at%2017.25.06.png">macPinger by default allows you to ping Google, GitHub and Apple and will show if the corresponding server is online

### Preferences
<img align="right" width="240" height="135" src="https://cl.ly/3cec271fec0a/Screenshot%202019-02-02%20at%2017.21.31.png">In the preferences window you can change the address which to ping and also the name of the server