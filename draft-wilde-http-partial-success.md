---
title: "An HTTP Status Code for Partial Success"
abbrev: "Partial Success"
category: std

docname: draft-wilde-http-partial-success-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
keyword:
 - http
 - status code
 - partial success
 - observability
venue:
  mail: "http-wg@hplb.hp.com"
  arch: "https://www.ics.uci.edu/pub/ietf/http/hypermail"
  github: "dret/http-partial-success"
  latest: "https://dret.github.io/http-partial-success/draft-wilde-http-partial-success.html"

author:
 -
    fullname: Erik Wilde
    organization: WunderGraph
    email: erik@wundergraph.com
 -
    fullname: Benjie Gillam
    organization: Graphile
    email: rfcs@benjie.dev

normative:
  RFC2119:
  RFC8174:
  RFC9110:
  RFC9111:

informative:
  RFC4918:
  RFC6585:
  RFC7120:
  GRAPHQL-HTTP:
    title: "GraphQL over HTTP"
    target: https://http-spec.graphql.org/September2026/
    author:
      - org: "GraphQL Foundation"
    date: 2026-09
  HTTP-STATUS:
    title: "Hypertext Transfer Protocol (HTTP) Status Code Registry"
    target: https://www.iana.org/assignments/http-status-codes/
    author:
      - org: "IANA"

...

--- abstract

This document defines the 294 (Partial Success) HTTP status code. It indicates
that the server received, understood, and accepted a request, applied or
attempted the requested semantics, and is returning content that carries a
usable result together with one or more application-level errors or omissions
that prevented the request from being fulfilled completely. The code conveys
nothing that the response content does not already carry; it exists so that
intermediaries and telemetry, which observe status codes but do not parse
content, can distinguish a complete response from an incomplete one

--- middle

# Introduction {#intro}

TODO

## Existing Practice {#practice}

TODO

## Scope {#scope}

TODO


# Conventions and Definitions

{::boilerplate bcp14-tagged}


# The 294 (Partial Success) Status Code {#code}

TODO


# Relationship to Existing Status Codes {#existing}

TODO


# Design Considerations {#design}

## Client Behaviour and the Case for a Status Code {#client}

TODO

## Why This Is Not 207 {#not-207}

TODO

## Why Not a Response Header {#not-header}

TODO


# Intermediary, Cache, and Retry Considerations {#intermediaries}

TODO


# Security Considerations {#security}

TODO


# IANA Considerations {#iana}

IANA is requested to register the 294 (Partial Success) status code in the
"HTTP Status Codes" registry [HTTP-STATUS]. TODO: registration template.


--- back

# Open Issues {#open}
{:numbered="false"}

TODO


# Acknowledgments
{:numbered="false"}

The status code specified in this document originates with the GraphQL over
HTTP specification [GRAPHQL-HTTP]. Its editors and the GraphQL Working Group
identified the problem, considered and set aside the existing status codes,
chose the value 294, and documented the reasoning that this document
generalizes. This document adds only the separation of that work from GraphQL
and its presentation as a protocol-independent registration.
