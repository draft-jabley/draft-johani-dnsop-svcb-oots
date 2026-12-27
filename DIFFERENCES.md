# Differences from the original

Compared with `draft-johani-dnsop-svcb-oots-00` (15 June 2026), which is the reference for SvcParamKey 12 in the IANA registry.

| Change | Reason |
|:--|:--|
| oots is described as a transitional layer on top of the base specification, with instructions for removing it. | When the transition is over, the document and the code that supports it can be forgotten. |
| The intended status is Experimental, not Standards Track, and there is a short description of the experiment. | oots is for experimenting with load. It is not meant for permanent use in production. |
| Resolvers using an oots record accept any certificate. | Certificates are validated against the TargetName, and an oots record doesn't have a useful one. oots only controls load in any case. The original doesn't discuss it. |
| Resolvers that insist on encryption and authentication ignore oots records. | The weights can send them to Do53, and connections are not authenticated. |
| Weights are relative. The share for a transport is its weight divided by the sum of all the weights. | The original says that each weight is a separate statement of confidence, as a percentage, and not an instruction on how to split queries. A resolver can't act on that consistently. |
| Weights can be from 0 to 255. | The original treats anything above 100 as 100. Relative weights have no natural maximum, and the field is already one octet. |
| The procedure for choosing a transport is specified, and is similar to SRV weights. | The original leaves it to the resolver. |
| If the chosen transport can't be used, the resolver uses Do53 and does not choose again. | Choosing again would send the other encrypted transports more than the operator asked for. |
| oots goes in a record of its own: SvcPriority 1, TargetName `.`, no other SvcParams. Resolvers that support oots use it and stop. Others skip it, because it has no `alpn`. In RFC 9460, `.` means the owner name of the record, so the text makes an exception: here it means the nameserver, whichever name the resolver has for it. | The original allows oots alongside `alpn` and other SvcParams. Keeping it separate means that it can be added and removed without touching the ordinary records. |
| `doh` is gone. | DoH needs a URI template, and an oots record has nowhere to put one. |
| A weight of 0 for Do53 no longer means that Do53 is unavailable. | The base specification says that Do53 is always available. |
| A malformed value causes the whole RRSet to be rejected. | RFC 9460 section 2.2 requires it. The original ignores only the one record. |

## Compatibility

The wire format has not changed, and neither has the codepoint. An implementation of the original can parse these records, but will interpret the weights differently. The description in the IANA registry would need to be updated.

## Open questions

1. **When to choose.** This text says once for each nameserver, until the TTL expires. That limits how many resolvers perform TLS handshakes. Choosing again for every query would give more accurate shares, but most busy resolvers would end up connecting.
2. **Default for Do53.** If Do53 is not listed, it has a weight of 100, as in the original. With relative weights it might be simpler to require it to be listed. There is a note in the draft that asks readers about this.
