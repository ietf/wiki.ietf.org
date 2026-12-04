---
title: Some informal guidance for standards track protocol specifications (Old)
description: 'Informal PS Guidance '
published: true
date: '2023-05-26T12:30:21.509Z'
tags: []
editor: visual
dateCreated: '2023-05-26T12:30:17.402Z'
---

***This was imported from the old wiki and has not been updated in many years.***

# **Some informal guidance for standards track protocol specifications**

This page is intended to capture current best practices for protocol specifications produced by the WG. The intent is for this page to evolve as WG contributors find topics to correct and new topics to add or remove. The page was started by Lou Berger, but any and all should feel free to modify.

A protocol specification defines formats (i.e., syntax) and related processing procedures (i.e., semantics). The objective of a standards track protocol specification is to ensure interoperable function across multiple independent implementations. [​RFC2026](https://web.archive.org/web/20220606171729/https://tools.ietf.org/html/rfc2026#section-4.1) and its related updates provides the formal definition and process for IETF RFCs.

## **1\. RFC Editorial Guidelines and Procedures**

The RFC editor has published guidelines and procedures, read them [​here](https://web.archive.org/web/20220606171729/https://www.rfc-editor.org/policy.html).

Please read and follow [​RFC Editor’s limit on number of authors](https://web.archive.org/web/20220606171729/https://www.rfc-editor.org/policy.html#policy.authlist).

## **2\. Informative vs Normative Text**

A specification should include both informative and normative text.

Informative text provides a narrative on the function / mechanisms defined in the document, generally covering:

> (a) their motivation;  
> (b) an overview of the function provided and new definitions;  
> (c) and a more detailed description of new mechanisms and their operation.  
>  

Of course there is a balance that needs to be struck between providing informative context and the actual protocol specification.

Normative text defines formats used "on the wire" and the related processing procedures. Normative text provides conformance language using [​RFC2119](https://web.archive.org/web/20220606171729/https://tools.ietf.org/html/rfc2119) defined terms to ensure independent interoperable implementations.

### **2.1. When to (not) use** [**​RFC2119**](https://web.archive.org/web/20220606171729/https://tools.ietf.org/html/rfc2119) **terminology**

[​RFC2119](https://web.archive.org/web/20220606171729/https://tools.ietf.org/html/rfc2119) defined terms are used to ensure independent interoperable implementations. If text doesn't impact interoperability, it shouldn't include [​RFC2119](https://web.archive.org/web/20220606171729/https://tools.ietf.org/html/rfc2119) defined terms.

A general rule to follow is that [​RFC2119](https://web.archive.org/web/20220606171729/https://tools.ietf.org/html/rfc2119) terminology should only apply to something which can be tested. In other words, if a conformance test can't be devised to match the related text, [​RFC2119](https://web.archive.org/web/20220606171729/https://tools.ietf.org/html/rfc2119) terminology isn't appropriate.

Informative narrative should never use [​RFC2119](https://web.archive.org/web/20220606171729/https://tools.ietf.org/html/rfc2119) defined terms. Their use is appropriate in definitions of formats (i.e., syntax) and the related processing procedures (i.e., semantics).

Consider if you want to avoid lower case versions of the terms as you’ll inevitably be asked if you made a mistake in not capitalizing the text – even in informative text. Alternatively, you may choose to look forward to telling the reviewer/WG Chair/AD/etc. that they are confused!

### **2.2. Selecting a** [**​RFC2119**](https://web.archive.org/web/20220606171729/https://tools.ietf.org/html/rfc2119) **conformance term**

The choice of conformance terms needs to be considered carefully. When choosing between [​RFC2119](https://web.archive.org/web/20220606171729/https://tools.ietf.org/html/rfc2119) conformance terms, e.g., between “MAY”, “SHOULD”, and “MUST” (“NOT”), the impact to interoperability needs to be considered.

#### **2.2.1 MAY” or “SHOULD” (“NOT”)**

The terms “MAY” or “SHOULD” (“NOT”) can be used to define different possible behaviors as well as essentially optional function sub-sets. In general, optional functions in an RFC are to be avoided. Consider the case where functionality is referenced via an RFC number, when there are optional functions defined in that RFC, the RFC number alone is insufficient to identify the function or to ensure interoperable implementations of the RFC. Options should be removed from a document and either dropped or separately standardized.

When using “MAY” or “SHOULD” (“NOT”) the implications of one implementation making one choice interoperating with an implementation that makes that opposite choice needs to be considered. When there are implications, the implications must be specifically documented.

It is also important to consider the impact on the defined function. For example if only “SHOULDs” are used by an RFC defining a protocol extension, any implementation that existed prior to the RFC can be considered to be compliant with that RFC – just one that implements the non-recommended form of the RFC.

#### **2.2.2. “MUST” (“NOT”) / “RECOMMENDED”**

It is appropriate to use “MUST” (“NOT”), or (“NOT”) “RECOMMENDED” when specifying behavior “on the wire” that is required to deliver the function being defined. Here too, a [​RFC2119](https://web.archive.org/web/20220606171729/https://tools.ietf.org/html/rfc2119) defined term is used only to insure interoperability between implementations.

### **2.3. Examples**

Examples are very helpful, both in general terms in relation to informative text and in specifics related to defined formats and procedures. But examples should never be used as a replacement for either informative or normative text.

## **3\. Terminology**

Use and reference existing terminology wherever and whenever possible. Avoid introducing new terms/terminology. Particularly when there are existing terms - even if you don’t like or agree with them. If you really have something new, see if a qualified existing term can be used, e.g., TE LSPs.

## **4\. References**

A reference is needed at least the first time an existing technology/mechanism or technical term is used - and at the point it is used. This ensures that there is an unambiguous interpretation of the documents meaning and also highlights new definitions in the document.

### **4.1. Normative vs. Informative References**

The references section needs to be broken down into normative and informative references. Basically if the referenced material defines a protocol format or mechanism that is required in order to implement the mechanisms defined in the (your) document, the reference should be normative. If the reference just provides background material, it is informative. A rule of thumb, a reference that is itself of informative category, will be an informative reference. One can not reference an informational RFC as normative (this is called a down reference). Be careful in your selection of references, especially informative. This is not intended to be a google of all "information". And it is not intended to give visibility/citation credits to your favorite conference/research paper.

## **5\. Definitions**

A protocol specification defines formats (i.e., syntax) and related processing procedures (i.e., semantics).

### **5.1. Format Definitions**

When defining new protocol formats, the formats need to be fully defined. Both format and field definitions are required. Separate formats should be provided for IPv4 and IPv6 formats. Every field, with their lengths should be explicitly defined. When introducing sub-objects/TLVs, their formats need to be fully specified. This includes the meaning, size and required processing of T(ype) and L(ength) fields. When possible, definition by reference is preferred.

Valid ranges and values of fields defined in the document must be defined. This is true even when new IANA registries are to be defined related to the fields, i.e., initial values are defined in the document not by IANA.

Don’t forget to include ABNF when modifying protocols that were defined using it, e.g., RSVP.

### **5.2. Processing Procedure (aka Behavior) Definitions**

Formal processing procedures must be included for all formats and new mechanisms defined in a document. [​RFC2119](https://web.archive.org/web/20220606171729/https://tools.ietf.org/html/rfc2119) language must be used to ensure interoperable implementation. Ensure that you state what processing is and is not allowed/optional.

#### **5.2.1. Error Definitions**

Error processing, and when appropriate, messaging must be included for errors that may impact interoperability. For example, how should a receiving node behave when an expected information element (Object, flag, etc.) is missing, or when a duplicate or unexpected expected information element (Object, flag, etc.) is received.

### **5.3 Duplicate / Redundant Definitions**

Do not repeat definitions or required processing in multiple places. This is true within a document, i.e., only has one place where syntax and semantics is formally defined (with [​RFC2119](https://web.archive.org/web/20220606171729/https://tools.ietf.org/html/rfc2119) language).

### **5.4 Compatibility**

When extending existing protocols it is necessary to describe how the defined extension will interoperate with non-supporting implementation. Keep in mind that the document defining an extension cannot define behavior of an implementation that existed before, or doesn’t support, the extension.

## **6\. Security Considerations**

Please don’t just say that your document doesn’t have any additional considerations. Identify the new information carried in the protocol and the new types of functions supported. Explore how new information and functions can be exploited. Related discussions in existing RFCs/documents should be referenced. When exploitation can be ameliorated through a document approach, please reference it. When this isn’t the case, there needs to be at least some discussion of mitigation.

## **7\. IANA Considerations**

IANA Considerations sections must follow [​RFC2360](https://web.archive.org/web/20220606171729/https://tools.ietf.org/html/rfc2360). Recommended values should no longer be included anywhere in a draft.

Additions to existing registries should provide the URL to the registry and provide information for all fields in the registry, in the format of the registry. See [​https://tools.ietf.org/html/draft-ietf-ccamp-wson-signaling-10#section-6](https://web.archive.org/web/20220606171729/https://tools.ietf.org/html/draft-ietf-ccamp-wson-signaling-10#section-6) here\] for a recent example.

New registries must include initial values, which are defined in the document. The current practice is to use an allocation policy as follows:

> The registry should be established with registration policies of "Standards Action" for Standards Track documents, and "Specification Required" for other documents. The designated expert is any current \<fill-in> WG chair.

Allocation policies can be found in [​RFC5226](https://web.archive.org/web/20220606171729/https://tools.ietf.org/html/rfc5226).

### **7.1. Early Allocation**

Once your document is stable, feel free to talk with the Chair about making an early allocation request. Keep in mind there are [​Conditions for Early Allocation](https://web.archive.org/web/20220606171729/https://tools.ietf.org/html/rfc7120#section-2). Notably:

1.  The specifications of these code points must be stable; i.e., if there is a change, implementations based on the earlier and later specifications must be seamlessly interoperable.

## **8\. ID Nits**

Run it. Fix errors. Decide if warnings need to be fixed.

Also run spelling and grammar checking tools.
