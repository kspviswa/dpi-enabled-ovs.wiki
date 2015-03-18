# Libprotoident - opensource DPI framework (tools & API)

***

The first segment of this **Proof Of Concept (POC)** was planned with `SNORT` as its DPI engine.
But there are some operational difficulties in integrating SNORT with MySQL. Unfortunately, snort-mysql package itself disappeared in latest apt-get sources.

While we managed to pull the show with SNORT and hand-coded MySQL bindings, it was pretty obvious to think, that SNORT was a No-GO when it comes to integrating DPI with OVS.

The immediate solution was to embrace `libprotoident`. This is a research project and is available here : [https://github.com/wanduow/libprotoident](libprotoident).

`libprotoident` is dependent on `libtrace` (a sniffer which depends on `flex` & `bison`) and optionally depends on `libflowmanager` to organize flows (especially when you want to come up with protoident like tools).

So.. these commands might come handy for you...

`sudo apt-get install build-essential`

`sudo apt-get install libtool`

`sudo apt-get install byacc flex`

Then proceed to download / clone the github repos of `libprotoident` `libtrace` & `libflowmanager`.
Hit `bootstrap.sh`, followed by `configure`, `make` & `make install`.

By default, all the executables / libraries should be placed in `/usr/local/`. Should you wish to move to someother directory, please specify the dir during `configure` time.

Next have some good reading on [libtrace tutorials](https://github.com/wanduow/libtrace/wiki/Tutorial)

Be default, libprotoident is built with sample tools, where `lpi_protoident` is my favourite.
The syntax is simple [only after understanding libtrace, libprotoident was sounded to be simple for me :-) ].

`lpi_protoident <input libtrace URI>`

Eg `sudo ./lpi_protoident int:eth0` will sniff all the packets incoming / outgoing eth0 interface and dump the analytics in std out. 

In my testing machine, the output was,

`HTTP_Tunnel 10.203.116.16 172.30.15.145 80 37340 6 1426776173.887 5802 2512 48545450 HTTP 39 434f4e4e CONN 258 
HTTP_Tunnel 10.203.116.16 172.30.15.145 80 37339 6 1426776147.737 781 2037 48545450 HTTP 39 434f4e4e CONN 284 
HTTP_Tunnel 10.203.116.16 172.30.15.145 80 37343 6 1426776221.373 3989 1397 48545450 HTTP 39 434f4e4e CONN 280 
HTTP_Tunnel 10.203.116.16 172.30.15.145 80 37344 6 1426776221.374 5535 1397 48545450 HTTP 39 434f4e4e CONN 280 
HTTP_Tunnel 10.203.116.16 172.30.15.145 80 37342 6 1426776221.373 5871 1397 48545450 HTTP 39 434f4e4e CONN 280 
HTTP_Tunnel 10.203.116.16 172.30.15.145 80 37341 6 1426776221.372 5898 1397 48545450 HTTP 39 434f4e4e CONN 280 
HTTP_Tunnel 10.203.116.16 172.30.15.145 80 37345 6 1426776221.375 4920 1397 48545450 HTTP 39 434f4e4e CONN 280  
mDNS ff02::fb fe80::219:b9ff:fe0e:53cb 5353 5353 17 1426776384.984 39 0 00000000 .... 39 00000000 .... 0 
mDNS 224.0.0.251 172.30.15.145 5353 5353 17 1426776384.984 39 0 00000000 .... 39 00000000 .... 0 
`

Which you can easily map with,

	 * Application protocol (as reported by libprotoident)
	 * IP address of the first endpoint
	 * IP address of the second endpoint
	 * Port used by the first endpoint
	 * Port used by the second endpoint
	 * Transport protocol (6 = TCP, 17 = UDP)
	 * Unix timestamp when the flow began
	 * Total bytes sent from first endpoint to second endpoint
	 * Total bytes sent from second endpoint to first endpoint
	 * First four bytes of payload sent from first endpoint (in hex)
	 * First four bytes of payload sent from first endpoint (ASCII)
	 * Size of first payload-bearing packet sent from first endpoint
	 * First four bytes of payload sent from second endpoint (in hex)
	 * First four bytes of payload sent from second endpoint (ASCII)
	 * Size of first payload-bearing packet sent from second endpoint

This is nothing but first step, in brnging in a backup for SNORT. The next logical step would be to come up with a opaque interface, adhering to `libprotoident` API and integrate with `ovs` directly.

Watch out for this space soon.....