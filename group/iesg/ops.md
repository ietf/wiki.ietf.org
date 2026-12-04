---
title: Operations Area Info
description: Operations Area Wiki
published: true
date: '2025-08-04T18:41:19.222Z'
tags: []
editor: visual
dateCreated: '2022-09-13T15:00:25.157Z'
---

> \> This page is related to an active IETF Area.

## **Hot Topics / Tips**

The below are some things to consider and keep in mind while writing Internet Drafts, both in the Operations and Management area, but also in the IETF in general.

There are many ways to shoot yourself in the foot when writing an Internet Draft - here are some of the ways that the current AD has seen this happen and / or things which it is worth keeping in mind.

Note that these are just the personal views and advice from the current OpsAD - it is far from complete, feel free to send me additional pointers / ways which you've seen people trip over operational bits.

[RFC 5706](http://tools.ietf.org/html/rfc5706) Appendix A. - "Guidelines for Considering Operations and Management of New Protocols and Protocol Extensions" ([​https://tools.ietf.org/html/rfc5706](https://tools.ietf.org/html/rfc5706)) contains a checklist which is also very helpful.

### **DNS**

DNS is core plumbing, and as such it is one of the obvious tools in the protocol designer's toolbox. There are, however, a number of dangers here.

These include:

-   Trying to use a name in the "rightmost" (TLD) part of the name - this is almost definitely doing to end poorly for you. For a small subset of issues with this see:
    -   [RFC 8244](http://tools.ietf.org/html/rfc8244) - Special-Use Domain Names Problem Statement
    -   [RFC6761](http://tools.ietf.org/html/rfc6761) - Special-Use Domain Names
    -   IAB statement on the registration of special use names in the ARPA domain
    -   Guidelines for Use of the Special Use Names Registry ("work in progress.")
-   Assuming that the "reverse DNS" tree (in-addr.arpa) is complete and / or up to date and / or reflects reality. Periodically it is assumed that publishing security or similar information at e.g 1.2.0.192.in-addr.arpa.is safe because only the "owner" of 192.0.2.1 controls this. This is sadly incorrect.
-   Mistakenly thinking that DNS is a UDP only protocol (and / or that TCP is only used for zone transfers). Additional reading: [RFC7766](http://tools.ietf.org/html/rfc7766) - DNS Transport over TCP - Implementation Requirements
-   Using DNS TXT records. While the DNS can store TXT records ([RFC1464](http://tools.ietf.org/html/rfc1464)), it is almost definitely a mistake to develop a protocol which uses these. A new DNS RRType is much preferred - it makes it easier to parse, and is less likely to break things. See [RFC6895](http://tools.ietf.org/html/rfc6895) - Domain Name System (DNS) IANA Considerations, Section 3.1 for more detail.
-   Incorrect usage of the \_underscore naming pattern - see [RFC8552](http://tools.ietf.org/html/rfc8552) - Scoped Interpretation of DNS Resource Records through "Underscored" Naming of Attribute Leaves for advice on how to use these.

### **IPv6**

-   Due to various hardware limitations, packets with "excessive" IPv6 Extension Headers may be dropped. Various operators also filter packets with extension headers and or fragments - see the (expired) draft "Why Operators Filter Fragments and What It Implies"([​https://www.ietf.org/archive/id/draft-taylor-v6ops-fragdrop-02.txt](https://www.ietf.org/archive/id/draft-taylor-v6ops-fragdrop-02.txt)) for more background.

### **Routing**

-   Assuming that "customers" connect to Tier-2 ISPs who then connect to Tier-1 ISPs. The routing system is much more messy than this, and "customers" and various size ISPs all peer / purchase transit / etc.
-   Assuming that sending a packet which needs "high-touch" (the control plane) of a router is a reasonable thing to do. In order to scale, modern routers do almost all work in dedicated network hardware. Anything which requires punting transit traffic to the control plane almost definitely means that the traffic will be dropped / that the protocol will not be deployable.
-   Assuming that Quality of Service markings will cross administrative boundaries.

### Shepherd Writeup Template

(1) What type of RFC is being requested (BCP, Proposed Standard, Internet Standard, Informational, Experimental, or Historic)?  
Why is this the proper type of RFC?  Is this type of RFC indicated in the title page header?  
 

(2) The IESG approval announcement includes a Document Announcement Write-Up.  
Please provide such a Document Announcement Write-Up.  
  
The approval announcement contains the following sections:

Technical Summary:  
    Relevant content can frequently be found in the abstract and/or introduction of the document.  
    If not, this may be an indication that there are deficiencies in the abstract or introduction.

Working Group Summary:  
  Was there anything in WG process that is worth noting?  
  For example, was there controversy about particular points or were there decisions where the consensus was particularly rough?

Document Quality:  
  Are there existing implementations of the protocol? Have a significant number of vendors indicated their plan to implement the specification?  
  Are there any reviewers that merit special mention as having done a thorough review, e.g., one that resulted in important changes or a conclusion that the document had no substantive issues?   
  If there was a MIB Doctor, YANG Doctor, Media Type or other expert review, what was its course (briefly)?   
  In the case of a Media Type review, on what date was the request posted?

Personnel:

  Who is the Document Shepherd?  
  Who is the Responsible Area Director?

(3) Briefly describe the review of this document that was performed by the Document Shepherd.   
  If this version of the document is not ready for publication, please explain why the document is being forwarded to the IESG.

(4) Does the document Shepherd have any concerns about the depth or breadth of the reviews that have been performed?

(5) Do portions of the document need review from a particular or from broader perspective, e.g., security, operational complexity, AAA, DNS, DHCP, XML, or internationalization?   
If so, describe the review that took place.

(6) Describe any specific concerns or issues that the Document Shepherd has with this document that the Responsible Area Director and/or the IESG should be aware of?   
For example, perhaps he or she is uncomfortable with certain parts of the document, or has concerns whether there really is a need for it.   
In any event, if the WG has discussed those issues and has indicated that it still wishes to advance the document, detail those concerns here.

(7) Has each author confirmed that any and all appropriate IPR disclosures required for full conformance with the provisions of BCP 78 and BCP 79 have already been filed.   
If not, explain why?

(8) Has an IPR disclosure been filed that references this document?   
If so, summarize any WG discussion and conclusion regarding the IPR disclosures.

(9) How solid is the WG consensus behind this document?  
Does it represent the strong concurrence of a few individuals, with others being silent, or does the WG as a whole understand and agree with it?

(10) Has anyone threatened an appeal or otherwise indicated extreme discontent?  
If so, please summarise the areas of conflict in separate email messages to the Responsible Area Director.  
(It should be in a separate email because this questionnaire is publicly available.)

(11) Identify any ID nits the Document Shepherd has found in this document.  
(See [http://www.ietf.org/tools/idnits/](http://www.ietf.org/tools/idnits/) and the Internet-Drafts Checklist).   
Boilerplate checks are not enough; this check needs to be thorough.

(12) Describe how the document meets any required formal review criteria, such as the MIB Doctor, YANG Doctor, media type, and URI type reviews.

(13) Have all references within this document been identified as either normative or informative?

(14) Are there normative references to documents that are not ready for advancement or are otherwise in an unclear state?   
If such normative references exist, what is the plan for their completion?

(15) Are there downward normative references references (see RFC 3967)?  
If so, list these downward references to support the Area Director in the Last Call procedure.

(16) Will publication of this document change the status of any existing RFCs? Are those RFCs listed on the title page header, listed in the abstract, and discussed in the introduction?   
If the RFCs are not listed in the Abstract and Introduction, explain why, and point to the part of the document where the relationship of this document to the other RFCs is discussed.  
If this information is not in the document, explain why the WG considers it unnecessary.

(17) Describe the Document Shepherd's review of the IANA considerations section, especially with regard to its consistency with the body of the document.  
Confirm that all protocol extensions that the document makes are associated with the appropriate reservations in IANA registries.  
Confirm that any referenced IANA registries have been clearly identified. Confirm that newly created IANA registries include a detailed specification of the initial contents for the registry, that allocations procedures for future registrations are defined, and a reasonable name for the new registry has been suggested (see RFC 8126).

(18) List any new IANA registries that require Expert Review for future allocations.  
Provide any public guidance that the IESG would find useful in selecting the IANA Experts for these new registries.

(19) Describe reviews and automated checks performed by the Document Shepherd to validate sections of the document written in a formal language, such as XML code, BNF rules, MIB definitions, YANG modules, etc.

(20) If the document contains a YANG module, has the module been checked with any of the recommended validation tools ([https://trac.ietf.org/trac/ops/wiki/yang-review-tools)for](https://trac.ietf.org/trac/ops/wiki/yang-review-tools\)for) syntax and formatting validation?   
If there are any resulting errors or warnings, what is the justification for not fixing them at this time?  
Does the YANG module comply with the Network Management Datastore Architecture (NMDA) as specified in RFC8342?
