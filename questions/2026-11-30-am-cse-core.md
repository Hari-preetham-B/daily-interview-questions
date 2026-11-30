# 2026-11-30 AM — CSE Core (Medium)

## Question
What is DNSSEC and how does it provide authentication of DNS responses? Briefly describe the key components (DNSKEY, RRSIG, DS records) and the process of validating a DNS answer using a chain of trust.

## Hint
Think about how DNS records are signed and how each zone can delegate trust to its child zone.

## Answer
DNSSEC (Domain Name System Security Extensions) adds digital signatures to DNS data, allowing resolvers to verify that a response has not been tampered with and originates from the claimed zone. Each zone publishes a DNSKEY record containing a public key, which is used to verify RRSIG records that sign the zone’s data. The parent zone includes a DS (Delegation Signer) record that contains a hash of the child’s DNSKEY, creating a chain of trust from the root to the queried domain. When a resolver receives a signed answer, it follows this chain: it retrieves the DS from the parent, validates it against the child’s DNSKEY, then validates the RRSIG of the answer using the child’s public key. If all signatures chain back to a trusted root, the response is considered authentic.
