---
title: Shepherd Reviews for draft-ietf-idr-sr-policy-metric
description: Shepherd draft-ietf-idr-sr-policy-metric
published: true
date: '2026-12-04T01:21:36.090Z'
tags: []
editor: markdown
dateCreated: '2025-02-24T21:07:32.555Z'
---

# Shepherd reviews for draft-ietf-idr-sr-policy-metric


## Summary 
**draft:**  [draft-ietf-idr-sr-policy-metric](https://datatracker.ietf.org/doc/draft-ietf-idr-sr-policy-metric/)
**Type:** Proposed Standard 
**status:** WG Draft  
**adopted:** [9/1/2024](https://mailarchive.ietf.org/arch/msg/idr/xUckKQncQ4rLVCCAkBO6bQ6zcuk/) (8/1 to 8/30 call) 
**current version:** -04, Needs -05 
**Early Allocation**: 20 [wiki Early Allocation](/group/idr/Early-Allocation-Status), needs early allocation.  Call awaits -04 version with Issues fixed (Technical and Editorial)  
**implementations:** Cisco and Huawei (?) 
**bgp-ls draft:** none 
**Next step:** 2 implementations add a cross-Wg appendix for WG LC reviews 

## -05 Review 
### Technical Issue  
##### Technical Issue 1 
Add a cross-WG section for WG LC reviews. 

##### Technical issues 2 
After finding 2 implementations, create an implementation report. 


## -04 Review 
**draft (-04):** [draft-ietf-idr-sr-policy-metric-03](https://www.ietf.org/archive/id/draft-ietf-idr-sr-policy-metric-03.txt) - No changes were made to draft.  Issues raise in -03 need to be addressed. 

## -03 Review
**draft (-03):** [draft-ietf-idr-sr-policy-metric-03](https://www.ietf.org/archive/id/draft-ietf-idr-sr-policy-metric-03.txt)
**Shepherd report on IDR Email list:** TBD 

### Technical Issues
#### Technical Issue 1 - Do you have the right registry?
Ketan is concerned that you have the right registry at:
https://www.iana.org/assignments/bgp-tunnel-encapsulation/bgp-tunnel-encapsulation.xhtml#sr-policy-segment-list-sub-tlvs

Please discuss with Ketan about the correct registry. The registry you have specified is at the same level as all segment types.  Should it be "SR Policy Segment List Sub-TLVs"

Also, when you update this portion of the text update the IANA comment to the format *registry* in *registry group*.

#### Technical Issue 2 - please update to RFC9830 
[I-D.ietf-idr-sr-policy-safi](https://datatracker.ietf.org/doc/draft-ietf-idr-sr-policy-safi/13/) is now [RFC9830](https://datatracker.ietf.org/doc/rfc9830/).  Please update your draft. 

#### Technical Issue 3 - Update security text in section 8  

The metric for a pathway using SR technology is information critical to a network. Therefore, you must include a warning in the security considerations in section 8 to have the operator carefully restrict access to the metric information. 

### Editorial Issues
#### Editorial issue 1 - in section 7.2
Please fix the table format for code point 5. 

### Add A Cross WG section 
#### Issue 1 - Spring WG connection
Please indicate what Spring WG document or individual draft mentions "metric" for the Segment list.  Add this to a new section denoted as "Cross WG information".  We will take this out at publication time, but it will speed up the process of getting your document published. 

#### Issue 2 - SRv6OPS WG connection 
If there is a SRv6OPS call for a metric on the segment list to aid implementation, please put this information in the "Cross WG information" section. 

#### Issue 3 - PCE WG connection

If there is a PCE feature that specifies metric for the segment list, 
please list the feature and the PCE WG document it is in. 

#### Issue 4 - BGP-LS feature 
If the SR Candidate path information gathered by BGP-LS, gather this metric from the segment list on the candidate path, please include that information in the Cross-WG section 

## -02 Review 
 **draft (-02):**  [refresh only](https://datatracker.ietf.org/doc/html/draft-ietf-idr-sr-policy-metric-02) -  Update only refresh the draft.  No changes. Needs revision
**Email link:** https://mailarchive.ietf.org/arch/msg/idr/HiSCW-HKUBQhMSpxB4qqzENrVHA/
 
 ## -01 Review 
 
 **draft (-01):**  [-01](https://datatracker.ietf.org/doc/html/draft-ietf-idr-sr-policy-metric-01) handles Issue 1 and Editorial Nit-1.
 
 Technical issues remaining: Issue 2 has needs a bit more in security section. 
 
 Based on security AD/SEC-DIR is important to reference:
- a) operates in trusted environment (as draft-ietf-idr-sr-policy-safi)
- b) Operators must a metric for a segment is critical piece of information about critical infrastructure.  Care must be take with distribution of information.  
 

## -00 Review  
 
 **draft (-00):**  [draft-ietf-idr-sr-policy-metric](https://datatracker.ietf.org/doc/html/draft-ietf-idr-sr-policy-metric-00) 

 
### Technical issues
#### Issue-1: Introduction, sentence 1,  SR Policy NLRI 

**Old text:**
>  / [I-D.ietf-idr-sr-policy-safi]defines SR Policy and Tunnel
>    Encapsulation Attributes./
**{.is-info}

New text:**
> [!NOTE]
>   /[I-D.ietf-idr-sr-policy-safi]defines SR Policy and Tunnel
>    Encapsulation Attributes for the SR Policy tunnel type. 

 
#### Issue-2: section 8, security, needs updating 

Security section should refer to security section in 
[draft-ietf-idr-sr-policy-safi]. It is important to reference:
a) operates in trusted environment (as draft-ietf-idr-sr-policy-safi)
b) Operators must a metric for a segment is critical piece of 
information about critical infrastructure.  Care must be take 
with distribution of information.  


#### Issue-3: Section 9, reference to [I-D.ietf-idr-bgp-ls-sr-policy], not in text 

Why are you references draft-ietf-idr-bgp-ls-sr-policy? 
Is there something I missed?  

### Editorial Nits

#### NIT-1: Figure 3, line with 5 Loss rate, fix alignment 

