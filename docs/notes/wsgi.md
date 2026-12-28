# wsgigate reading notes: PEP 3333 (rest) and RFC 3875 section 4.1 (rest)

> Reader's notes, 2026-12-27. Written by a research subagent for this plan and kept as it wrote them. The plan's
> session spot-checked `QUERY_STRING` and `CONTENT_LENGTH` (RFC 3875 sections 4.1.7, 4.1.2) and the rule on callables (PEP 3333 section 4) against the source and each held; the rest is unchecked. Where a
> note and the source disagree, the source wins. What the plan took from these notes is in `../sources.md`.

Read on 2026-12-27 through the `primarysource` tools only (`pep_outline`, `pep_read`, `rfc_read`, `rfc_errata`).
PEP 3333 edition: `pep` collection, commit 155e5bee7d98. RFC 3875 header as returned: INFORMATIONAL, 2004-10,
current. Nothing under `D:\code` was edited.

Every quotation below is copied from the tool output; the ref follows it. Lines marked **Reading:** are my
inference for this gateway, not text of either document.

## 0. What was read, and what was not

Read in whole this session:

- PEP 3333 sections 1, 2, 3, 4 (intro), 4.1, 4.2, 4.4, 7, 8, 10 (References).
- PEP 3333 sections 4.3, 5 to 5.8 and 6 to 6.5 were re-read, only to find every RFC 2616 citation.
- RFC 3875 sections 4.1.2, 4.1.3, 4.1.4, 4.1.6, 4.1.7, 4.1.8, 4.1.9, 4.1.10, 4.1.12, 4.1.15, 4.1.16, 4.1.17.
- RFC 3875 errata, status `all`: three on file.

Not read, or not fully available:

- PEP 3333 section 0 (the header block) and section 9 (Acknowledgements), section 11 (Copyright).
- The errata tool cut the `notes` of errata 3556 and 5266 with an ellipsis, and for 3556 gave "should say: [see
  below]" without the text below. The corrected text of 3556 was therefore **not** read. Two calls with a larger
  token limit returned the same cut text.
- RFC 3875 sections outside 4.1 (3.3 Script-URI, 4.3 methods, 6.3.3, and others that 4.1.x points to) were not
  read.
- RFC 2616's status was not checked with `rfc_info` (not among the tools allowed for this task); "obsolete" rests
  on `wsgigate/docs/sources.md`. No RFC 9110 or RFC 9112 section was looked up, so no replacement section is
  named here.
- The outline's answer to the task's questions: section 4.4 exists ("Middleware: Components that Play Both
  Sides"). "A Note On String Types" is 4.1. Unicode is 5.4, error handling 5.5, `write()` 5.3.2, buffering 5.3:
  all inside the range already read, none outside it.

## 1. PEP 3333, sections 1 to 4.2, 4.4, 7, 8

### Section 1, Preface

- "Under Python 3, however, your app or server must also follow the rules outlined in the sections below titled,
  `A Note On String Types`_, and `Unicode Issues`_." (pep:3333§1). So 4.1 is normative for a Python 3 server,
  not background.
- "If your 2.x application or server is compliant to PEP \333, it is also compliant with this PEP." (pep:3333§1)

### Section 2, Abstract

One sentence, nothing normative (pep:3333§2).

### Section 3, Original Rationale and Goals

No requirement on a server. Two statements bear on the plan:

- Deployment is left to the server: "the current version of WSGI does not prescribe any particular mechanism for
  "deploying" an application" and this "is necessarily implementation-defined by the server or gateway"
  (pep:3333§3). **Reading:** the runner's `module:callable` argument is the gateway's own choice; no rule
  constrains it.
- Middleware should "look like an application to their containing server" (pep:3333§3).

### Section 4, Specification Overview

- Must not: "a server, gateway, or application that is invoking a callable **must not** have any dependency on
  what kind of callable was provided to it. Callables are only to be called, not introspected upon."
  (pep:3333§4). **Reading:** the runner may not inspect the application's signature, check that it is a
  function, or call anything but the object itself. This is not a row in `PLAN.md` today; it belongs with
  `wsgi.call`.
- How the object is supplied: "The specifics of how that object is provided are up to the server or gateway."
  (pep:3333§4)

### Section 4.1, A Note On String Types

- Two kinds of string. Native strings "are always implemented using the type named ``str``" and "are used for
  request/response headers and metadata"; bytestrings "are implemented using the ``bytes`` type in Python 3" and
  "are used for the bodies of requests and responses" (pep:3333§4.1).
- Must: "the *content* of native strings must still be translatable to bytes via the Latin-1 encoding!"
  (pep:3333§4.1).
- Definition used through the whole PEP: "where you see the word "string" in this document, it refers to a
  "native" string, i.e., an object of type ``str``" (pep:3333§4.1).

**Reading:** this agrees with row `wsgi.latin1` (5.4). It adds that the rule covers *metadata* as well as fields:
every CGI value and `wsgi.url_scheme`. It does not say whether a server's own extension values (the context keys)
are "strings referred to in this specification"; 5.4's wording is "all "strings" referred to in this
specification" (pep:3333§5.4). A context value with a code point above U+00FF (an account's display name, say) is
therefore a decision for the plan, not something the PEP settles.

### Section 4.2, The Application/Framework Side

- "The application object is simply a callable object that accepts two arguments." (pep:3333§4.2)
- Must (on the application): "Application objects must be able to be invoked more than once" (pep:3333§4.2).
  **Reading:** a server may call the one object for every request and from every worker; it need not re-import.
- The example class shows that the return value may be an instance whose `__iter__` calls `start_response`, the
  case 5 covers with "servers **must not** assume that ``start_response()`` has been called before they begin
  iterating" (pep:3333§5).

### Section 4.3 (already read; one point noticed while re-reading)

The example gateway's comment says header checking "should happen here, *after* the headers are set. That way,
if an error occurs, start_response can only be re-called with exc_info set." (pep:3333§4.3). **Reading:** it is
a code comment in an example, not a requirement, but it fixes the order row `wsgi.fields` should test: store,
then validate, so a rejected first call still counts as a call.

### Section 4.4, Middleware

- Should: the presence of middleware "is transparent to both the "server/gateway" and the
  "application/framework" sides of the interface, and should require no special support." (pep:3333§4.4)
- Must (on middleware): "middleware must conform to the restrictions and requirements of both the server and
  application sides of WSGI." (pep:3333§4.4)
- Listed uses include "Routing a request to different application objects based on the target URL, after
  rewriting the ``environ`` accordingly" and "Load balancing and remote processing, by forwarding requests and
  responses over a network" (pep:3333§4.4).

**Reading:** `wsgigate` is a server, not middleware, so the stricter middleware rules of 5.3.1 do not bind it.
What binds it is the consequence: an application handed to the runner may be a middleware stack that rewrites
`environ`, replaces `start_response`, and wraps the iterable. Nothing in the adapter may rely on `environ` being
unchanged after the call, on the iterable being the application's own type, or on identity of the callable. The
context keys can be deleted or overwritten by middleware inside the application's process; requirement 1 of the
plan (the context comes only from the context frame) holds up to the call and no further.

### Section 7, Questions and Answers

Explanatory, but three answers fix intent:

- Q1, why a real `dict`: "making a dictionary mandatory simplifies the specification and guarantees
  interoperability", and custom variables inside `environ` are "the recommended approach for offering any such
  value-added services" (pep:3333§7). **Reading:** supports carrying the context as plain `environ` keys.
- Q3, `close()`: it "allows an application to release critical resources at the end of a request"
  (pep:3333§7).
- Q7, `wsgi.run_once`: "it's merely a suggestion to the application", and an application "should not assume that
  it will definitely not be run again" (pep:3333§7). **Reading:** a long-lived worker sets it false.
- Q5 says the CGI variables were chosen because "existing web servers know how to generate CGI variables"
  (pep:3333§7); it gives no extra rule for them.
- Q6: the status string's reason phrase is the application's job, to avoid "requiring them to have a table of
  numeric statuses and corresponding messages" (pep:3333§7). **Reading:** the adapter parses the three digits
  and passes or drops the phrase; it needs no table.

### Section 8, Proposed/Under Discussion

Open items, no requirement: "Should ``wsgi.input`` be an iterator instead of a file? This would help for
asynchronous applications and chunked-encoding input streams." (pep:3333§8). **Reading:** the PEP itself records
that request content without a declared length is an unsolved case. See CONTENT_LENGTH below.

### Section 10, References

The footnotes returned are 1, 2, 5, 6 and 7. Footnote 2, the CGI specification 5.1 points to, is "The Common
Gateway Interface Specification, v 1.1, 3rd Draft" at `draft-coar-cgi-v11-03` (pep:3333§10). **PEP 3333 does not
cite RFC 3875 at all**: its CGI reference is an Internet-Draft. Using RFC 3875 for the variable definitions is
the plan's choice (reasonable, RFC 3875 being the published CGI 1.1), and `docs/sources.md` should say so.
RFC 2616 has no footnote; it is cited inline (next section).

## 2. Every place PEP 3333 cites RFC 2616

Found by reading sections 1 to 8 and 10 in whole. Sections 1, 2, 3, 4, 4.1, 4.2, 4.3, 4.4, 5 (intro), 5.1, 5.3,
5.3.1, 5.3.2, 5.5, 5.8, 6.1 to 6.5, 7, 8 and 10 contain no citation of it. Nine mentions in five sections:

| # | Where | What is cited | Quotation |
|---|---|---|---|
| 1 | 5.2 | RFC 2616 section 6.1.1, status code and reason phrase | "(See :rfc:`2616`, Section 6.1.1 for more information.)" (pep:3333§5.2) |
| 2 | 5.2 | RFC 2616 section 4.2, field-name | "a valid HTTP header field-name (as defined by :rfc:`2616`, Section 4.2)" (pep:3333§5.2) |
| 3 | 5.2.1 | RFC 2616 section 3.6.1, chunked coding (link target) | ":rfc:`"chunked encoding"<2616#section-3.6.1>`" (pep:3333§5.2.1) |
| 4 | 5.2.1 | RFC 2616 as a whole | "the server **must** comply fully with :rfc:`2616` when doing this" (pep:3333§5.2.1) |
| 5 | 5.4 | RFC 2616 on encoding of status and fields | "**must** follow :rfc:`2616` with respect to encoding" (pep:3333§5.4) |
| 6 | 5.6 | RFC 2616 sections 8.2.3 and 10.1.1, Expect and 100 | "see :rfc:`2616`, sections 8.2.3 and 10.1.1" (pep:3333§5.6) |
| 7 | 5.7 | RFC 2616 section 1.3, "gateway" and "origin server" | "(See :rfc:`2616`, section 1.3, for the definition of these terms.)" (pep:3333§5.7) |
| 8 | 5.7 | RFC 2616's term hop-by-hop | "what :rfc:`2616` calls "hop-by-hop" headers do not apply to WSGI internal communications" (pep:3333§5.7) |
| 9 | 5.7 | RFC 2616 section 13.5.1, the hop-by-hop list (link target) | ":rfc:`"hop-by-hop" headers <2616#section-13.5.1>`" (pep:3333§5.7) |

Count by section: 5.2 two, 5.2.1 two (one paragraph), 5.4 one, 5.6 one, 5.7 three (two paragraphs).

Two of these are normative on the server, not just pointers: row 4 (only if the gateway itself applies the
chunked coding; here the edge and `httpkit` do, so it lands on them) and row 5 (binds the application, and the
adapter that checks it). Row 5 continues "they must either be ISO-8859-1 characters, or use :rfc:`2047` MIME
encoding" (pep:3333§5.4): a second dated reference, RFC 2047 encoded words in field values, whose current
standing was not checked.

Row 9 matters most for row `wsgi.fields`: the set of fields the adapter refuses is defined by a section of an
obsolete RFC. Which current document lists them was not looked up here.

RFC 3875 leans on the same generation of documents: section 4.1.3 cites "section 3.7 of the HTTP/1.1
specification [4]" (RFC3875§4.1.3¶3), 4.1.12 "section 5.1.1 of the HTTP/1.1 specification [4]"
(RFC3875§4.1.12¶3), 4.1.7 "section 3 of RFC 2396 [2]" (RFC3875§4.1.7¶2), 4.1.8 "RFC 3513 [15]"
(RFC3875§4.1.8¶3). Reference [4] was not resolved (the references section was not read).

## 3. RFC 3875 section 4.1: the remaining variables

For each: the definition, whether it must be set under RFC 3875, what PEP 3333 5.1 says, and how a gateway whose
only peer is the edge on a local socket should fill it. Common ground for the last column: PEP 3333 says
"missing variables (such as ``REMOTE_USER`` when no authentication has occurred) should be left out of the
``environ`` dictionary" and "It is a violation of this specification for *any* CGI variable's value to be of any
type other than ``str``" (pep:3333§5.1); a server "**should** attempt to provide as many other CGI variables as
are applicable" and "**should** document what variables it provides" (pep:3333§5.1).

**Reading that applies to all of them:** `wsgigate` sees a Unix socket whose peer is the edge. It cannot observe
any property of the client's connection, so every connection-derived value (`REMOTE_ADDR`, `SERVER_PORT`,
`SERVER_PROTOCOL`, the scheme) either arrives over the gateway from the edge or is absent. Its own socket's peer
address and its own process's notion of host and port are never correct values. And the plan's diagram has a
reverse proxy in front of the edge, so even the edge's TCP peer is the proxy, not the browser: which hop's
address and port count as "the client" is the kit's decision, to be stated once and carried in the frame.

### 4.1.2 CONTENT_LENGTH

- Definition: "the size of the message-body attached to the request, if any, in decimal number of octets"
  (RFC3875§4.1.2¶1). Syntax `"" | 1*digit`.
- Must: "The server MUST set this meta-variable if and only if the request is accompanied by a message-body
  entity." (RFC3875§4.1.2¶3)
- Must (lower case in the RFC): the value "must reflect the length of the message-body after the server has
  removed any transfer-codings or content-codings" (RFC3875§4.1.2¶3).
- PEP 3333: "The contents of any ``Content-Length`` fields in the HTTP request. May be empty or absent."
  (pep:3333§5.1)
- **Reading:** the two definitions differ exactly where this design is exposed. The edge removes the chunked
  coding before the content frames. Under RFC 3875 the variable is the decoded length and is required whenever
  there is content; under the PEP it is the request's field, which a chunked request does not have. The gateway
  can satisfy both only if the edge knows the decoded length before the head frame goes out (it has buffered the
  content, or the request carried `Content-Length`). If content is streamed with no known length,
  `CONTENT_LENGTH` must be absent, the RFC's "if and only if" is not met, and an application that follows the
  PEP's "**should not** attempt to read more data than is specified by the ``CONTENT_LENGTH`` variable"
  (pep:3333§5.1) reads nothing. PEP section 8 lists this as open. The plan should pick one: the edge always
  supplies a length for requests with content, or the documentation says chunked request content is visible only
  to applications that read `wsgi.input` to end of file. Also: if the edge ever removed a content-coding, the
  value would have to be the decoded size; the plan does not say the edge does that.
- The value comes from the head or context frame as decimal digits; never recomputed from a client field the
  application could also see with a different value (`HTTP_CONTENT_LENGTH` should not exist beside it).

### 4.1.3 CONTENT_TYPE

- Definition: "If the request includes a message-body, the CONTENT_TYPE variable is set to the Internet Media
  Type [6] of the message-body." (RFC3875§4.1.3¶1)
- Must: "The server MUST set this meta-variable if an HTTP Content-Type field is present in the client request
  header." (RFC3875§4.1.3¶10)
- May / should: with content but no field the server "MAY attempt to determine the correct content type,
  otherwise it should omit this meta-variable" (RFC3875§4.1.3¶10). "There is no default value for this variable."
  (RFC3875§4.1.3¶4)
- PEP 3333: "The contents of any ``Content-Type`` fields in the HTTP request. May be empty or absent."
  (pep:3333§5.1)
- **Reading:** copy the request's `Content-Type` field value from the head frame, unchanged, as ISO-8859-1.
  Never guess a type: omit when the field is absent. Nothing here depends on the client connection. The charset
  defaulting rules in ¶5 to ¶9 are for the script, not the server.

### 4.1.4 GATEWAY_INTERFACE

- Must: "The GATEWAY_INTERFACE variable MUST be set to the dialect of CGI being used by the server to
  communicate with the script." (RFC3875§4.1.4¶1). Syntax `"CGI" "/" 1*digit "." 1*digit`.
- Must not: leading zeros "MUST NOT be generated by the server" (RFC3875§4.1.4¶3). "This document defines the
  1.1 version of the CGI interface." (RFC3875§4.1.4¶4)
- PEP 3333: not in the required list of 5.1; it falls under "as many other CGI variables as are applicable"
  (pep:3333§5.1).
- **Reading:** no CGI dialect is spoken here; the application is called through WSGI, and `wsgi.version` is the
  interface marker the PEP requires. Two defensible choices: omit it (not applicable), or set `CGI/1.1` for
  frameworks that look for it. It is a constant either way and independent of the client connection. A decision
  for the owner; what other WSGI servers do was not read.

### 4.1.6 PATH_TRANSLATED

- Definition: "derived by taking the PATH_INFO value, parsing it as a local URI in its own right, and performing
  any virtual-to-physical translation appropriate to map it onto the server's document repository structure"
  (RFC3875§4.1.6¶1).
- Should: "The server SHOULD set this meta-variable if the request URI includes a path-info component."
  Must: "If PATH_INFO is NULL, then the PATH_TRANSLATED variable MUST be set to NULL (or unset)."
  (RFC3875§4.1.6¶16)
- The RFC's own caveat: "implementation-defined; CGI scripts which use this variable may suffer limited
  portability" (RFC3875§4.1.6¶15).
- PEP 3333: "web servers that do not publish files will not be able to provide a meaningful ``DOCUMENT_ROOT`` or
  ``PATH_TRANSLATED``" (pep:3333§5.1).
- **Reading:** never set. Neither the edge nor `wsgigate` has a document repository, and a file path derived from
  request input is something the threat model would not want to hand out. Document the omission.

### 4.1.7 QUERY_STRING

- Definition: "a URL-encoded search or parameter string" (RFC3875§4.1.7¶1); "The QUERY_STRING value is
  case-sensitive." (RFC3875§4.1.7¶2); it "provides the query-string part of the Script-URI"
  (RFC3875§4.1.7¶5).
- Must: "The server MUST set this variable; if the Script-URI does not include a query component, the
  QUERY_STRING MUST be defined as an empty string ("")." (RFC3875§4.1.7¶6)
- PEP 3333: "The portion of the request URL that follows the ``"?"``, if any. May be empty or absent."
  (pep:3333§5.1)
- **Reading:** the PEP permits leaving it out and `PLAN.md` says "when not empty"; RFC 3875 requires it always,
  empty if need be. Setting it always (to the empty string when there is no query) satisfies both and costs
  nothing; the plan's wording should change. The value is the raw, still percent-encoded query from the request
  target as the edge parsed it, not decoded and not normalised (it is case-sensitive). It must be the same
  string the edge's guards saw (6.3 rebuilds the URL from it).

### 4.1.8 REMOTE_ADDR

- Must: "The REMOTE_ADDR variable MUST be set to the network address of the client sending the request to the
  server." (RFC3875§4.1.8¶1). Syntax: `hostnumber`, an IPv4 dotted quad or an IPv6 address; "The format of an
  IPv6 address is described in RFC 3513 [15]." (RFC3875§4.1.8¶3)
- PEP 3333: not in the required list; covered by "as many other CGI variables as are applicable"
  (pep:3333§5.1).
- **Reading:** required by CGI, optional by WSGI. `wsgigate` cannot produce it; only the edge holds a peer
  address. Fill it from a field of the context frame if the kit's gateway carries one, as a bare address with no
  port, brackets or zone. Never from the gateway socket's peer, and never from a request field such as
  `X-Forwarded-For` read in Python: that would be trusting an `HTTP_` variable, which the plan forbids. Whether
  the edge reports its TCP peer (the reverse proxy) or a proxy-supplied client address it has validated is the
  kit's decision. If the frame carries no address, omit the variable and document that, per the PEP's "should be
  left out". Note the plan's requirement 4 (nothing from the context is logged) then covers this value too.
  The ABNF has no form for a Unix-socket peer, so nothing describing the local hop fits here.

### 4.1.9 REMOTE_HOST

- Definition: "the fully qualified domain name of the client sending the request to the server, if available,
  otherwise NULL" (RFC3875§4.1.9¶1). Syntax `"" | hostname | hostnumber`.
- Should / may: "The server SHOULD set this variable. If the hostname is not available for performance reasons
  or otherwise, the server MAY substitute the REMOTE_ADDR value." (RFC3875§4.1.9¶3)
- **Reading:** a reverse lookup needs the network, which the confined process does not have, and the edge has no
  reason to do one. Either omit it, or set it equal to `REMOTE_ADDR` when that is present (the RFC allows the
  substitution). Omitting is the smaller surface; say which in the documentation.

### 4.1.10 REMOTE_IDENT

- May: it "MAY be used to provide identity information reported about the connection by an RFC 1413 [20] request
  to the remote agent, if available. The server may choose not to support this feature"
  (RFC3875§4.1.10¶1). "the level of trust reposed in it should be minimal" (RFC3875§4.1.10¶3).
- **Reading:** never set. Optional, needs an outbound connection to the client, and is untrustworthy by the
  RFC's own words.

### 4.1.12 REQUEST_METHOD

- Must: "The REQUEST_METHOD meta-variable MUST be set to the method which should be used by the script to
  process the request, as described in section 4.3." (RFC3875§4.1.12¶1). "The method is case sensitive."
  (RFC3875§4.1.12¶3). Syntax: `"GET" | "POST" | "HEAD" | extension-method`, the last being
  `"PUT" | "DELETE" | token`.
- PEP 3333: "This cannot ever be an empty string, and so is always required." (pep:3333§5.1)
- **Reading:** the method token from the head frame, byte for byte, no case folding. A frame with an empty
  method or one that is not a token is a malformed frame (close), not a request to pass on. Section 4.3, which
  this paragraph points to, was not read.

### 4.1.15 SERVER_PORT

- Must: "The SERVER_PORT variable MUST be set to the TCP/IP port number on which this request is received from
  the client." (RFC3875§4.1.15¶1); "this variable MUST be set, even if the port is the default port for the
  scheme" (RFC3875§4.1.15¶3). Syntax `1*digit`.
- PEP 3333: "``SERVER_NAME`` and ``SERVER_PORT`` are required strings and must never be empty." and "When
  ``HTTP_HOST`` is not set, these variables can be combined to determine a default." (pep:3333§5.1)
- **Reading:** required by both, as a `str` of digits, never an `int`. `wsgigate` has no TCP port (it listens on
  a Unix socket), so the value must come from the edge. Behind a reverse proxy the edge's own listening port is
  not the port the browser used; for 6.3's URL reconstruction to give the public URL when there is no `Host`
  field, the value should be the public port, which only configuration or the edge can know. The kit must carry
  it (frame or hello) or `wsgigate` must take it as a runner option; a hard-coded "80" or "443" would be a guess.
  Keep it consistent with `wsgi.url_scheme` and `SERVER_NAME`, which have the same source.

### 4.1.16 SERVER_PROTOCOL

- Must: "The SERVER_PROTOCOL variable MUST be set to the name and version of the application protocol used for
  this CGI request." May: "This MAY differ from the protocol version used by the server in its communication
  with the client." (RFC3875§4.1.16¶1). Syntax `HTTP-Version | "INCLUDED" | extension-version`.
- Protocol is not scheme: "a request that reaches the script with a protocol of "HTTP" may have used an "https"
  scheme" (RFC3875§4.1.16¶3).
- PEP 3333: "The version of the protocol the client used to send the request. Typically this will be something
  like ``"HTTP/1.0"`` or ``"HTTP/1.1"``" (pep:3333§5.1).
- **Reading:** the PEP narrows it to the client's request version, which only the edge knows; behind a reverse
  proxy the edge sees the proxy's version, and the RFC's "MAY differ" covers that. Take it from the head frame
  in the form `HTTP/x.y`. If the gateway does not carry it, a fixed `HTTP/1.1` is permitted by the RFC's
  wording but should be documented as fixed. It must not be the gateway protocol's own name: applications use
  it "to determine how to treat any HTTP request headers" (pep:3333§5.1).

### 4.1.17 SERVER_SOFTWARE

- Must: "The SERVER_SOFTWARE meta-variable MUST be set to the name and version of the information server
  software making the CGI request (and running the gateway)." Should: "It SHOULD be the same as the server
  description reported to the client, if any." (RFC3875§4.1.17¶1). Syntax `1*( product | comment )`.
- PEP 3333: not in the required list.
- **Reading:** a constant, not connection-derived. The SHOULD ties it to what the edge puts in the response's
  `Server` field; "if any" releases it when the edge sends none. Simplest conforming value: a product token for
  `wsgigate` and its version. Whether to disclose a version to application code at all is a small decision; it
  is not sent to the client by this variable. Erratum 5266 (below) concerns the separator between products.

### Summary table

| Variable | RFC 3875 | PEP 3333 5.1 | Source in this design | Suggested handling |
|---|---|---|---|---|
| `CONTENT_LENGTH` | MUST, iff there is content; decoded length | may be empty or absent | edge (head frame) | set when the edge knows the decoded length; otherwise absent, and say so |
| `CONTENT_TYPE` | MUST if the field is present | may be empty or absent | request field via head frame | copy; omit when absent |
| `GATEWAY_INTERFACE` | MUST | not listed | constant | owner decision: omit or `CGI/1.1` |
| `PATH_TRANSLATED` | SHOULD with path-info | named as not meaningful without files | none | never set |
| `QUERY_STRING` | MUST, empty string if none | may be empty or absent | request target via head frame | always set, raw |
| `REMOTE_ADDR` | MUST | not listed | edge only (context frame) | set if carried; else omit and document |
| `REMOTE_HOST` | SHOULD; MAY equal `REMOTE_ADDR` | not listed | none | omit, or copy `REMOTE_ADDR` |
| `REMOTE_IDENT` | MAY | not listed | none | never set |
| `REQUEST_METHOD` | MUST | always required | head frame | copy exactly |
| `SERVER_PORT` | MUST | required, never empty | edge or configuration | public port as digits in a `str` |
| `SERVER_PROTOCOL` | MUST; MAY differ from the client's | the client's version | edge (head frame) | copy; a fixed value only if documented |
| `SERVER_SOFTWARE` | MUST | not listed | constant | product token |

## 4. RFC 3875 errata (status `all`)

The tool reports "2 Held for Document Update, 1 Reported"; none is Verified.

- **eid 3556**, Held for Document Update, Technical, section 4.1.1 (`AUTH_TYPE`). Notes begin: "The current
  definition of AUTH_TYPE is flawed, namely then when several authentication methods have been used."
  Corrected text not shown by the tool. **Reading:** it does not change the plan's finding that the session
  account meets neither `AUTH_TYPE` nor `REMOTE_USER`; if anything it records that the variable was already
  ill-defined for layered authentication.
- **eid 5266**, Reported (not decided), Technical, section 4.1.17. Says `SERVER_SOFTWARE = 1*( product | comment )`
  should be `SERVER_SOFTWARE = 1*( *( SP | HT ) ( product | comment ) )`, because "actual usage separates
  products and comments with spaces". **Reading:** a single product token with no comment is valid under both
  the published and the proposed grammar, so use that.
- **eid 5880**, Held for Document Update, Editorial, section 4.3.2: "such a change in a database" should read
  "such as a change in a database". No effect.

## 5. Points for the plan that came out of this reading

1. `PLAN.md` says `QUERY_STRING` is put in `environ` "when not empty". RFC 3875 4.1.7 requires it always; set it
   always.
2. `CONTENT_LENGTH` for a request whose content had no `Content-Length` (chunked, decoded by the edge) is
   undecided, and PEP section 8 lists the underlying problem as open. Needs an ask to the kit: does the head
   frame carry a decoded length?
3. `REMOTE_ADDR`, `SERVER_PORT`, `SERVER_PROTOCOL`, `SERVER_NAME` and `wsgi.url_scheme` all have to cross the
   gateway from the edge, and with a reverse proxy in front each has two candidate values. The plan lists
   request id, origin, account, session kind and access as the context; it does not say the frame carries a
   client address, a port or a protocol version. Without them `SERVER_PORT` (required, never empty) cannot be
   filled honestly.
4. PEP section 4 forbids depending on the kind of callable; add to `wsgi.call`.
5. PEP 4.1 makes the Latin-1 rule cover metadata; whether it covers the gateway's own context values is not
   settled by the text.
6. PEP 3333's CGI reference is `draft-coar-cgi-v11-03`, not RFC 3875; record that `docs/sources.md` reads the
   RFC in its place.
7. Nine inline citations of RFC 2616 in 5.2, 5.2.1, 5.4, 5.6 and 5.7, plus RFC 2047 in 5.4; the hop-by-hop list
   that row `wsgi.fields` enforces is defined only by reference to RFC 2616 section 13.5.1. The replacement
   sections remain unread.
8. PEP 6.2 says servers "**should** support this by allowing an application's deployer to specify name-value
   pairs to be placed in ``environ``" and offers copying `os.environ` as the simplest case (pep:3333§6.2), while
   5.1 says `environ` "**may** also contain arbitrary operating-system "environment variables"" (pep:3333§5.1).
   The plan's requirement 5 (no copy of `os.environ`) is allowed by the "may", but the "should" then needs its
   own mechanism, such as a runner option for named pairs.
