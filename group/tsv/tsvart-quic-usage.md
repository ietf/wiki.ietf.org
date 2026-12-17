---
title: Protocol Considerations for using QUIC
description: >-
  A collection of considerations needed to go through when defining a protocol
  or application's usage of QUIC as transport protocol.
published: true
date: '2026-11-17T20:10:11.595Z'
tags: []
editor: markdown
dateCreated: '2026-07-24T07:58:48.215Z'
---

# Considerations for Using QUIC

This page is provided to assist in the review and development of Internet Drafts seeking to use QUIC as a transport service for upper layer protocols and applications that do not use HTTP. 

Defining application usage of QUIC is potentially challenging and this section captures some resources, recommendations and examples. We expect this to change and evolve. 

### Resources

The QUIC [Applicability statement](https://datatracker.ietf.org/doc/rfc9308/) includes some guidance on aspects of QUIC to consider. 

## Properties of QUIC Connections

### Application Identification

Applications needs to consider how to identify themselves; this can include both registered port numbers as well as a TLS Application-Layer Protocol Negotiation (ALPN) identifier.

### Authentication

As QUIC uses TLS for the security handshake, any method that is available in TLS for authentication of the peer (either server-only or mutual authentication, e.g. mTLS) can be used on the transport connection level. 

### 0-RTT

QUIC enables 0-RTT data; as noted by TLS, usage of this data requires considerations as this data cannot be replay protected. Section 9.2 of RFC 9001 creates several requirements for the use of 0-RTT in an application.

### Long-Lived Connections

Applications that require long-lived QUIC connections, with that we mean connections that last several hours or that transfer large quantities of data (more than 100 GB) should consider forward secrecy and periodic rekeying with re-authentication to mitigate impact of any key leakage. Governmental recommendations for rekeying and re-authentication using forward secrecy exists that stipulate from every hour or couple of hours for IPsec, for example [ANSSI](https://messervices.cyber.gouv.fr/documents-guides/NT_IPsec_EN.pdf) recommends that one rekey and re-authenticate every hour and every 100 Gbytes. Applications should consider what requirements apply to their protocol using QUIC. 

If one have requirements on periodic rekeying and re-authentication one will have to consider how they handle some of the existing limitations of QUIC. QUIC only does ephemeral key exchange at the intitial TLS handshake. One potential solution to this is to require using [TLS extended key update for QUIC](https://datatracker.ietf.org/doc/draft-ietf-quic-extended-key-update/) for ephemeral key updates, and can consider [Exported Authenticators in TLS](https://datatracker.ietf.org/doc/rfc9261/) for re-authentication. The other alternative, if the application is capable of supporting this, is to ensure that new QUIC connections are established periodically and used to replace those that have been used. 

Independent of the need for forward secrecy rekeying, QUIC supports the key update mechanism, see [RFC 9001 Section 6](https://www.rfc-editor.org/rfc/rfc9001.html#name-key-update). This mechanism is required to handle situations where the used cipher suit approaches its AEAD limit, or simply because the peer excercise the mechanism, possibly for implementation dependent reasons. 

### Connection close

QUIC provides several methods to close connections. It does not offer a method to announce planned closures (aka graceful close). Applications can provide their own method to achieve this.

## QUIC Streams

QUIC supports multiple streams (multistreaming) within a connection [RFC9000]. Each stream in a connection has a unique identifier (a stream ID), identifiers are never reused. Each stream is an independent data flow. This avoids head-of-line-blocking between streams. However, there are no ordering or priority guarantees between data sent using different streams. Managing this is application-specific.

The data carried on QUIC streams is entirely an application concern. QUIC provides the means to an open stream, reliably exchange data, and close it. Applications need to provide comprehensive documentation on how all of the stream behaviours are used. Failure to do so can raise interoperability risks.

There are different services that can be provided using a QUIC stream:

### Reliable Streams

QUIC provides in-order reliable delivery using a Stream [RFC9000]. These can be uni- or bi-directional and initiated by either client or server. Closing streams can be done reliably or using a reset, which does not provide delivery guarantees.  

QUIC does not retransmit packets. Stream data reliability is achieved by retransmission of lost data. Implementations can transmit different ranges of stream data. 

Applications can use the difference between reliable and unreliable close to indicate application-specific behaviours.

A stream reset is communicated using a frame that carries an error code field. This field represents an application-level code, rather than a transport one. Applications need to consider defining one or more error codes to indicate reasons behind the reset.

Some implementations may expose an API that communicates transport acknowledgement of received stream data. However, this does not guaranteed delivery to an application layer. Application may want to define an application-level acknowledgement method.

### Unreliable Datagrams

The [QUIC DATAGRAM frame](https://datatracker.ietf.org/doc/rfc9221/) is a widely-implemented QUIC extension. This provides unreliable datagrams, where the datagram payload must fit within the MTU available to the QUIC connection. 

Datagrams are congestion-controlled, but not subject to flow control. Because there are no reliability or order guarantees, applications may need to build these on top if they are required.

Datagrams losses can be detected; unreliability is achieved by not retransmitting the lost data. Some implementations may expose an API that communicates transport acknowledgement of received datagram data. However, this does not guaranteed delivery to an application layer. Application may want to define an application-level acknowledgement method.

QUIC datagrams do not provide any transport multiplexing identifier. Applications that require the concept of independent data flows based on datagrams need to implement application-layer multiplexing. A common strategy is place this at the beginning of the datagram payload.

### Stream resets can occur asynchronously

A QUIC stream can be reset by the sender, but a reset can be requested by the receiver. To the application, such a request looks like the stream being reset by the receiver.

[RFC9000] defines a bidirectional stream, that can be reset in one direction, but continue to transfer data normally in the other direction. Experience is recommended to understand how this is realised in actual implementations.

The [Reliable Reset-at extension](https://datatracker.ietf.org/doc/draft-ietf-quic-reliable-stream-reset/) provides more control over data delivery for reset streams.

### Stream concurrency limits

QUIC uses a window-based limit to the number of streams that can be open at any time. Endpoints advertise an initial limit that controls how many streams can be opened by the peer. The limit can be updated through the lifetime of the connection.

Open streams consume resources on both endpoints. Applications that depend on high levels of concurrency should consider any requirements for concurrency minimums and performance impact or failure modes if concurrency limits fall lower.

## Designing for application mapping extensibility

The QUIC transport protocol provides several primitives that have large code point spaces. For example, the application error code space can hold 2^62-1 values.

In order to support the long-term maintainability of application protocols using QUIC, they should be designed with extensibility in mind.

[Considerations For Maintaining Protocols Using Grease and Variability](https://datatracker.ietf.org/doc/draft-edm-protocol-greasing/) provides several useful recommendations. Key points include ignoring reception of primitives using unknowncode points, and reserving a large range of "grease" values solely for the purpose of testing this requirement. Application likely also from creating their own IANA registries, and registration policies, to ensure long term success.

## Designing for new QUIC versions/evolution

QUIC is expected to continue to evolve as new versions and options emerge. The design is intentionally flexible. 


# Topics to consider

This section provides some questions to help identify the suitability of a new specification for standardisation. 

### Why does this application need QUIC?

Please consider if there are alternate mechanisms to achieve similar objective that would not require.

What feature(s) that are offered by QUIC does the application need?

### Has there been consideration of using a service over HTTP or TCP instead?

QUIC is not supported on all paths. A QUIC service may anyway need to fall-back to another transport service for a real-world deployment. How will fall-back be realised for this application?

### Not all paths (currently) support QUIC! 

How does the application fall-back to a different transport service (such as TCP) if the path does not allow setup of a QUIC connection? 

Paths with middleboxes might not pass QUIC packets. Is there a need to use the application over a path deploying NAT or a Firewall?

### What is the logical byte stream model used by the application? 

The byte stream model could be a bi-directional or uni-directional stream. It could be datagram, etc. What model(s) is required to support the application? 

Is the communication Client to Server or Peer to Peer?

### How is QUIC flow control used? 

[RFC9000] defines QUIC flow control at both the individual stream level and the overall connection level. The way flows are used, priorities and managed depends on the application: what is the design of application interaction with streams? Please explain the usage. QUIC provides significant flexibility and there is currently no consistent API that applications can bind with.

### Does a new QUIC application need a unique UDP Port? 

[RFC7605] provides guidance on the use of port numbers and the criteria for new port assignments, including a test for whether a proposed service is distinct from an existing service. A service that requires a new Application-Layer Protocol Negotiation (ALPN) identifier, [RFC7301] can request to register this in the IANA TLS ALPN Protocol IDs registry and not seek a new port assignment.

### Does QUIC require a UDP Checksum? 

QUIC provides robust cryptographic authentication and encryption for its headers and the UDP payload [RFC9001]. For IPv4,the UDP checksum is optional, because the IP-layer already checks the IP address [RFC8085]. The UDP checksum is mandatory for QUIC with IPv6, because the network stack uses this checksum to verify the delivery endpoint and packet integrity [RFC8200].

### What is the implementation experience and the expected deployment incentives?

Implementation experience has been important in the development of QUIC standards and tests of interoperability have proved important. Not all stacks are equal in what they offer, nor in the APIs that they currently provide. Some QUIC features are defined as extensions or are supported by options for a version of QUIC.

Is there implementation experience and has any proposed used been tested with specific clients and servers?

What are the incentives for deploying the method using QUIC transport?









