# L-CAS Instructions

1. get your user set up by [Marc](mailto:marc@hanheide.net), this will be zip file named something like `lcas-USERNAME-194.80.55.142.zip`
1. install openvpn on your machine. For Linux:
    1. `sudo apt-get update`
    1. `sudo apt-get -y install network-manager-openvpn-gnome` (or whatever network manager you use, but install openvpn client)
    1. `sudo apt-get install network-manager-openvpn-gnome`
1. Configure OpenVPN Client:
    1. unzip the client package: e.g. `unzip -d ~/lcas-openvpn lcas-USERNAME-194.80.55.142.zip`
    1. open "VPN Connections -> Configure VPN" in network-manager GUI
    1. click "Add"
    1. choose "Import a saved VPN configuration", then "Create"
    1. choose the file `~/lcas-openvpn/lcas-USERNAME.ovpn` (or similar)
    1. under "IP setting -> Routes" choose to only use the connection for resources on this network
1. Whenever you need it, initiate the VPN connection by clicking "VPN Connections -> NAME" in network-manager (after a while small padlock should appear)

_note:_ You may have to restart the network-manager thing before the VPN connection appears.

For OSX, I recommend [tunnelblick](https://tunnelblick.net/), for Windows, help yourself.