---
title: "An HTTP Status Code for Partial Success"
abbrev: "Partial Success"
category: std

docname: draft-wilde-http-api-partial-success-latest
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
  mail: ietf-http-wg@w3.org
  arch: https://lists.w3.org/Archives/Public/ietf-http-wg/
  github: dret/http-partial-success
  latest: https://dret.github.io/http-partial-success/draft-wilde-http-api-partial-success.html

author:
 -
    fullname: Erik Wilde
    organization: WunderGraph
    email: erik@wundergraph.com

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

TODO Abstract


--- middle

# Introduction {#intro}

TODO Introduction


# Conventions and Definitions

{::boilerplate bcp14-tagged}


# Security Considerations {#security}

TODO Security


# IANA Considerations {#iana}

IANA is requested to register the 294 (Partial Success) status code in the "HTTP Status Codes" registry [HTTP-STATUS].

TODO: registration template.

--- back

# Acknowledgments
{:numbered="false"}

TODO acknowledge.
