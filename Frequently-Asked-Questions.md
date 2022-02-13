# Frequently Asked Questions

## Errors

### HWOL-4001

```
An error occured while trying to start, wake or shut down the device
```


This family of errors are thrown when a command failed to either start, wake or shut a device down. As homebridge-wol simply runs the provided command in the default shell of the system, this error has nothing to do with the operation of homebridge-wol itself.

In general this means that if you can run the command yourself in a terminal as the same user running Homebridge, then the command will work the same with homebridge-wol.

#### Troubleshooting

Follow [the documentation](https://github.com/AlexGustafsson/homebridge-wol#configuration) to enable debug logs and watch the logs as you repeat the actions leading to the error being thrown. This will now log the exact error that homebridge-wol receives from the shell, which is also the exact same error you should see if you run the command for yourself.

If you don't know what to make of the error, try to search for some keywords online, ask a question about it on a site such as [http://superuser.com](http://superuser.com). You can also open up a discussion about it under this project by visiting this page: [https://github.com/AlexGustafsson/homebridge-wol/discussions](https://github.com/AlexGustafsson/homebridge-wol/discussions).

#### Example logs

```
[1/29/2022, 9:18:00 PM] [Basement PC] [NetworkDevice] HWOL-4001 An error occurred while trying to start the device. This is most likely not an issue with homebridge-wol itself. For more information see https://github.com/AlexGustafsson/homebridge-wol/wiki/Frequently-Asked-Questions#hwol-4001
```

```
[1/29/2022, 9:18:00 PM] [Basement PC] [NetworkDevice] HWOL-4001 An error occurred while trying to wake the device. This is most likely not an issue with homebridge-wol itself. For more information see https://github.com/AlexGustafsson/homebridge-wol/wiki/Frequently-Asked-Questions#hwol-4001
```

```
[1/29/2022, 9:18:00 PM] [Basement PC] [NetworkDevice] HWOL-4001 An error occurred while trying to shut down the device. This is most likely not an issue with homebridge-wol itself. For more information see https://github.com/AlexGustafsson/homebridge-wol/wiki/Frequently-Asked-Questions#hwol-4001
[1/29/2022, 9:18:00 PM] [PC] [NetworkDevice] Error: Command failed: ssh -o StrictHostKeyChecking=no -i /homebridge/id_rsa user@192.168.0.187 shutdown /s
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@ WARNING: UNPROTECTED PRIVATE KEY FILE! @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
Permissions 0644 for '/homebridge/id_rsa' are too open.
It is required that your private key files are NOT accessible by others.
This private key will be ignored.
Load key "/homebridge/id_rsa": bad permissions
Permission denied, please try again.
Permission denied, please try again.
user@192.168.0.187: Permission denied (publickey,password,keyboard-interactive).
```