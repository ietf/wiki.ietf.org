---
title: BGP Directorate
description: ''
published: true
date: '2026-12-04T01:21:27.266Z'
tags: []
editor: markdown
dateCreated: '2025-12-10T16:26:26.164Z'
---

# BGP Directorate

> [!NOTE]
> The BGP Directorate assists the ADs by raising the quality of BGP specifications before they are submitted to the IESG for publication.

> [!WARNING]
> This group is not an IETF Working Group and does not produce documents that are part of the IETF Standards Process.

## Charter

BGP Directorate reviewers assist Area Directors, Working Group chairs, and document authors with documents containing BGP-related content.

See [Charter](https://datatracker.ietf.org/group/bgpdir/about/)

## Personnel

[Personnel](https://datatracker.ietf.org/group/bgpdir/about/)

## Objective of Reviews

The reviews shall primarily focus on core BGP protocol, implementation, and deployment aspects. Some of these aspects are:
1) Neighbor FSM
2) Protocol messages, encoding, update packing, parsing and similar considerations
3) Changes to or impact on BGP decision process
4) Error handling and fault management (in the letter and spirit of RFC7606)
5) Design of new attributes (including new types of communities)
6) Scalability, performance and robustness
7) Security implications

The above is NOT a checklist and may be expanded by the BGP Directorate team. Checklists may be prepared by the BGP Directorate, WG chairs and the WGs to aid document authors as well as WG members in general.

Where possible, the reviews SHOULD cover the specific feature/extension/technology aspects. However, with the widespread use of BGP, it is not expected that every reviewer is an expert on all those different usage. The intent is to focus on the common and core BGP aspects. 

For issues identified, the reviews SHOULD suggest fixes or alternates. However, this may not be always possible due to various reasons and reviewers are not obligated to suggest text or become shadow authors/contributors.

Finally, the WG that produces the documents is expected to have the expertise on the subject matter and its WG members are responsible for the reviews and quality of their products. The BGP Directorate's function is only complementary to this core WG responsibility.

### Links to templates from WGs

#### IDR Templates
- [Tunnel Encapsulation Checklists and Templates](/group/idr/TEA-templates) 
- [BGP LS Checklists](/group/idr/BGP-LS-Checklists) 

## Process

BGP Directorate **only performs Early Reviews** for BGP-related documents (i.e., before WGLC). Last-Call or Telechat Reviews may be only requested by ADs in exceptional cases. Please ensure that the document is ready from the following aspects before requesting reviews:
a) It is a WG adopted document
b) The document is complete/ready for implementations (and ideally before code points are allocated and implementations begin)
c) All major sections are complete beyond just the techncial procedures, encodings, etc. (i.e., IANA considerations, security considerations, and operational aspects are also covered)

The objective is to be able to update documents early in their development based on review feedbacks.

![bgp_directorate-1.jpg](/bgp_directorate-1.jpg)


Review requests will be generally raised by WG chairs of the WG that the document belongs to. In exceptional cases, the BGP Directorate chairs/secretaries or ADs may also request.

![bgp_directorate-2.jpg](/bgp_directorate-2.jpg)

## Review intention collection

| Member | BGP Protocol <br> Improvement | BGP-LS | BGP-FS | EVPN | MVPN | BGP-SEC <br> (sidr, etc.) | Other tech Extension <br> (Spring,  BIER, etc.) | notes |
|----------------------------|--------|--------|--------|--------|--------|--------|--------|--------|
| Alvaro Retana              |&#10004;|&#10004;|        |        |        |&#10004;|&#10004;|Low priority: FS, EVPN, MVPN|
| Ben Cartwright-Cox         |&#10004;|        |        |        |        |&#10004;|        ||
| Bruno Decraene             |&#10004;|        |        |        |        |        |&#10004;||
| Donald Sharp               |&#10004;|        |        |        |        |        |        ||
| Donatas Abraitis           |&#10004;|        |        |        |        |        |&#10004;||
| Jie Dong                   |&#10004;|&#10004;|        |        |        |        |&#10004;||
| John Scudder               |&#10004;|        |        |        |        |&#10004;|        ||
| Krishnaswamy Ananthamurthy |&#10004;|&#10004;|        |&#10004;|&#10004;|        |        ||
| Nick Aerts                 |&#10004;|        |        |        |        |        |        ||
| Robert Raszuk              |&#10004;|        |&#10004;|&#10004;|&#10004;|        |&#10004;||
| Serge Krier                |&#10004;|        |        |        |        |&#10004;|        |Low priority: EVPN, BGP-FS|
| Srihari R. Sangli          |&#10004;|        |        |        |        |        |&#10004;||
