**MUST:** Providers MUST supply a Security Decision Record, in both human-readable and JSON formats, that includes at least all of the following information for each applicable FedRAMP rule:

**Applies to:** Class A, Class B, Class C (Providers)

**Audience:** General Provider Responsibilities. These rules apply to providers for FedRAMP Certifications of any type.

### Schema

```json
{
  "name": "FedRAMP Security Decision Record Schema",
  "url": "https://fedramp.gov/schemas/fedramp-security-decision-record-schema-2026-06-24.json"
}
```

## Class A



### Following information

- Explanation of how the rule is implemented, or an explanation of the reason and resulting risk to customers for not implementing the rule; partial implementations must include both.
- Any time a supporting document is referenced, they must be linked with a fully resolvable URI that takes the reader directly to supporting documentation in external security framework materials or supporting policies (if applicable).

### Notes

- Most rules are likely to be unique federal requirements and may not have direct equivalents in external security frameworks, but providers should still attempt to map external frameworks where it might be helpful (such as incident response activities which will be different from federal-specific requirements but still show alignment).
- In general, providers should include a sufficiently detailed summary that reviewers will not need to dig into the related security framework materials to understand the related decisions - just saying "see SOC 2 report" is not particularly helpful.
- Some rules are really straightforward though, and it's perfectly reasonable to provide a single sentence explaining a simple implementation or decision for a very simple rule.

## Class B



### Following information

- Explanation of how the rule is implemented, or an explanation of the reason and resulting risk to customers for not implementing the rule; partial implementations must include both.
- Verification that the implementation is appropriate for the rule, or that the reason for not implementing is accepted by a senior official.
- Validation that the implementation is in place and working as intended, or that the reason for not implementing is accepted by a senior official.
- Independent verification.
- Independent validation.
- Any responses or clarifications to the comments in the independent verification or validation.
- Rule-specific artifacts (if applicable).

## Class C



### Following information

- Explanation of how the rule is implemented, or an explanation of the reason and resulting risk to customers for not implementing the rule; partial implementations must include both.
- Verification that the implementation is appropriate for the rule, or that the reason for not implementing is accepted by a senior official.
- Validation that the implementation is in place and working as intended, or that the reason for not implementing is accepted by a senior official.
- Independent verification.
- Independent validation.
- Any responses or clarifications to the comments in the independent verification or validation.
- Rule-specific artifacts (if applicable).

## Defined terms

- **Security Decision Record (SDR):** A persistently maintained, verified, and validated record of the security decisions made by a provider over the lifecycle of a cloud service offering. The Security Decision Record replaces the traditional System Security Plan and documents how applicable FedRAMP Practices are addressed, including implementation rationale, resulting customer risk, assessment findings, and supporting artifacts.
