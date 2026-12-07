---
title: "ONSEN Problem Statement"
abbrev: "ONSEN Problem Statement"
category: info

docname: draft-kbf-onsen-problem-statement-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: Operations and Management
workgroup: ONSEN Working Group
keyword:
 - YANG
 - service abstractions
 - network automation
 - operationalization

venue:
  group: ONSEN
  type: Working Group
  mail: onsen@ietf.org
  arch: https://mailarchive.ietf.org/arch/browse/onsen/
  github: sbarguil/ONSEN_Problem_Statement
  latest: "https://sbarguil.github.io/ONSEN_Problem_Statement/draft-kbf-onsen-problem-statement.html"

author:
 -
    fullname: Samier Barguil
    organization: Nokia
    email: samier.barguil@nokia.com
 -
    fullname: Kris Lambrechts
    organization: Intwine
    email: kris@intwine.net
 -
    fullname: Chongfeng Xie
    organization: China Telecom
    email: xiechf@chinatelecom.cn

informative:
  RFC3535:
  RFC7950:
  RFC8199:
  RFC8309:
  RFC8342:
  RFC8345:
  RFC8453:
  RFC8466:
  RFC8512:
  RFC8519:
  RFC8969:
  RFC9181:
  RFC9182:
  RFC9291:
  RFC9375:
  RFC9408:
  RFC9417:
  RFC9418:
  RFC9543:
  RFC9731:
  RFC9834:
  RFC9835:
  RFC9907:
  RFC9922:
  RFC9968:
  RFC8299:
  RFC8466:
  I-D.ietf-netmod-yang-semver:
  I-D.ietf-nmop-network-incident-yang:
  I-D.ietf-teas-ietf-network-slice-nbi-yang:
  I-D.tt-netmod-yang-config-templates:
  LxNM-Updates:
    author:
      organization: ONSEN Working Group
    title: "LxNM-Updates"
    target: https://github.com/ietf-wg-onsen/LxNM-Updates
  OPENCONFIG:
    author:
      organization: OpenConfig
    title: "OpenConfig"
    target: https://www.openconfig.net/
  TMF640:
    author:
      organization: TM Forum
    title: "TMF640 Service Activation and Configuration API User Guide v4.0.1"
    target: https://www.tmforum.org/resources/specifications/tmf640-service-activation-and-configuration-api-user-guide-v4-0/
  TMF641:
    author:
      organization: TM Forum
    title: "TMF641 Service Ordering Management API User Guide v4.1.1"
    target: https://www.tmforum.org/resources/specifications/tmf641-service-ordering-management-api-user-guide-v4-1-1/
...

--- abstract

The IETF has published a number of YANG data models for automating
the provisioning and delivery of network and connectivity services,
including the L2SM, L3SM, L2NM, L3NM, Attachment Circuits, and
Network Slicing models.  These models are intended to provide
abstracted representations of common operator services, exposing only
the necessary parameters for configuring and managing services.
These abstractions help to contain the complexity of service
provisioning within the necessary domains, making the implementation
of complex, multi-domain services easier to implement and manage.

However, operators have reported persistent challenges in
operationalizing these abstractions in a consistent, scalable, and
automatable manner.  This document describes the problem space for
the ONSEN Working Group, identifying the operational gaps and
deficiencies in existing IETF service and network abstraction models.
These gaps hinder automation both within a single service type and
across service types.  The problems documented here are initially
drawn from operator experience and from the IAB NEMOPS workshop.

It is a living draft, not intended for publication as an RFC, and
will be updated with new problem descriptions as the ONSEN work
proceeds.  This document does not propose solutions, protocols, or
new data models.

--- middle

# Introduction

The IETF has published several YANG data models that are intended for
automating the provisioning and management of service provider
connectivity services.  These include models such as L3SM [RFC8299],
L3NM [RFC9182], L2SM [RFC8466], L2NM [RFC9291] and Service Attachment
Points (SAPs) [RFC9408].  A new YANG model for the Network Slice
Service [RFC9543] is currently being authored:
[I-D.ietf-teas-ietf-network-slice-nbi-yang].

While some of these abstractions have been deployed, operators report
persistent challenges in operationalizing them.  As highlighted in
the IAB NEMOPS workshop report [RFC9968], these challenges are
systemic and operational in nature.  They are not confined to a
specific technology or service type, but reoccur across abstraction
domains and deployment environments.

In addition, despite the availability of numerous YANG data models
(covering configuration, assurance, and fault management) and the
ongoing effort to make these models coexist within a common framework
under the IETF umbrella, operators continue to face significant
challenges in operationalizing YANG-based service APIs in a
consistent, scalable, and interoperable manner.  While models such as
the L3SM, L2SM, L3NM, L2NM, AC/SAP abstractions and Network Slice
Service each address specific aspects of service delivery, it is not
always clear which models should be used together, in which
scenarios, or to what extent a given implementation actually supports
the full model.  The usage of these APIs remains fragmented (often
partially implemented) and difficult to automate end-to-end.  In
practice, APIs generated from similar YANG models often differ in
service semantics, and the lack of clear guidance on model
composition and interoperability complicates integration across
systems, vendors, and deployment environments.

These challenges fall into two problem spaces.  The first is
automation within a single service type: a service ordered through a
customer service model (for example, the L3SM) has to be translated
into the corresponding network model (the L3NM) and then into device
models, and its state has to be reported back up the same stack.  The
second is automation across service types: service models such as the
L2SM, L3SM, ACaaS, and NSS are defined independently, which makes
them difficult to combine and to implement with common tooling.

The Operationalizing Network and SErvice abstractioNs (ONSEN) Working
Group is chartered to address this problem space by focusing on the
operational aspects of network and service abstractions.  It aims to
make it easier to implement and use the IETF's service and network
abstractions, with the goal of improving network automation,
operational efficiency, and interoperability.

This document defines the problem space for ONSEN.  It does not propose
solutions, protocols, or new data models.


# Conventions and Definitions

This document makes use of the following terms defined in [RFC7950].
For the reader's convenience, their definitions are copied below:

Data Model:
: A data model describes how data is represented and accessed.

Module:
: A YANG module defines hierarchies of schema nodes.  With its
  definitions and the definitions it imports or includes from
  elsewhere, a module is self-contained and "compilable".

This document makes use of the following terms defined in [RFC8309].
For the reader's convenience, the first part of their definitions is
copied below:

Customer:
: This term refers to someone who purchases a service (including
  connectivity) from a network operator.

Service Model:
: A service model is a specific type of data model.  It describes a
  service and the parameters of the service in a portable way that can
  be used uniformly and independent of the equipment and operating
  environment.

[RFC8309] further divides service models into customer service models
and service delivery models.

This document makes use of the following terms defined in [RFC8969].
For the reader's convenience, their definitions are copied below:

Network Model:
: Describes a network-level abstraction (or a subset of aspects of a
  network infrastructure), including devices and their subsystems, and
  relevant protocols operating at the link and network layers across
  multiple devices.  This model corresponds to the network
  configuration model discussed in [RFC8309].

  It can be used by a network operator to allocate resources (e.g.,
  tunnel resource, topology resource) for the service or schedule
  resources to meet the service requirements defined in a service
  model.

Device Model:
: Refers to the Network Element YANG data model described in [RFC8199]
  or the device configuration model discussed in [RFC8309].

  Device models are also used to refer to model a function embedded in
  a device (e.g., Network Address Translation (NAT) [RFC8512], Access
  Control Lists (ACLs) [RFC8519]).

In addition, this document uses the following terms and abbreviations:

AC:
: Attachment Circuit

ACaaS:
: Attachment Circuit as a Service [RFC9834]

Abstraction:
: The process of defining simplified, high-level constructs that
  represent network and service-level capabilities, while hiding the
  details of their underlying realization.  Abstraction enables
  interaction between management and automation systems without
  requiring direct exposure of device-specific configurations or
  protocol behaviors.

BSS:
: Business Support System

LxNM:
: Layer x Network Model (L2NM or L3NM)

LxSM:
: Layer x Service Model (L2SM or L3SM)

NEMOPS:
: Next Era of Network Management Operations.  An IAB workshop held
  online from 3 to 5 December 2024, as a follow-up to the 2002 IAB
  Network Management Workshop [RFC3535].  The workshop report is
  published as [RFC9968].

NSS:
: Network Slice Service [RFC9543]

ONSEN:
: Operationalizing Network and SErvice abstractioNs

OSS:
: Operations Support System

SLO:
: Service Level Objective

Service Model Intent:
: The desired service behavior expressed by an operator through a
  customer service model (LxSM), as described in [RFC8309].  This
  refers to the set of customer requirements (connectivity,
  performance, availability) submitted to the orchestration layer and
  expected to be maintained by the network over time.  When this
  document uses the term "service intent", it refers to Service Model
  Intent in this sense.

# Problem Area Qualification Criteria

The ONSEN problem space has been divided into five main areas.  These
areas were chosen to enable work in each area to advance independently
as much as possible.

- Missing LxSM and LxNM functionality: Minor omissions or extensions to
  the existing LxNM and LxSM models that can be resolved with
  backward-compatible updates.

- Structural LxNM/LxSM Problems: More significant structural problems
  with the LxNM and/or LxSM models that may require deeper changes.

- Limited observability and service assurance: Inconsistencies in how
  the service and network models report operational state, and the
  absence of model constructs for reporting service health and SLO
  compliance.

- OSS/BSS interface and API interoperability: Problems related to the
  interworking between YANG-based service models and the northbound
  APIs exposed by orchestrators toward OSS/BSS systems.

- Insufficient guidance for YANG-based orchestration: Problems arising
  from the lack of concrete guidance or examples on how to deploy and
  combine the LxNM and LxSM models in practice.

A problem is included in this document when it meets all of the
following criteria:

- It has been reported by operators, or by implementers on behalf of
  operators, on the ONSEN mailing list, at an ONSEN session, or at the
  IAB NEMOPS workshop (see the workshop report [RFC9968]).

- It falls within the ONSEN charter.

- It is not already addressed by another IETF working group.  Where
  another working group addresses part of it, this document records the
  dependency.

Problems that do not yet meet these criteria, typically because the
operational need or the scope is not yet clear, are listed in the
Items for Future Study section.

#  Missing LxSM and LxNM Functionality

Operators who use the LxSM and LxNM models in real-world deployments
report that the models do not provide the constructs needed to
express the full range of service behaviors and operational
requirements.  This section lists enhancements that are expected to
be published as backward-compatible revisions of these models, that
is, as new minor versions in the sense of YANG Semver
[I-D.ietf-netmod-yang-semver].  Problems that require non-backward
compatible revisions (new major versions) are described in the
Structural LxNM/LxSM Problems section.

## LxNM Updates

The operator-driven LxNM updates effort, hosted in the ONSEN Working
Group GitHub repository [LxNM-Updates], captures concrete update
requests and implementation feedback.

## On-Demand and Scheduled Service Operations

Existing YANG service and network models are primarily designed for
static, long-lived services.  They do not provide the constructs
needed to express service behaviors that vary over time, are
triggered on demand, or follow a defined schedule.  As operators
introduce services such as data-intensive workload transmission or
SD-WAN-like dynamic VPN capabilities, this gap becomes a concrete
operational blocker.

[RFC9922] defines a generic model for scheduling that could be bound
to LxSM service instances.  ONSEN can leverage this model to define
how dynamic scheduling can be applied to the LxSM.

# Structural LxNM/LxSM Problems

Both during the IAB NEMOPS workshop and as part of the ONSEN working
group formation BoF session, operators have reported various
difficulties which they experienced in implementing and using these
models.  These difficulties arise both within a single service type
and across service types.

The working group would benefit from collecting operators' concrete
implementation experiences and best practices around the LxNM and
LxSM models, both successful and unsuccessful.  Other operators can
learn from these experiences, and the working group can assess whether
structural (e.g., non-backward compatible) changes to the models are
warranted.

## Integration Within a Single Service Type

The framework in [RFC8969] proposes a hierarchical three-layer
approach (service, network, and device models), intended to promote
reusability and prevent feature duplication across management layers.
Operators who followed this hierarchical approach and elected to
deploy both LxSM and LxNM together did so in alignment with that
architecture.  They report challenges in integrating the two models
effectively, due to differences in parameter naming, data types, and
the lack of guidance on integration logic.  One contributing factor is
that the L3NM [RFC9182] and L2NM [RFC9291] reuse the VPN common model
[RFC9181], whereas the L3SM [RFC8299] and L2SM [RFC8466] predate it
and do not.  The VPN common model is meant to be reused by service
models as well, including future revisions of the L3SM and L2SM
[RFC9181].

In the absence of standardized integration guidance, operators have
resolved these challenges by implementing bespoke adaptation logic
outside the abstraction framework.  The consequence is that each such
deployment produces a custom, closed integration layer that is tightly
coupled to a specific vendor stack or orchestrator implementation.
These solutions are difficult to share, extend, or migrate, and
reproduce the same integration effort across independent deployments.

## Composition Across Service Types

Some operators report difficulties in selecting the relevant service
model(s) for a given deployment scenario, and in applying them in
real-world deployments.  The L2SM [RFC8466], L3SM [RFC8299], ACaaS
[RFC9834], and NSS [I-D.ietf-teas-ietf-network-slice-nbi-yang] all
define service abstractions at a similar level in adjacent domains.
For TE networks, the VN model [RFC9731], developed for the ACTN
framework [RFC8453], offers a further customer-facing abstraction.
Insufficient guidance exists on how to effectively use and compose
these service models in practice.

## Lack of Design Guidance for Service and Network Models

No design guidance exists for service and network models.  The YANG
guidelines [RFC9907] apply to all YANG modules and contain nothing
specific to service and network models.  As a result, models that are
developed independently, whether at different layers (LxSM and LxNM)
or in adjacent domains (L2SM, L3SM, ACaaS, and NSS), use different
names and data types for the same concepts, and reuse common groupings
(for example, from the VPN common model [RFC9181]) inconsistently.
Design guidelines dedicated to service and network models, developed
with the NETMOD Working Group, would address this.

# Limited Observability and Service Assurance

Existing service and network models focus on configuration, and offer
only limited means of reporting whether a service is being delivered
as ordered.  The L3NM [RFC9182] and L2NM [RFC9291] reuse the service
status grouping of the VPN common model [RFC9181], which combines a
configured administrative status with a read-only operational status.
The L3SM [RFC8299] and L2SM [RFC8466] only report the actual start
and stop times of a site.  None of these models reports whether the
service meets its SLOs, either at a given moment or over a given
period.

SAIN ([RFC9417], [RFC9418]) addresses observability internally within
the provider domain through an assurance graph that enables operators
to troubleshoot outages.  It is not designed to be exposed to
customers.  SAIN can contribute through the feedback loop from the
SAIN Collector to the Service Orchestrator defined in [RFC9417].  The
Service Orchestrator would then populate relevant state in LxSM/LxNM.
However, that interworking is not currently defined.

[RFC9375] provides raw performance monitoring data but does not
include a model for expressing the outcome of evaluating that data
against the SLOs set in the service model.

The gap is therefore the reporting of SLO compliance: for each SLO
set in the service model, whether it is met at a given moment and
whether it has been met over a given period.  The commercial terms of
a Service Level Agreement (SLA), such as penalties or credits, are
out of scope.  The operator needs SLO compliance internally, for
example to assess the service impact of a network incident and to
prioritize its resolution [I-D.ietf-nmop-network-incident-yang]; this
places it at the network model (LxNM) level.  The customer may need
it as evidence that the service is delivered as ordered, at the
service model (LxSM) level.  Whether operators want to expose SLO
compliance to their customers is an open question.

#  OSS/BSS Interface and API Interoperability

YANG data models are commonly used as the basis for APIs that expose
service abstractions to external systems.  However, existing work
provides limited guidance on how these abstractions should be
exposed, versioned, or consumed in a predictable and interoperable
manner.

## Northbound API Semantics

Orchestration and controller systems have widely adopted YANG as a
schema language, but a lack of equivalent standards for API semantics
on orchestrator northbound APIs has resulted in divergent
implementations and interoperability challenges.

Standardized semantics for service creation, modification, and
decommissioning would simplify the implementation of orchestrators
and controllers, and enable better interoperability across vendors
and deployments.

## TMF API-Based Semantics

Some operators use [TMF640] and [TMF641] as the northbound API for
service ordering from their BSS.  There is no specification of how
these interfaces can be aligned with YANG service and network models.
Operators must either pay commercial OSS/BSS vendors to build bespoke
interfaces or build and maintain their own adaptation layer.  The
absence of a defined API creates integration complexity, lack of
reusability, vendor lock-in risk, and inconsistent implementations
across deployments.

#  Insufficient Guidance for Implementing YANG-based Orchestration

With YANG [RFC7950] and the Network Management Datastore Architecture
(NMDA) [RFC8342], the IETF has standardized a clear operational model
for exposing configuration and operational state from an individual
NETCONF/RESTCONF server.

YANG has since gained widespread adoption as a schema language for
describing the data model at various abstraction layers, above the
network devices themselves.  In other words, YANG is increasingly
used to define the schemas for OSS systems, orchestrators, and
controllers.  A prime example are the IETF LxSM and LxNM models.

A variety of Informational RFCs, including The YANG Module
Classification [RFC8199], Service Models Explained [RFC8309], and A
Framework for Automating Service and Network Management with YANG
[RFC8969] have advanced the classification of, and relationships
between YANG modules as well as the software components that
implement them.

Operators consistently report they require more precise guidelines,
and a much more concrete service stack.  This includes a requirement
for clear guidelines on how and when to combine IETF standardized
models with vendor models and user models at each layer.  Further
guidance is needed on the interactions between service models and
network models.  Previous IETF work has attempted to define an exact
mapping between these layers, which was determined to be impractical,
yet guidance on how to manage these interactions is still needed.

## Other Southbound Management Interfaces

Operators depend on a heterogeneous mix of network devices, and
network controllers, some of which are YANG model-driven, and others
that are not.  Vendor-specific APIs, and legacy management mechanisms
such as CLI and SNMP remain prevalent.  A mix of these interfaces is
common even within a single deployment.

Even where devices are YANG model-driven, the device models in use
are not uniform.  Operators combine IETF device models, OpenConfig
models [OPENCONFIG], and vendor-native models, often within the same
network and sometimes on the same device.  The orchestration stack
has to map service and network abstractions onto each of these model
sets.

Operators require a standardized approach to integrating non-YANG
modeled devices into YANG-model driven orchestration systems.  This
includes the ability to apply a YANG-modeled intent to non-NETCONF/
RESTCONF devices, and to collect telemetry data from non-YANG modeled
devices in a way that can be correlated with YANG modeled service
state and performance data.

# Items for Future Study

The following problem areas were raised during the IETF126 ONSEN work
group meeting and subsequent mailing list exchanges.  They are
currently insufficiently developed or prioritized for inclusion in the
core problem statement.  They are documented here for completeness
and to solicit community input on whether and how they should be
addressed by ONSEN or other working groups.

## Quantum-Security Requirements in Service Models

An increasing number of customers require long-term data
confidentiality and protection against future quantum-computing
threats.  Current service models do not provide a way to express
quantum-security requirements or capabilities.  It is not yet clear
whether this is best addressed through extensions to existing models
or through new model constructs.  This item is considered lower
priority relative to the core problems above and may be revisited in
a later revision.

## Secure Handling of Secrets in Orchestration Workflows

Device-level configuration often requires credentials, authentication
keys, or other sensitive data.  There is currently no standardized
mechanism for referencing sensitive information securely across the
orchestration stack and resolving it only at the point of device
configuration.  Whether this belongs within the scope of ONSEN,
NETMOD, or another WG is an open question that requires further
discussion.

## Generic Abstraction-to-Underlay Mapping

Operators repeatedly encounter the challenge of mapping service-layer
abstractions to underlying infrastructure resources in a generic,
technology-independent way.  Existing work addresses this problem in
specific contexts (e.g., TE-based approaches in TEAS) but no broadly
applicable mechanism exists.  The ONSEN charter builds the abstraction
layer on device-level YANG models, leaves device-level and
technology-specific modeling to the respective working groups, and
places network topology models out of scope.  Defining new underlay or
topology representations is therefore out of scope for ONSEN.  What
may remain in scope is how service and network abstractions refer to
underlay resources that are modeled elsewhere.  For example, the SAP
model [RFC9408], which the charter lists for update, augments the
network topology model [RFC8345], and the network attachment circuit
model [RFC9835] augments both.  Both are therefore built on network
topology models, which the charter places out of scope.  Further
information from the community on the exact problem being identified
is needed before this item can be evaluated for inclusion.

## Absence of Reusable Service Configuration Constructs

The LxSM models do not provide templates or reusable constructs to
aid operators in reducing the input parameters required for common
site deployment patterns.  Operators must manually configure each
service instance, which increases the risk of misconfiguration and
reduces operational efficiency.

YANG Configuration Templates [I-D.tt-netmod-yang-config-templates],
being worked on in NETMOD, provide a generic mechanism for repetitive
YANG configuration instances.  The open question for ONSEN is whether
that mechanism is sufficient for common LxSM site deployment patterns,
or whether service-model-specific guidance or constructs are also
needed.

## Abstractions for Telco-Cloud Scenarios

Cloud-native networking and distributed cloud infrastructure are
reshaping how telecommunication services are deployed and operated.
Telco-Cloud environments span central data centers, edge sites, and
far-edge locations, and combine networking, compute, storage, and
application resources.

Emerging services require placement decisions that jointly consider
network and compute characteristics, but current workflows often depend
on multiple cloud managers, network controllers, monitoring systems,
and inventory repositories. This complexity can slow admission control
and service instantiation.  Better abstractions can provide a consistent
view of infrastructure capabilities so orchestration systems can make
faster decisions without exposing implementation detail.

# IANA Considerations

This memo includes no request to IANA.

# Security Considerations

This document describes problems and does not define any protocol or
data model.  It therefore introduces no new security considerations
by itself.  However, several of the problems it describes have
security implications that solutions will need to address:

- Exposing service state, SLO status, or service health to customers
  reveals information about the provider network.  Solutions need to
  control which information is exposed, and to whom.  [RFC9418]
  restricts access to assurance data for similar reasons.

- Northbound APIs toward OSS/BSS systems, and mappings to external
  frameworks such as the TM Forum APIs, add interfaces through which
  services can be ordered or modified.  Each of these interfaces needs
  authentication, authorization, and auditing consistent with the
  YANG-based interfaces it fronts.

- Orchestration workflows carry credentials and keys down to the
  devices (see the Secure Handling of Secrets in Orchestration
  Workflows section).
