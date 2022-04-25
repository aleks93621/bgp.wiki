# Bgp At Doors of Autonomous Systems is Simple

This project is designed to further your knowledge of NetPractice. You
simulate a network and configure it using GNS3 with docker images.
BGP EVPN is based on BGP (RFC 4271) and its extensions MP-BGP (RFC4760). BGP
is the routing protocol that powers the Internet. Via the MP-BGP extensions, it can be
used to carry reachability information (NLRI) for various protocols
(IPv4, IPv6, L3 VPN and in this case, EVPN). EVPN is a special family
family for publishing information about MAC addresses and the end devices accessing them.
terminal devices giving access to them.

## Glossary

The following is a (hopefully) useful glossary for interacting with this project's subject matter.

#### 

## FAQs

#### Why do you use `239.1.1.1` as the multicast address in P3? 

The `239.0.0.0` to `239.255.255.255` IPs are reserved for private use multicast within an organization as per `RFC 2365`. [This Wikipedia page has more information.](https://en.wikipedia.org/wiki/Multicast_address)