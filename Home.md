Welcome to the raspVMC wiki!

Interface to StorkAir/Zendher Ventilation units.

A raspberry pi is connected to the Ventilation unit via the unit serial interface.

On the Pi a server attaches the serial device connecting the unit and provides connectivity to TCP connecting clients.

Using socat, usual clients such as fhem or confosense units can now connect to the unit at the same, the server will process the requests form the client sequentially and pass back the unit responses.

A web page is provided to control the speed of the unit, reset the filter counter and change the confort tempearature.

The first release was based on direct serial device access.
The second release was based on client queues in a server but eventually got out of sync.
The third release has a single queue for all the client's request, and processes these requests sequentially. When response is recevied from the ventilation unit it is sent back to the client and the next request is processed.

The server has a telnet port for to change internal variable.

Clients make use of a python library.
Cgi scripts are provided, used to feed a web page with data fetched from the ventilation unit (data is returned in json format).
