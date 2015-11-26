`horst` is a small, lightweight IEEE802.11 wireless LAN analyzer with a text interface. Its basic function is similar to tcpdump, Wireshark or Kismet, but it’s much smaller and shows different, aggregated information which is not easily available from other tools. It is mainly targeted at debugging wireless LANs with a focus on ad-hoc (IBSS) mode in larger mesh networks. It can be useful to get a quick overview of what's going on on all wireless LAN channels and to identify problems.

* Shows signal (RSSI) values per station
* Calculates channel utilization (“usage”) by adding up the amount of time the packets actually occupy the medium
* “Spectrum Analyzer” shows signal levels and usage per channel
* Graphical packet history, with signal, packet type and physical rate
* Shows all stations per ESSID and the live TSF per node as it is counting
* Detects IBSS “splits” (same ESSID but different BSSID – this is a common driver problem)
* Statistics of packets/bytes per physical rate and per packet type
* Has some support for mesh protocols (OLSR and batman)
* Can filter specific packet types, source addresses or BSSIDs
* Client/server support for monitoring on remote nodes

`horst` is a Linux program and can be used on any wireless LAN monitor interface. The latest stable version is 4.2 from Oct 1 2014.


## Download

TODO, convert to GitHub


## Usage notes

With version 5.0 `horst` can automatically set the interface into monitor mode or add a monitor interface. But you can still set the interface into monitor mode manually before you start `horst` as well. With most standard Linux (mac80211) drivers you can use the `iw` command to add a monitor interface while you can continue to use the existing interface: `iw wlan0 interface add mon0 type monitor`.

Please note that while the main interface (wlan0) is connected, the wifi driver does not allow `horst` to change the channel because it would disrupt connectivity. This is one of the main FAQ on horst. If you want `horst` to be able to change channels (`horst -s` or “channel_scan” option) you need to have only monitor interfaces. This is how to set an existing interface to monitor mode and a specific channel:

```
iw wlan0 set type monitor
ifconfig wlan0 up
iw wlan0 set channel 6
```

If you need to use the deprecated WEXT interface can put the interface into monitor mode like this `iwconfig wlan0 mode monitor channel X`

Usually you have to start `horst` as root:

```
sudo horst -i mon0
```

To use the client/server mode to do remote monitoring over the network you can start a server (-q without a user interface) with

```
horst -i wlan0 -C -q
```

and connect a client with

```
horst -c IP
```

Only one client is allowed at a time.

To go straight into “Spectrum Analyzer” mode (please see the above notes about changing channels) you can start `horst` with `-s`:

Please read the man page for more details about the output and abbreviations. It should be be part of your distribution package, but you can read it in the source code locally with:

```
man -l horst.1
man -l horst.conf.5
```

## Changelog

Higher level change log. For details see commits.

**Version 5.0** (not yet released!)

* Added support for configuration file
* Renamed command line options: -C is now -N for network server mode, and -c is -n for  network client. -c is used for specifying the configuration file now.
* -x multiple commands now have to be separated by “;” instead of “:”
* Support 3 digit channel numbers (upper 5GHz band)

**Version 4.2 (1.10.2014)**

* Fixed current Usage and thruput status bars
* Added -u option for setting the upper channel limit

**Version 4.1 (26.09.2014)**

* Removed SNR and Noise, since there is no reliably way to get these on a per-packet basis. Now just work with the Signal (RSSI) values the driver reports, as that’s all we really have.
* Added -D option for full debug output
* Bugfix “signed char” for ARM platforms
* Bugfix for channel flags
* Bugfix for false IBSS split detection for APs

**Version 4.0 (01.08.2014)**

* Added 802.11n support (MCS rates, packet types)
* Added batman-adv support (v14)
* Added named pipe as control interface (-X -x)
* Added Mode filter option (-m)
* Added Packet filter option (-o)
* Add man page
* Show but otherwise ignore frames with bad FCS
* Show ESSID and WPA status for stations
* WPA and RSN parsing and display
* Improved formatting of main node list
* Review of 802.11-2012 packet types
* Improved Radiotap parsing using radiotap.org library
* Handle SIGTERM and SIGHUP
* Support compilation on Mac OSX
* More robust ESSID string handling
* Fixed parallel building
* Fixed “stack smashing” bug
* Fixed window resizing bug
* Fixed quiet mode (-q)

## Development

Please contact me if you have any problems or questions. New feature ideas, patches and feedback is always welcome. Rudimentary support for Mac OSX and other BSD clones can be achieved by compiling with make PCAP=1, but this is not tested much.

```
git clone git://br1.einfach.org/horst
```

See README.md for build instructions.

Please create GitHub issues for problem reports and support.