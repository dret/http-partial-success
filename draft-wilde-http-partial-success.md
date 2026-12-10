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
  RFC10008:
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
usable result together with one or more application-level errors
that prevented the request from being fulfilled completely. The code conveys
nothing that the response content does not already carry; it exists so that
intermediaries and telemetry, which observe status codes but do not parse
content, can distinguish a fully successful operation from a partially
successful one.

--- middle

# Introduction {#intro}

A single HTTP request can contain interrelated data requests. For example, a
service might return a list of products and their prices. If the server fails to
retrieve pricing information, the list of products may still be useful. The
server may choose to send a HTTP response containing the products along with an
explanation of the missing prices.

A 200 (OK) response can carry this result, but suggests (incorrectly) the
response completed with success. The access log and intermediaries do not
observe the caveat, and for a cacheable method such as GET or QUERY
({{RFC10008}}) it can also allow an intermediary to assign a heuristic freshness
lifetime. If the failure to retrieve pricing information is temporary, the
intermediary could keep serving the result with missing prices after the pricing
service recovers.

A 5xx response would convey failure of the request as a whole, and a client
might consequently discard the products.

294 (Partial Success) reports the partial outcome at the HTTP layer, preserves
successful-response handling, and gives intermediaries no basis for heuristic
caching from the status code alone ({{intermediaries}}).

## Existing Practice {#practice}

The September 2026 edition of {{GRAPHQL-HTTP}} recommends 294 for a GraphQL
execution result with partial data and errors when using
`application/graphql-response+json`. The following example identifies which
price could not be retrieved:

~~~ json
{
  "data": {"products": [{"name": "Tea", "price": null}]},
  "errors": [{"message": "Price unavailable",
              "path": ["products", 0, "price"]}]
}
~~~

GraphQL clients consuming this media type determine the outcome from the
response content regardless of the status code, but intermediaries can now
understand the partially successful nature of the response without needing to
process the response body.

## Scope {#scope}

This code applies to the outcome of one request. The application defines what
constitutes a result, how an error is represented, and whether the result
remains usable. No particular HTTP method, media type, or error format is
required.

294 partial success is relevant where nested parts of a request may fail, yet
the request as a whole may still succeed. Indicating the status of independent
or sibling data queries within a request may be better served by 207
(Multi-Status).

A response that ends prematurely in transit is a message framing or transport
failure and does not indicate partial success.


# Conventions and Definitions

{::boilerplate bcp14-tagged}


# The 294 (Partial Success) Status Code {#code}

The 294 (Partial Success) status code indicates that the server accepted the
request, attempted the requested operation, and produced a usable result despite
one or more errors that prevented complete fulfilment. A server MUST NOT use 294
solely because it can supply an explanation for rejecting a request.

The response content, when permitted by the request method, MUST convey the
partial outcome according to the application's semantics. A recipient can use
that content to determine what succeeded and what failed. Method-specific rules,
including the absence of response content for HEAD, still apply.

294 requires no additional request or response header fields. It implies no
association between the content and an identified resource beyond the rules in
{{Section 6.4.2 of RFC9110}}.


# Relationship to Existing Status Codes {#existing}

* 200 (OK) can carry the same result. An observer recording only 200 cannot
  distinguish this outcome from complete success.
* 203 (Non-Authoritative Information) reports that a transforming proxy modified
  an origin server's 200 response. An origin server reporting a failed price
  lookup has performed no such transformation.
* 206 (Partial Content) fulfils a range request for part of a selected
  representation. A recipient can use range metadata to place those bytes in the
  representation. There is no corresponding byte range for a price that the
  origin could not obtain.
* 207 (Multi-Status) reports individual statuses for multiple independent
  operations, as described in {{not-207}}. 294 (Partial Success) reports the
  overall outcome of a request, including when parts of the requested work
  depend on one another.
* 4xx and 5xx remain appropriate when the request as a whole fails. An error
  while evaluating one part of an accepted operation need not make its other
  results unusable.


# Design Considerations {#design}

## Client Behaviour and the Case for a Status Code {#client}

A client that recognises 294 can distinguish partial success before decoding the
content, for example to mark a request in a network inspector. An application
that needs to know which values it can display still needs to interpret the
result. A client that does not recognise 294 handles it as equivalent to 200
under {{Section 15 of RFC9110}}.

The original use case was an operator trying to count requests that encountered
execution errors. Access logs and gateway metrics commonly record the status
code. Counting 294 separately lets the operator detect a failing dependency even
when every request still returns a usable result. It also avoids collecting
response bodies, which can be large or sensitive. A dashboard that groups all
2xx responses together can continue to do so.

## Why This Is Not 207 {#not-207}

207 can accompany complete success, partial success, or failure. Its semantics
concern multiple independent operations. The default WebDAV multistatus
representation identifies resources by href and conveys status for resources or
properties ({{Section 11.1 of RFC4918}} and {{Section 13 of RFC4918}}).

In the product example, resolving a price depends on first resolving the
product. There need be no separately addressable price resource and no HTTP
status for the failed lookup. Assigning 207 would neither identify the mixed
outcome to a log reader nor supply the per-resource statuses a WebDAV client
expects. A batch API that actually reports multiple independent statuses has a
different use case.

## Why Not a Response Header {#not-header}

A response header accompanying 200 could convey the distinction to a recipient
configured to read it. Such a field would be useful in a deployment that
controls both ends. It would require each logging or monitoring system to start
recording that field, including before an incident if the operator wants to
investigate it retrospectively. A distinct status exposes the outcome in the
status field already recorded for each request, while retaining the 2xx
behaviour of existing clients.

A new response header on a 200 (OK) response would leave the response eligible
for heuristic caching under the usual rules. With 294 (Partial Success), the
status code itself provides no basis for heuristic caching ({{intermediaries}}).


# Intermediary, Cache, and Retry Considerations {#intermediaries}

294 is not heuristically cacheable. Storage and reuse are governed by the
request method and {{RFC9111}}. For example, a cache can store a response to GET
with explicit freshness information if the other storage requirements are met.
Treating an unfamiliar 294 as a success does not give it the heuristic
cacheability of 200.

Intermediaries sometimes apply policy to an explicit list of status codes. A
proxy might forward 294 and its body intact yet omit a header it normally adds
to 200. If that header enables cross-origin access, browser code can lose access
to results that report errors. Operators should check the response as received
by the client, including headers and cache behaviour, when enabling 294.

294 supplies no retry instruction. In particular, an operation might have
committed a change before it encountered an error producing the response.
Repeating the whole request could apply that change twice. Clients considering a
retry need to use the method's idempotency semantics and their knowledge of the
operation ({{Section 9.2.2 of RFC9110}}).


# Security Considerations {#security}

Any party able to observe a response status can learn that the operation
encountered an application-level problem, even without access to the content.


# IANA Considerations {#iana}

IANA is requested to register the 294 (Partial Success) status code in the
"HTTP Status Codes" registry [HTTP-STATUS]. TODO: registration template.


--- back

# Open Issues {#open}
{:numbered="false"}

This section is for discussion and is to be removed before publication.

* What deployment experience beyond GraphQL supports a generic status code?
  Examples in which a client acts on the distinction, and cases where an
  existing status or header was sufficient, would help evaluate the proposal.
* Should IANA assign 294? {{Section 16.2.2 of RFC9110}} advises deferring a
  numeric choice pending consensus for codes without wide deployment. The
  number here reflects the published GraphQL specification. Reports from
  independent deployments, including failures, would help assess the cost
  of retaining or changing it.


# Acknowledgments
{:numbered="false"}

The status code specified in this document originates with the GraphQL over
HTTP specification [GRAPHQL-HTTP]. Its editors and the GraphQL Working Group
identified the problem, considered and set aside the existing status codes,
chose the value 294, and documented the reasoning that this document
generalizes. This document adds only the separation of that work from GraphQL
and its presentation as a protocol-independent registration.
