---
title: CAR WG LC Status
description: 'Summary of CAR WG Last Call '
published: true
date: '2024-03-13T14:08:32.361Z'
tags: []
editor: markdown
dateCreated: '2023-07-25T13:11:40.965Z'
---

# CAR - IDR WG 
## IESG Publication information 


### Post 2nd WG LC Shepherd Reports
[Shepherd report on Editorial issues: Email](https://mailarchive.ietf.org/arch/msg/idr/de9x2kpB8bI-kojYlYOozKNArsk/)


Shepherd Report as issue lists (github)
G1- Should Fix issues: 16 [(github issue 19)](https://github.com/ietf-wg-idr/draft-ietf-idr-bgp-car/issues/19): status: fixes agreed upon, fixing in -07 
G2- IANA Issues: 1 [Github issue 20](https://github.com/ietf-wg-idr/draft-ietf-idr-bgp-car/issues/20) - status agreed upon, fixing in -07,  Early IANA review requested (3/12)
G3- Editorial Nits in Main text: Github issues [21](https://github.com/ietf-wg-idr/draft-ietf-idr-bgp-car/issues/21), [22](https://github.com/ietf-wg-idr/draft-ietf-idr-bgp-car/issues/22), 
[23](https://github.com/ietf-wg-idr/draft-ietf-idr-bgp-car/issues/23), [24](https://github.com/ietf-wg-idr/draft-ietf-idr-bgp-car/issues/24) - fixing in -07. 
G4- Editorial Nits in Appendices: Github issue [25](https://github.com/ietf-wg-idr/draft-ietf-idr-bgp-car/issues/25) -fixing in -07 
G5 - Nits (TBD) 


## 2nd WG LC Call 
version: [draft-ietf-idr-car-06](https://datatracker.ietf.org/doc/draft-ietf-idr-bgp-car/)
[initial call](https://mailarchive.ietf.org/arch/msg/idr/vnaLLq3MUuiONqfjFkpIPl9Q-Zs/)
[consensus decision]:(https://mailarchive.ietf.org/arch/msg/idr/0z4B2QfVGmmS7EI6IFjfHccd8AY/)

### Directorate Early Reviews for 2nd WG LC 
#### RTG-DIR
[draft-ietf-idr-car-05](https://datatracker.ietf.org/doc/review-ietf-idr-bgp-car-05-rtgdir-early-mcbride-2024-01-04/) by Mike McBride - status: has nits 

#### OPS-DIR 
missing

#### SEC-DIR 
[draft-ietf-idr-car-05](https://datatracker.ietf.org/doc/review-ietf-idr-bgp-car-05-secdir-early-nir-2023-12-19/) by Yoav Nir - status: has nits 
#### TSV-DIR 
[draft-ietf-idr-car-05](https://datatracker.ietf.org/doc/review-ietf-idr-bgp-car-05-tsvart-early-trammell-2024-01-16/) by Brian Trammel - status on the right track. 

## CAR 1st WG LC (for -02) 
version: draft-ietf-idr-bgp-car-02 
### IDR 1st WG LC Call 
[Link to email call](https://mailarchive.ietf.org/arch/msg/idr/_6wv8MYHgMESkH3ZjVlzn14KYy8/)
Status: [Non-Consensus](https://mailarchive.ietf.org/arch/msg/idr/2mPRIH98LYjrnZ1t4USVij_qzKs/)

### Shepherd Report 
list of issues:  [car-wg-lc-track-v7.pdf](/idr/car-wg-lc-track-v7.pdf)
Shepherd's report on issues:  [car-shepherd-report](/idr/idr-shepherd-car-wglc-q1-issues-v3.pdf)

### Directorate Reviews 
#### RTG-DIR Review -draft-ietf-idr-bgp-car-02 
[email-RTG-DIR](https://mailarchive.ietf.org/arch/msg/idr/0X_q_e09ejtb0NZQ25smUrklwmQ/)
Reviewer: Ben Niven-Jenkins status: Has Issues
action item: Needs short overview in section 1 before leaping into terminology

#### OPS-DIR Review - draft-ietf-idr-bgp-car-02 
[mail-OPS-DIR](https://mailarchive.ietf.org/arch/msg/idr/4SgOciKKtA9nap1M-f6eHRKNtWc/)draft-Reviewer: Yingzhen Qu) - status: has issues 

Raised issues on 
1) amount of abbreviations without explanation 
2) In this draft, it says E is globally unique, which makes E-C in that order unique.  Can this be explained. 
3) Why the type 2 NLRI for IP Prefix was needed. 
4) dependency on the progression of draft-ietf-hr-spring-intentaware-routing-using-color? 
5) Needing an operations section      
6) Several Editorial issues (see list in email). 

### Open issues from 1st WG LC on Mail list 
1. CAR WGLC Q1 - Logic behind sections 9 and 10 in CAR 
  issues involved: 
    1-1) is this a ideology change? 
    1-2) Why add IP prefix (section 10) 
    1-3) Clarify the Support of IP Prefix in AFI/SAFI sections, 
    1-4) Are there security concerns?
    1-5) Clarify the Procedures in sections 8-10
    1-6) Relationship among multiple drafts for SRv6 
    1-7) Use of CAR SAFI and VPN CAR SAFI for transport
    1-8) Use of CAR SAFI and VPN CAR SAFI for Service Families 

Action items involve: Revisions of sections 2, 3, 8, 9, 10, and 13. 

 2. CAR-WGLC-Q-2: Inter-domain Intent-Aware Routing 
  Why do we not have 1 solution after 2 years? 
  Action item: IDR WG shepherd will make selection in September. 
 
 ## Open Issues from Adoption call  
 ### CAR specific issues from Adoption  
 1. F3-CAR-Issue-1: Appendix A.7 
 2. F3-CAR-Issue-2: BGP-CAR Consensus on need for resolution schemes
 3. 33-CAR-Issue-3: Handling of LCM and Extended Communities
 4. F3-CAR-Issue-4: CAR Routing in Color Domains for Anycast EP
 5. F3-CAR-Issue-5: BGP Update packing. 

### detailed report on WG LC email
[car-wg-lc-track-v6.pdf](/idr/idr/car-wg-lc-track-v6.pdf)


### WG issues from Adoption 
1. F3-WG-Issue-3 - Key operational Issues
status: awaiting Jeff Haas review

2. F3-WG-Issue-4 - Intent at Service Level 
status: awaiting Ketan's review

3. F3-WG-Issue-5 Technology BGP-CT and BGP-CAR based on 
status: Awaiting Jeffrey Zhang's review 

4. F3-Wg-Issue-6: Benefit of Route Targets
status: Awaiting discussion on list after CAR's 
addition of VPN CAR (with RDs)

5. F3-WG-Issue-7: Compatibility of BGP-CT and BGP-CAR to SR-PCE
status: awaiting confirmation of Shraddha Hedge 

6. F3-WG-Issue-8: Scaling 
status: awaiting review by Jeff Haas 

## Implementation

draft-ietf-bgp-car-02 - has only 1 implementation of the type 2 NLRI.  



