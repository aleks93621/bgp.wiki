# Bgp At Doors of Autonomous Systems is Simple

> This project is designed to further your knowledge of NetPractice. You simulate a network and configure it using GNS3 with docker images. BGP EVPN is based on BGP (RFC 4271) and its extensions MP-BGP (RFC4760). BGP is the routing protocol that powers the Internet. Via the MP-BGP extensions, it can be used to carry reachability information (NLRI) for various protocols (IPv4, IPv6, L3 VPN and in this case, EVPN). EVPN is a special family family for publishing information about MAC addresses and the end devices accessing them. terminal devices giving access to them. - 42

## Glossary

The following is a (hopefully) useful glossary for interacting with this project's subject matter.

### Software

#### Docker

Docker is a container virtualization service that's incredibly popular. More info is available on the [Wikipedia page](https://en.wikipedia.org/wiki/Docker_(software)).

#### GNS3

Stands for Graphical Network Simulator-3.

GNS3 allows you to emulate network devices in software. More information is available on the [GNS3 website](https://www.gns3.com/).

#### Alpine

Alpine is a 

### Terminology

#### OSI Model

Stands for Open Systems Interconnection Model.

> The Open Systems Interconnection model (OSI model) is a conceptual model that describes the universal standard of communication functions of a telecommunication system or computing system, without any regard to the system's underlying internal technology and specific protocol suites. - [Wikipedia](https://en.wikipedia.org/wiki/OSI_model)

##### Layer 3 / Network layer

This OSI layer encompasses the forwarding of network packets through a network (from source to destination). [Wikipedia page](https://en.wikipedia.org/wiki/Network_layer)

##### Layer 2 / Data Link layer

This protocol is the second level in the OSI model and refers to the protocol layer that transfers data between nodes on a network segment on the physical layer (which is considered level 1 in the OSI model). [Wikipedia page](https://en.wikipedia.org/wiki/Data_link_layer)

In this project, we use VXLAN (see below) to virtualize the level 2 communication between hosts. The hosts think they are communicating directly with layer 2 protocols even though their packets are packaged up and forwarded with layer 3 protocols.

#### AS

Stands for Autonomous System.

"An autonomous system (AS) is a collection of connected Internet Protocol (IP) routing prefixes under the control of one or more network operators on behalf of a single administrative entity or domain, that presents a common and clearly defined routing policy to the Internet." - [Wikipedia](https://en.wikipedia.org/wiki/Autonomous_system_(Internet))

In this project, we create and administer our own AS. 

#### BGP

Stands for Border Gateway Protocol.

"BGP is a standardized exterior gateway protocol designed to exchange routing and reachability information among autonomous systems (AS) on the Internet" - [Wikipedia](https://en.wikipedia.org/wiki/Border_Gateway_Protocol).

In this project, we use iBGP (Interior Border Gateway Protocol) for routing within our custom AS (Autonomous System - see above).

#### VXLAN

Stands for Virtual eXtensible LAN.

"Virtual Extensible LAN (VXLAN) is a network virtualization technology that attempts to address the scalability problems associated with large cloud computing deployments." - [Wikipedia](https://en.wikipedia.org/wiki/Virtual_Extensible_LAN).

In this project, we use VXLAN to virtualize level 2 

#### OSPFD

#### IS-IS

#### Multicast

#### EVPN

#### MPLS

#### VTEP

#### VNI

#### ICMP

## FAQs

#### Why do you use `239.1.1.1` as the multicast address in P3? 

The `239.0.0.0` to `239.255.255.255` IPs are reserved for private use multicast within an organization as per `RFC 2365`. [This Wikipedia page has more information.](https://en.wikipedia.org/wiki/Multicast_address)