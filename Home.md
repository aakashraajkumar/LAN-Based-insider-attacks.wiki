## DNS SPOOFING USING ARP CACHE POISONING

The manipulation of the DNS response allows the attacker to redirect the victim's traffic to any website or web page of their choice. Once the victim's traffic is redirected to the attacker's website, the attacker can then perform various malicious activities, such as stealing login credentials, injecting malware, or intercepting sensitive data.

There are some changes to be made in the `etter.dns` file

![dns spoof1](https://github.com/aakashraajkumar/LAN-Based-insider-attacks/assets/73184652/6299730c-3bae-4980-9c35-5aae8d73dbca)

change the id in `etter.conf` file to 0

![dns spoof2](https://github.com/aakashraajkumar/LAN-Based-insider-attacks/assets/73184652/5be5694a-5f0f-4898-8045-1770bac9d4a6)

Uncomment the following lines in `etter.conf` file

![dns spoof3](https://github.com/aakashraajkumar/LAN-Based-insider-attacks/assets/73184652/d5120eb5-ea4f-4a13-a4fa-48ce9d07ebde)

open ettercap and scan for hosts.

![dns spoof4](https://github.com/aakashraajkumar/LAN-Based-insider-attacks/assets/73184652/c88eb9a5-3e34-4375-8b14-89f8ffd13b67)

Add victim ip as target 1 and gateway to target2

![dns spoof5](https://github.com/aakashraajkumar/LAN-Based-insider-attacks/assets/73184652/84f19093-1fb3-4599-8ef7-62b02019e8bf)

Go to MITM and start ARP poisoning and initiate dns spoofing in plugins.

![dns spoof6](https://github.com/aakashraajkumar/LAN-Based-insider-attacks/assets/73184652/6719fcb3-bc27-48c6-9d59-6f123ef9e14a)

![dns spoof7](https://github.com/aakashraajkumar/LAN-Based-insider-attacks/assets/73184652/e93db08d-8e77-485b-8538-64572bd118d3)


Now when we make the dns request for the domain mentioned in the etter.dns. server will redirect the victim to the ip mentioned there.

![dns-spoof ans](https://github.com/aakashraajkumar/LAN-Based-insider-attacks/assets/73184652/9d84dcea-456b-4977-b5d5-a26e603e8773)



## DOS attack using ARP poisoning

This attack is used to flood a target system or network with an overwhelming amount of traffic to disrupt the normal functioning of the system or network. The purpose of this attack is to make the target system or network unavailable to legitimate users. The large amount of network could be http  requests or dns request and etc..

The procedure follows the same as dns spoofing except the `etter.dns` and `etter.conf` part.

![dos-attack1](https://github.com/aakashraajkumar/LAN-Based-insider-attacks/assets/73184652/740dbc99-03cd-40da-9cf3-7cfc5bf2e7d7)

Here we need to enter the victim's ip who we are about to target and perfom attack.

![dos-attack2](https://github.com/aakashraajkumar/LAN-Based-insider-attacks/assets/73184652/861a6c38-975b-4408-852f-fcd7242cbe6f)

then we need to enter an unused IP to cover our identity. It will be the IP number seen by the victim.

![dos-attack](https://github.com/aakashraajkumar/LAN-Based-insider-attacks/assets/73184652/86258b57-2087-4291-9228-31fcdfcf69b9)

