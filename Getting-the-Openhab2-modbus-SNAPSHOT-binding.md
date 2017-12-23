Uninstall old modbus binding

Edit in `/etc/openhab2/services/addons.cfg`:

`remote=true` (make sure not commented)

Copy *.jar files to `/usr/share/openhab2/addons`

Make sure *.jar files are executable: `chmod +x *.jar`

Check the log: http://hab:9001 for this:

<code>2017-12-23 10:51:26.210 [INFO ] [rt.modbus.internal.ModbusManagerImpl] - Modbus manager activated

<code>2017-12-23 10:51:26.289 [INFO ] [modbus.internal.ModbusHandlerFactory] - Setting manager: org.openhab.io.transport.modbus.internal.ModbusManagerImpl@b33386


