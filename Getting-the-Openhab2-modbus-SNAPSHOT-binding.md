In the openhabian command prompt create a working dir for the snapshot:

`cd ~`

`mkdir OH2modbus`

`cd OH2modbus`

Clone the snapshot branch:

`git clone -b modbus-openhab2-native-binding https://github.com/ssalonen/openhab2-addons.git`

Move down:

`cd openhab2-addons/addons/binding/`

Create the jar:

`jar cf org.openhab.binding.modbus.jar org.openhab.binding.modbus`

`cd ../io`

`jar cf org.openhab.io.transport.modbus.jar org.openhab.io.transport.modbus`
