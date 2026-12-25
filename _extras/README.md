# Extras

## Debugging & UPnP Discovery

To discover UPnP/DLNA devices on your local network or inspect their services and actions during development, check out the companion tool [https://github.com/cvdlinden/upnp-explorer](https://github.com/cvdlinden/upnp-explorer).

The _extras folder will be deprecated in due time!

## Also see

* [A Node implementation of a UPnP Explorer (using SSDP to discover your devices on your network)](https://github.com/cvdlinden/upnp-explorer)
* [Exploring the HTTP API for WiiM products](https://github.com/cvdlinden/wiim-httpapi)

---

This folder contains some extras. Not required for the server or client.

Before executing the scripts you need to do an ``npm install`` in this folder!

## SSDP discovery

```powershell
node test-ssdp.js
```

This script will test SSDP discovery.

It will try and find all UPnP devices on the current network. Not only MediaRenderers.  
It will output all found devices to a devices.csv file (; separated).

## Device information over UPnP

```powershell
node test-device-desc.js
```

This script will try and find all services and their description of the device.

Replace the client URI with any found URI from discovery. It will then try and find any sensible information about the device.

Output will only be shown in the console/terminal.
