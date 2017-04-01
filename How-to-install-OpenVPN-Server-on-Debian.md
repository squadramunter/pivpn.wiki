Do you even thought about the security of you're desktop environment?

OpenVPN is an VPN tunnel that connects the user to the server running OpenVPN Server.

when the connection is established, you have access to a private external ip. (WAN)

you're local ip should be something in the range off 10.8.0.0

i know there are a lot off people who don't have the time to setup this vpn server and thank god there are people that makes autonomous scripts that can setup an vpn server in 5 minutes.

First off all i give my credits to PiVPN. that organisation makes it pretty easy to setup a simple vpn server on raspberry pi and ubuntu. but now i want to make this also possible for other distrobutions and i removed the system check function to just install this script. Note that this installation script only works on Debian Linux!

i name the user client, because there is no user for the setup available.

sudo apt-get update && apt-get install curl
curl -L https://dl.squadrasec.nl/openvpn-setup | bash
        
now you need to reboot the linux server / computer to setup the profile on the next step.

when you have installed this you might want to add this openvpn connection on a linux or windows computer.

Now we need to setup an ovpn profile to perform the connection.

pivpn -a [nopass]
        
for this example i am using the username client.

normally the ovpn file stays in client/openvpn/ovpns (replace client with the username that you choose during the installation)

now you should copy this file to you're computer and place this for linux in:

note that you need to copy this file before going to the next step.


cp -R *.ovpn /etc/openvpn/ 

now cd into the openvpn directory with this command:


cd /etc/openvpn/ 

now rename the ovpn you copied with this command:


find . -name "*.ovpn" -exec bash -c 'mv "$1" "${1%.ovpn}".conf' - '{}' \; 

if you want to make this openvpn connects when the user is logged in then you use this command:


sudo systemctl enable openvpn@client 

now we need to reboot you're computer in order to use the openvpn connection:


sudo reboot 

now the openvpn connection will be automatically established and you are connected to the internet.

-SquadraMunter