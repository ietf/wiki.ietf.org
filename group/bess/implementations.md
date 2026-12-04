---
title: Protocol Implementation Reports
description: ''
published: true
date: '2026-09-09T07:43:19.539Z'
tags: []
editor: visual
dateCreated: '2026-09-09T03:17:05.464Z'
---

# Implementations of draft-ietf-bess-ebgp-dmz

Last verified: 2026-09-07

## Scope

This report covers implementations that cumulatively regenerate the BGP Link Bandwidth Extended Community when advertising a route with a changed next hop.

The relevant layer is the Link Bandwidth Extended Community carried in the BGP Extended Communities path attribute. The cumulative calculation is performed by the advertising BGP speaker before the route is placed in Adj-RIB-Out. The receiver continues to interpret the resulting scalar as bandwidth available through the advertised next hop.

## Independently implemented BGP stacks

| Implementation | Verified version | Status | Documented behavior | References |
| --- | --- | --- | --- | --- |
| FRRouting (FRR) | 10.6 | Documented | Sums the Link Bandwidth values of installed multipaths when regenerating the community for a next-hop-changing advertisement. The current source does not show automatic discovery of local interface bandwidth or the optional per-path `MIN(local-link-bandwidth, received-bandwidth)` calculation. | [FRR documentation](https://docs.frrouting.org/en/stable-10.6/bgp.html#weighted-ecmp-using-bgp-link-bandwidth), [multipath aggregation source](https://github.com/FRRouting/frr/blob/c8efb33af96f9f1220d0fdda6ac049f9126edd6f/bgpd/bgp_mpath.c#L440-L569), [next-hop-change processing](https://github.com/FRRouting/frr/blob/c8efb33af96f9f1220d0fdda6ac049f9126edd6f/bgpd/bgp_route.c#L3093-L3122) |
| Arista EOS | 4.36.2F | Documented | `send-community link-bandwidth aggregate` advertises the sum of the Link Bandwidth values associated with the routes contributing to the multipath set. It advertises `MIN(SUM(received link-bandwidth values), bandwidth toward the advertising peer).`The `divide` alternative partitions cumulative bandwidth among advertisements. | [EOS BGP manual](https://www.arista.com/en/um-eos/eos-border-gateway-protocol-bgp?tmpl=component), [Link Bandwidth feature documentation](https://www.arista.com/en/support/toi/tag/link-bandwidth) |
| Cisco IOS XR | 6.0 and later; verified in 7.9.x and 25.x documentation | Documented | `ebgp-send-extcommunity-dmz cumulative` advertises the sum of the Link Bandwidth values of the egress multipaths. Current releases also document automatic aggregation under specified next-hop-self and policy conditions. | [IOS XR 7.9 documentation](https://www.cisco.com/c/en/us/td/docs/iosxr/ncs5500/bgp/79x/b-bgp-cg-ncs5500-79x/implementing-bgp.html), [ASR 9000 25.x documentation](https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/25xx/routing/configuration/guide/b-routing-cg-asr9000-25xx/implementing-bgp.html), [command history](https://www.cisco.com/c/en/us/td/docs/iosxr/ncs5000/bgp/b-ncs5000-bgp-cli-reference/b-ncs5000-bgp-cli-reference_chapter_01.html) |
| Cisco NX-OS | 10.5(1)F and later | Documented | `link-bandwidth cumulative` advertises `MIN(SUM(received link-bandwidth values), bandwidth toward the advertising peer)`. This is cumulative aggregation with a local peer-link cap. | [Nexus 9000 NX-OS BGP documentation](https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/105x/unicast-routing-configuration/cisco-nexus-9000-series-nx-os-unicast-routing-configuration-guide/m-n9k-configuring-advanced-bgp-102x.html) |
| Juniper Junos OS and Junos OS Evolved | 17.4R1 and later | Documented | `aggregate-bandwidth` advertises the sum of the Link Bandwidth values associated with multipaths. `limit-bandwidth` can cap the advertised aggregate. | [Junos BGP load-balancing documentation](https://www.juniper.net/documentation/us/en/software/junos/bgp/topics/topic-map/load-balancing-bgp-session.html), [Junos 24.2 release documentation](https://www.juniper.net/documentation/us/en/software/junos/release-notes/24.2/junos-release-notes-24.2r1/topics/new-features/feature-descriptions/routing-protocols-8.html) |
| Nokia SR OS | Verified in 24.7 documentation | Documented | `aggregate-used-paths` sums the Link Bandwidth values of the multipaths actually used for forwarding when a route is re-advertised with next-hop-self. | [SR OS BGP documentation](https://documentation.nokia.com/sr/24-7/7750-sr/books/unicast-routing-protocols/bgp-unicast-routing-protocols.html), [command reference](https://documentation.nokia.com/sr/22-10/books/MD-CLI%20Command%20Reference%20Guide/router-router_0.html) |
| Nokia SR Linux | Verified in 25.10 documentation | Documented | `link-bandwidth aggregate-used-paths true` sums the Link Bandwidth values of used multipaths when advertising the route with next-hop-self. | [SR Linux 25.10 BGP documentation](https://documentation.nokia.com/srlinux/25-10/books/routing-protocols/bgp.html), [SR Linux 26.3 BGP documentation](https://documentation.nokia.com/srlinux/26-3/books/routing-protocols/bgp.html) |

## FRR-derived product implementations

These products expose or deploy the FRR implementation. They are useful deployment evidence but should not be counted as separate protocol-code implementations unless the vendor identifies independent cumulative-processing code.

| Product | Verified version | Status | Evidence | References |
| --- | --- | --- | --- | --- |
| NVIDIA Cumulus Linux | 5.18; worked example in 5.2 | FRR-derived | Supports `cumulative` and `num-multipaths`. The worked example shows four contributing paths with values `2, 2, 1, 1` being advertised as an aggregate value of `6`. | [Cumulus Linux 5.18 documentation](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-518/Layer-3/Routing/BGP-Weighted-Equal-Cost-Multipath/), [Cumulus Linux 5.2 cumulative example](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-52/Layer-3/Routing/Unequal-Cost-Multipath/), [NVUE route-policy reference](https://docs.nvidia.com/networking-ethernet-software/nvue-reference/Set-and-Unset-Commands/Router-Policy/) |
| SONiC | Current FRR-based distribution | FRR-derived | The implementation was reported to BESS as available in SONiC/FRR. Current SONiC configuration templates expose FRR weighted-ECMP configuration. | [IETF implementation statement](https://mailarchive.ietf.org/arch/msg/bess/BDGciUaRn6VnvBLyoNF9YP9HbM8/), [SONiC FRR configuration template](https://github.com/sonic-net/sonic-buildimage/blob/master/dockers/docker-fpm-frr/frr/bgpd/wcmp/bgpd.wcmp.conf.j2), [SONiC configuration model](https://github.com/sonic-net/sonic-buildimage/blob/master/src/sonic-yang-models/doc/Configuration.md) |
| VyOS | 1.4 | FRR-derived | Exposes `cumulative` and `num-multipaths` as Link Bandwidth Extended Community policy values. The underlying BGP implementation is FRR. | [VyOS route-map documentation](https://docs.vyos.io/en/1.4/configuration/policy/route-map.html) |

## Partial or related implementations

| Implementation | Verified version | Status | Publicly documented behavior | References |
| --- | --- | --- | --- | --- |
| Huawei CloudEngine VRP | V200R024C00 | Partial | `apply extcommunity bandwidth aggregate` sums upstream bandwidth and optionally limits the result. The public documentation does not establish the complete wire format, next-hop-change trigger, or interoperability behavior required to claim full eBGP-DMZ implementation. | [Huawei routing-policy command reference](https://info.support.huawei.com/enterprise/en/doc/EDOC1100420140/26892fde/routing-policy-configuration-commands) |
| H3C Comware | Current public configuration guide | Partial | Supports Link Bandwidth advertisement and, in one Add-Path mode, advertises the total bandwidth of the UCMP set on the single advertised route. The documentation also says that a received Link Bandwidth community is removed when the next hop changes; therefore, this is not documented as general eBGP-DMZ cumulative regeneration. | [H3C BGP configuration guide](https://www.h3c.com/en/Support/Resource_Center/EN/Home/Public/00-Public/Technical_Documents/Configure___Deploy/Configuration_Guides/H3C_CG-29706/05/202511/2685280_294551_0.htm) |

## Interpretation note

Public documentation establishes several interoperable implementations of cumulative `SUM` processing and, in some products, a cap on the resulting aggregate. Except where stated above, it does not establish implementation of the optional per-path calculation:

`contributing-bandwidth_i = MIN(local-link-bandwidth_i, received-bandwidth_i)`

followed by:

`advertised-bandwidth = SUM(contributing-bandwidth_i)`

Accordingly, the table distinguishes documented cumulative aggregation from complete implementation of every processing option described by draft-ietf-bess-ebgp-dmz.
