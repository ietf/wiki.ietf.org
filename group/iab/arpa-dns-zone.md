---
title: ARPA DNS Zone
description: ''
published: true
date: '2026-06-03T12:34:21.500Z'
tags: []
editor: markdown
dateCreated: '2023-12-05T17:34:58.648Z'
---

# ARPA DNS Zone

## Background 

The IAB is responsible for the contents of the .arpa DNS TLD zone [see RFC3172](https://datatracker.ietf.org/doc/html/rfc3172).

RFC 3172 states that the IAB determines which protocol elements are “loaded into” the `.arpa` domain and the hierarchical structure of such protocol elements. Operational management of subdomains may subsequently be delegated.

In practice, there is a distinction between:

* registry/listing actions (for example, entries in the IANA `.arpa` registry), and
* operational DNS actions (for example, delegation/provisioning within the `.arpa` DNS zone).

Explicit IAB approval has most commonly been associated with actual changes to the `.arpa` DNS zone (delegation/provisioning), rather than registry-only actions. 

## Approving ARPA change requests 

Proposed changes to the .arpa zone will be received by IANA and the IAB will be notified to approve of changes.  An IAB member will be selected each year to handle approval requests from IANA.  The responsible IAB member will need to approve or handle the request in coordination with the larger IAB.  For some, it is trivial (updated IP addresses, etc.) and the approver can just say yes.  If the approver doesn't think it is trivial, it would go to the full IAB for discussion or a vote.

## Guidance for authors writing IANA considerations sections 

To request an entry under the *.arpa* zone, authors should put a request within the IANA considerations section of the draft.  The following RFCs provide examples:

* RFC 8375
* RFC 7535
* RFC 7050

After the document is approved for publication as an RFC, IANA starts the process for performing the IANA actions.  They will send a template to the IAB requesting approval for adding the ''.arpa'' domain name.

## Other notes 

* Some documents will create sub-zones (eg ''in-addr-servers.arpa.''), and the document should declare how they are to be populated.
* Others will be subdomains that deliberately blackhole requests (eg ''home.arpa'')
* .arpa is a DNSSEC signed zones, and subzones should be encouraged to sign as well (placing a DS record in the .arpa zone pointing to the sub-zones keys)

## Tools
* [wkumari/dnssec_make_ds.sh](https://gist.github.com/wkumari/ec436c717edd2760ddfe1d8a71281a8d)

&nbsp;
&nbsp;
&nbsp;

---

*The content of this page was last updated on 2025-09-03. It was migrated from the old IAB wiki on 2023-12-04.*

