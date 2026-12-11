---
title: CATS Virtual Interim 2026-12-10
description: ''
published: true
date: '2026-12-11T10:16:04.196Z'
tags: []
editor: markdown
dateCreated: '2026-12-10T20:13:09.804Z'
---

# CATS Virtual Interim 2026-12-10

## Agenda and Notes

### Introduction and welcome
Chairs
5 mins [5 : 5]
Adrian: Presenters please make a big effort to keep to your time slot. The chairs *will* cut you off.

### CATS Services
#### 2.1. draft-mo-cats-agent-service-characteristics
AI Agent Service Characteristics and Their Implications for Computing-Aware Traffic Steering
Yijun Mo
12 mins [12 : 17]

Adrian: Presentation ran out of time. Please think about how these characteristics are different from or a superset of regular CATS characteristics.

#### 2.2. draft-zhangb-cats-cmas
Public Service Platform for Computing-Aware Traffic Steering (CATS)
Yina Dai
12 mins [12 : 29]

Adrian: The word "service" is used a lot for different meanings. It is tricky to solve this problem, but it may be a bit confusing.

Bin Zhang: Next version will update to make "service" more clear. We want to make computing unit visible as a service.

Guanming Zeng: I think you define a service platform for CATS. Is this in conflict with the CATS Framework?

Yina: I don't think it conflicts

Guanming: It is a kind of registration platform. So it is an additional component?

Bin: It is a complement to the Framework.

Adrian: Maybe make the relationship to the Framework clearer in next revision.

#### 2.3. draft-zhangb-cats-service-metrics-op
Computing Service Metric Definitions and Operation under CATS
Yina Dai
12 mins [12 : 41]

Adrian: Is there material that should merge into the Metrics draft?

Yina: Unsure. We think it is different.

Bin: We have a different design mechanism.

Meihui Liu: Question about Join Seclection Function. Selection is made according to compute time and delay. In a deployment, is it possible that many requests are attracted to one site. Is there scope for load balancing?

Bin: Yes, but different clients may have different service requirements.But we can balance load based on GAS value.

Guanming: I don't think it is suitable to merge into the Metrics draft because CMS is an application of the customisation definition - it is just an implementation option.

#### 2.4. draft-zhangb-cats-csma-implementation
CATS C-SMA Service-Metrics Snapshots and C-SMA-to-C-PS Transport Bindings
Yixuan Yang
12 mins [12 : 53]

Adrian: It is good that you have looked into Security and that you are identifying the next steps for the draft.

#### 2.5. draft-zhangb-cats-sci-implementation
Metric Snapshot Exchange between SCI and C-SMA in CATS
Yixuan Yang
12 mins [12 : 65]

Peng Liu: The problem is good. We need more description of the problem to help understanding. Don't hurry to propose a protocol solution - you might contribute to the Protocol Applicabilty draft.

### CATS Control Plane
#### 3.2. draft-zhang-cats-clients-request-packet
Carriage of CATS Service Identification and Request Constraints
Bowen Shen
12 mins [12 : 77]

Adrian: I see two things: 
- Control Plane: Does the Protocol Applicability already cover that?
- Forwarding Plane: Which could be managed by different control planes.
I think it would be very helpful to separate the two.

Cheng Li: What is the thing that we could standardise?

Bowen: The CPS

Bin: This draft is Informational. We will need to standardise the messages between C-PS to C-MS.

Mengfei Zhu: C-PS is responsible for making selections. Are you splitting PCE from C-PS or dividing the responsiblity?

Bin: PCE is a component of C-PS. Let's talk more on the mailng list.

#### 3.1. draft-zhangb-cats-centralized-control-plane
A Centralized Control Plane for Computing-Aware Traffic Steering
Yina Dai
12 mins [12 : 89]

Adrian: Please think very carefully about the per-packet overhead. Keep it small, and discuss it in the draft.

### Relationship to AI Agents (see also 2.1)
#### 4.1. draft-mo-cats-agent-state-affinity
State, Storage, and Compute Affinity for AI Agent Service Selection in Computing-Aware Traffic Steering
Dewei Yang
10 mins [12 : 99]

#### 4.2. draft-mo-cats-agent-selection-mapping
A Selection Mapping Framework for AI Agent Services in Computing-Aware Traffic Steering
10 mins [10 : 109]
> Presentation skipped. Please see slides and read draft.

#### 4.3. draft-zhang-cats-token-aware-ts
A Token-aware Traffic Steering Solution for Agent Service
Naihan Zhang
10 mins [10 : 119]

Guanming: Really interesting. Tokens are important.

Cheng: I think it is a good discussion. I am not sure that a solution can be made scalable.

### Any Other Business
1 min [1 : 120]
