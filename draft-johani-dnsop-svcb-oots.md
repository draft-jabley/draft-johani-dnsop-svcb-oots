---
title: "An SVCB Service Parameter for Opportunistic Operator-led Transport Signaling (oots)"
abbrev: "SVCB oots SvcParamKey"
category: exp

docname: draft-johani-dnsop-svcb-oots-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Operations and Management"
workgroup: "Domain Name System Operations"
keyword:
 - dns
 - svcb
 - transport

author:
 -
    fullname: Johan Stenstam
    organization: The Swedish Internet Foundation
    country: Sweden
    email: johan.stenstam@internetstiftelsen.se
 -
    fullname: Philip Homburg
    organization: NLnet Labs
    country: Netherlands
    email: philip@nlnetlabs.nl
 -
    fullname: Joe Abley
    organization: Cloudflare
    email: jabley@cloudflare.com

normative:
  I-D.johani-dnsop-transport-signaling:
    title: "Authoritative DNS Transport Signaling"
    author:
      - fullname: Johan Stenstam
      - fullname: Leon Fernandez
      - fullname: Erik Bergström
      - fullname: Philip Homburg
      - fullname: Sara Dickinson
      - fullname: Joe Abley
    date: 2026-12
    target: https://github.com/draft-jabley/draft-johani-dnsop-transport-signaling
    refcontent: "Unaffiliated side-project, not the Internet-Draft of the same name"

informative:

--- abstract

Operators of authoritative DNS servers can use SVCB records to publish
the encrypted transports that a nameserver accepts. An operator that is
still building capacity might want only some of its queries to arrive
over those transports.

This document specifies "oots", a Service Parameter Key for SVCB
records that allows an operator to publish the approximate share of
queries that resolvers should send using each transport. It is
intended for experiments with load during the transition to encrypted
transports, and not for permanent use in production.

--- note_Unaffiliated_Side_Project

This text is an unaffiliated side-project by Joe Abley. It is not a
revision of the Internet-Draft of the same name, and it has not yet
been discussed with the anarchic collective that wrote that draft. The
other authors are listed because this text is derived from their work.
They have not reviewed it, and should not be assumed to agree with it.
It has not been submitted to the IETF.

--- middle

# Introduction {#intro}

{{I-D.johani-dnsop-transport-signaling}} describes how the operator of an
authoritative nameserver uses SVCB records {{!RFC9460}} {{!RFC9461}} to publish
the encrypted transports that the nameserver accepts. Those records say that
a transport is available. They do not say how much use of it the operator is
ready for.

Encrypted transports cost a nameserver more than UDP does, particularly when
connections are being established. If many resolvers begin to use encrypted
transports as soon as a signal is published, a nameserver could be
overwhelmed by the number of TLS handshakes.

This document specifies the "oots" (Opportunistic Operator-led Transport
Signal) SvcParamKey, which allows an operator to ask resolvers to divide their
use of the available transports in approximate proportions. An operator can
begin with a small share for encrypted transports, and increase it over time.

This mechanism is experimental and transitional. It is designed so that it can be added to and
removed from an existing signal without affecting resolvers that do not support
it. When it is no longer needed, operators can stop publishing it, resolvers
can stop supporting it, and the mechanism described in
{{I-D.johani-dnsop-transport-signaling}} continues to work without it.

## The Experiment {#experiment}

The purpose of "oots" is to let operators of nameservers and resolvers find out
how encrypted transports behave under real load, while limiting the consequences
if they behave badly. It is a means of controlling load, and nothing else. In
particular, it does not provide for authentication of nameservers
({{authentication}}).

The experiment is intended to answer the following questions:

* Do the shares of queries and connections that nameservers receive
  approximate the weights that they publish?

* Does the use of weights allow operators to increase the use of encrypted
  transports without overloading their nameservers?

The experiment is over when operators no longer need to limit the use of
encrypted transports. It is not expected that "oots" will become a standard.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

The terms "nameserver name", "Do53" and "signal" are used as defined in
{{I-D.johani-dnsop-transport-signaling}}. SVCB terminology is used as described
in {{RFC9460}}.

oots record:
: A ServiceMode SVCB record that contains the "oots" SvcParam and is published
  as described in {{publishing}}.

# The "oots" SvcParamKey {#key}

The value of the "oots" SvcParam is a list of entries, each of which gives a
weight for one transport.

## Transport Identifiers {#identifiers}

| Identifier | Transport |
|:-----------|:----------|
| do53 | Do53 |
| dot | DNS over TLS {{!RFC7858}} |
| doq | DNS over QUIC {{!RFC9250}} |

DNS over HTTPS {{?RFC8484}} is not included, because a resolver needs a URI
template in order to use it ({{Section 5 of RFC9461}}), and an oots record has
nowhere to put one.

## Weights

A weight is an integer between 0 and 255, inclusive. Weights are relative. The
share of a nameserver's queries that the operator would like to receive over a
transport is the weight of that transport divided by the sum of the weights of
all the entries.

A weight of 0 means that resolvers should not choose the transport.

An "oots" SvcParam with no entry for Do53 is treated as if it had one with a
weight of 100. A transport other than Do53 with no entry has a weight of 0.

{:aside}
> Question for the reader: should an entry for Do53 be mandatory? The default weight
> of 100 dates from when weights were independent of each other, and meant that
> a nameserver could serve all of its queries over Do53. Now that weights are
> relative, the effect of the default depends on the other weights. Is it useful, or
> just annoying? If an entry for Do53 were mandatory, there would be no need for a
> default, and an "oots" SvcParam without one would be malformed.
>
> This note is to be removed before publication.

## Presentation Format

The presentation value is a comma-separated list of one or more entries. Each
entry is a transport identifier and a weight in decimal, separated by a colon.
The order of the entries is not significant. For example:

~~~
oots="do53:85,dot:5,doq:10"
~~~

This requests that about 85% of queries be sent using Do53, 5% using DoT and
10% using DoQ.

The weights in that example add up to 100, and so each one is the same as the
percentage that it requests. That is a coincidence. Weights are not percentages, and
do not have to add up to 100. In the following example they add up to 4:

~~~
oots="do53:2,dot:1,doq:1"
~~~

This requests that about 50% of queries be sent using Do53, 25% using DoT and
25% using DoQ.

Omitting Do53 does not mean that it receives whatever is left over from 100. In the
following example, Do53 has its default weight of 100, and the weights add up to 150:

~~~
oots="dot:50"
~~~

This requests that about 33% of queries be sent using DoT, and not 50%.

## Wire Format

The wire-format value is the concatenation of one or more entries, each of
which consists of:

* the length of the transport identifier in octets, as a 1-octet unsigned
  integer that is not 0;

* the transport identifier, in ASCII;

* the weight, as a 1-octet unsigned integer.

A value is malformed if it is empty, if it ends part of the way through an
entry, if the length of an identifier is 0, or if the same identifier appears
more than once. As specified in {{Section 2.2 of RFC9460}}, a client that finds a
malformed SvcParam rejects the entire RRSet. For a resolver, that means using
Do53.

An identifier that is not recognized does not make the value malformed.

# Publishing an oots Record {#publishing}

An operator that uses "oots" adds one record to the nameserver's signal. That
record

* MUST have a SvcPriority of 1,

* MUST have a TargetName of ".", which has the meaning described below, and

* MUST have "oots" as its only SvcParam.

In an oots record, a TargetName of "." refers to the nameserver itself.
Resolvers use the addresses of the nameserver, and not those of the owner name of
the oots record. This is an exception to {{Section 2.5.2 of RFC9460}}.

Because the record does not name the nameserver, the same oots record can be used
for a nameserver that is known by many names, by means of AliasMode records at
the signal names that correspond to them.

There MUST NOT be more than one oots record in a signal. Every other SVCB record
in the signal is an ordinary record, as described in
{{I-D.johani-dnsop-transport-signaling}}, and MUST have a SvcPriority greater
than 1. For example:

~~~ dns-rr
_dns.ns1.example.net. IN SVCB 1 . oots="do53:85,dot:5,doq:10"
_dns.ns1.example.net. IN SVCB 2 ns1.example.net. alpn=dot,doq
~~~

Transports with a weight greater than 0 MUST be available on their default
ports, at every address of the nameserver.

Resolvers that do not support "oots" use the ordinary records, and are not
limited by the weights. An operator that is not ready to serve those
resolvers over encrypted transports publishes the oots record alone:

~~~ dns-rr
_dns.ns1.example.net. IN SVCB 1 . oots="do53:85,dot:5,doq:10"
~~~

# Using an oots Record {#using}

## Finding the Record

A resolver that supports "oots" looks for an oots record before it processes the
rest of a signal. If it finds one, it uses that record and MUST ignore all of
the other records in the signal.

If it finds more than one, it MUST use Do53.

A resolver with a policy of using only transports that are encrypted and
authenticated MUST NOT use an oots record when acting under that policy, because an
oots record provides neither assurance. It ignores the oots record, and processes the
rest of the signal.

A resolver MUST ignore an "oots" SvcParam in a record that does not meet the
requirements in {{publishing}}, and process the signal as if the SvcParam were
not there.

A resolver that does not support "oots" ignores the oots record, because the
record has no "alpn" SvcParam ({{Section 4.1 of RFC9461}}), and continues with the
other records in the signal, if there are any. No change to such resolvers is
needed.

## Choosing a Transport {#choosing}

A resolver that uses an oots record SHOULD choose a transport as follows. The
procedure is similar to the one used with weights in SRV records
{{?RFC2782}}.

1. Calculate S, the sum of the weights of all the entries. Include the default
   entry for Do53, if there is no other, and entries with identifiers that are
   not recognized. If S is 0, use Do53.

2. Choose an integer R at random, uniformly, between 1 and S, inclusive.

3. Take the entries in any order, keeping a running sum of their weights. Choose
   the first entry for which the running sum is greater than or equal to R.

For example, with weights of 100, 35 and 197 for transports A, B and C, S is 332.
A is chosen if R is between 1 and 100, B if R is between 101 and 135, and C if
R is between 136 and 332.

If the resolver does not support the transport that was chosen, or fails to
connect using it, it uses Do53. It SHOULD NOT choose again from the remaining
entries, since that would send more queries over the other encrypted transports
than the operator asked for.

## When to Choose {#when}

A resolver SHOULD choose once for each nameserver, and use the transport
that it chose for every query it sends to that nameserver until the oots record
expires. It then obtains the signal again and makes a new choice.

Choosing in this way divides the population of resolvers between transports, so
that a small weight for an encrypted transport means that a small share of
resolvers establish connections. If resolvers chose again for every query, most
busy resolvers would soon choose each transport at least once, and nearly all
of them would establish connections, whatever the weights were.

## No Authentication {#authentication}

A resolver that connects to a nameserver using a transport chosen from an oots
record does not authenticate the nameserver. It MUST accept any certificate that
the nameserver presents. This is different from the use of ordinary records, which
requires authentication.

Resolvers authenticate a nameserver using the TargetName of an ordinary record
({{I-D.johani-dnsop-transport-signaling}}). The TargetName of an oots record is
always ".", which does not provide a name to validate a certificate against. The
nameserver name is not a substitute, because many different names can refer to the
same nameserver, and its operator does not generally know what they all are.

# Operational Considerations

## Accuracy

The weights are requests, and the results are approximate. Some resolvers will
not support "oots", and some send far more queries than others, so the share of
queries that a nameserver receives over a transport might be quite different
from the share that was requested. Operators should increase the weights of
encrypted transports in small steps, and observe the effect of each step before
taking the next.

The TTL of the signal limits how quickly a change in weights takes effect.
Operators might prefer a short TTL while weights are being adjusted.

## Ending the Transition

An operator that no longer needs to limit the use of encrypted transports:

1. makes sure that its nameservers present certificates that are valid for the
   TargetName of the ordinary records, since resolvers that use those records
   require it;

2. publishes ordinary records alongside the oots record, if they are not there
   already;

3. removes the oots record.

After that, the signal is an ordinary one, and resolvers treat it in the same
way whether or not they support "oots".

# Security Considerations

The considerations in {{I-D.johani-dnsop-transport-signaling}} apply.

An attacker that can modify a signal that is not protected by DNSSEC can change
the weights. By doing so, it can cause resolvers to use Do53, or cause more of
them to use an encrypted transport than the operator intended. The second might
contribute to overloading a nameserver, if the attacker can affect the responses
received by many resolvers. Signing the zone that contains the signal allows
validating resolvers to detect the change.

Connections made using an oots record are not authenticated
({{authentication}}), and an attacker on the path between a resolver and a
nameserver can impersonate the nameserver. The same is true of Do53, which a
resolver would otherwise use.

The weights do not protect a nameserver from clients that ignore them.
Nameservers that accept encrypted transports need to be able to limit the
resources used by connections, regardless of "oots".

# IANA Considerations

The "oots" SvcParamKey is already registered in the "DNS SVCB Service Parameter
Keys (SvcParamKeys)" registry. IANA is requested to update the entry as follows:

| Number | Name | Meaning | Change Controller | Reference |
|:-------|:-----|:--------|:------------------|:----------|
| 12 | oots | Relative share of queries requested for each DNS transport | IETF | this document |

--- back

# Acknowledgments
{:numbered="false"}

This text is derived from an earlier version of this document, written by the
other authors. That version acknowledged the contributions of Leon Fernandez,
Erik Bergström, Sara Dickinson and Joe Abley.

This version was prepared by Joe Abley with the help of an AI tool. Claude Code
(Claude Opus 5.6, Anthropic) was used to explore ideas, to research prior work,
to check statements about other documents and IANA registries, to check the
document for internal consistency, and to draft and edit text. It is difficult
to assess precisely how much each contributed.
