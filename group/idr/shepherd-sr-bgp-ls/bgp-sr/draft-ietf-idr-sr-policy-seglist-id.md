---
title: Shepherd Reviews for draft-ietf-idr-sr-policy-seglist-id
description: Shepherd  draft-ietf-idr-sr-policy-seglist-id
published: true
date: '2026-12-04T01:21:36.638Z'
tags: []
editor: markdown
dateCreated: '2025-02-25T01:55:41.779Z'
---

# Shepherd reviews for draft-ietf-idr-sr-policy-seglist-id

## Summary 
**draft:**  [draft-ietf-idr-sr-policy-seglist-id](https://datatracker.ietf.org/doc/html/draft-ietf-idr-sr-policy-seglist-id) 
**Type:** Proposed Standard
**Spring:** Segment list [RFC9256](https://datatracker.ietf.org/doc/rfc9256/) 
**current revision:** -11
**status:** WG LC (5/10/2026 to 5/31/2026)
**adopted:** 11/6/2024 
**current version:** -11 (published 6/8/2026) 
**Early Allocation**: yes, -06 revision (11/2 to 11/17/2025)    
**implementations:** H3C and ZTE (2 implementations) 
**bgp-ls draft:** [RFc9857](https://datatracker.ietf.org/doc/rfc9857/) - queries for segment list identifier as part of section 4.7.4 

## Revision -11
**status**: Added changes to address SECDIR review. 
Awaiting AD review 

## Revision -10
**status**: Added Cross-WG section. ready for WG LC (5/10/2026 to 5/31/2026) 

## Revision -08 and -09 
**status**: WG LC IPR Call done (1/5 to 1/12), Spring check below, 
**key point**: Segment list ID - stated as local to CP scope (see section 2.1) 

### Spring check
**Spring list:** [Discussion thread](https://mailarchive.ietf.org/arch/msg/spring/JVzsniFIj3sSQ93HT4Sl4fbJDpE/)

There are two different view points on Segment list from Spring 
#### Bound to a CP 
- Segment list [RFC9256](https://datatracker.ietf.org/doc/rfc9256/)
- Spring does not specifically indicate segment list as part of the candidate route sent,
#### Non-bound to CP 
[non-bound to CP](https://mailarchive.ietf.org/arch/msg/spring/IT-klM7oFwk74izlKhgI7D2Toxs/)


#### PCE concepts - path id for setting and reporting
- PCE in [draft-ietf-pce-multipath-20](https://datatracker.ietf.org/doc/draft-ietf-pce-multipath/)
in section 4.2 has the concept of a path id for pce, and it indicates that when the LSP is an SR Policy Candidate Path, the Paths within that LSP are the Segment Lists.

### Chanes between -06 and -08: 
- removed PCE list, 
- Added link to BGP-LS

### Next steps for IDR Shepherd prior to WG LC: 
1) At IETF-125 verify - Spring conceptual support for segment list id 
2) Add authors to add back in the link to PCE concepts in -09, 
3) WG LC of document 


## Revision -06 
**status:** -04 is ready for early allocation.  AD ask for specific request instead of bundled requests. 
**draft**: https://www.ietf.org/archive/id/draft-ietf-idr-sr-policy-seglist-id-06.txt
**email:** https://mailarchive.ietf.org/arch/msg/idr/PzWso9VdqSJE_sE3F71rrPp85Qk/

## Revision -04 
**status:** -04 is ready for early allocation 
**email:** https://mailarchive.ietf.org/arch/msg/idr/Me5erFR0TjMypo9uEnxjYQz_eEY/

### Resolution of Technical issues from -02 review
- Revision -03, Issue-1: resolved in -04 in section 3 
- Revision -03, Issue-2 resolved in -04 in section 2 


## Revision -03 
**status:**  Needs -04 revision to resolve technical issues from -02 
**email:** https://mailarchive.ietf.org/arch/msg/idr/ZoOmSG_E48FiW-e5GsW4_bWd4hs/


### Review of Issues from -02 Shepherd Review 
Technical issues resolved: #1 resolved,  #2 partially resolved 

### Technical issues in -03 
#### Issue 1: Security section 

> [!NOTE]
>  old text:/   The security requirements and mechanisms 
> described in[ draft-ietf-idr-sr-policy-safi] also apply to this document./ 

  
Problem: You have added critical information to 
[draft-ietf-idr-sr-policy-safi] regarding 
seglist-id to the SR Policy information.  You need 
to discuss how to protect the critical information in 
seglist-id.  

#### Issue 2: See the TEA template for Sub-TLV

Please see that you are filling out all the Sub-TLV 
template from https://wiki.ietf.org/group/idr/TEA-templates/SubTLV

Here's what I think you need to add: 
1. What tunnel types this subTLV can go in 
2. Does this subTLV play a part in validation of the TLV
3. Can this there be two Sub-TLV in a single TLV? 
4.  Do you need a management section?  (BGP-LS or NETCONF reference)? 


## Revision -02 
**draft:**  [draft-ietf-idr-sr-policy-seglist-id-02](https://datatracker.ietf.org/doc/html/draft-ietf-idr-sr-policy-seglist-id-02) 
Status: WG draft 
implementations: unknown 
allocation status: preliminary (upcoming issue)
WG LC status: unknown 

### Technical issues 

Comment: Thank you for a carefully written document. 

#### Issue 1: Section 2.0, last paragraph, Please provide a reference in [draft-ietf-pce-multipath] 

> [!NOTE]
> old text:/
>    When signaling SR Policy by PCEP [I-D.ietf-pce-multipath], a segment
>    list is identified by "Path ID", which is a 4-octet identifier. In
>    this document, the segment list identifier is also represented using
>    a 4-octet ID./

   
> [!NOTE]
>  new test:/
>     When signaling SR Policy by PCEP [I-D.ietf-pce-multipath] (see section 5.2),
> 	a segment list is identified by "Path ID", which is a 4-octet identifier. In
>     this document, the segment list identifier is also represented using
>     a 4-octet ID./


##### Issue-2: Security Section, Please enhance the security section 
Security section should refer to security section in 
[draft-ietf-idr-sr-policy-safi]. It is important to reference:

a) operates in trusted environment (as draft-ietf-idr-sr-policy-safi)
b) Operators must a Segment ID for a segment is critical piece of 
information about critical infrastructure.  Care must be take 
with distribution of information.

