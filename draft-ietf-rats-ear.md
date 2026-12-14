---
title: "EAT Attestation Results"
abbrev: "EAR"
category: std

docname: draft-ietf-rats-ear-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Security"
workgroup: "Remote ATtestation ProcedureS"
keyword:
 - EAT
 - attestation result
 - attestation verifier
 - AR4SI
venue:
  group: "Remote ATtestation ProcedureS"
  type: "Working Group"
  mail: "rats@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/rats/"
  github: "ietf-rats-wg/draft-ietf-rats-ear"
  latest: "https://ietf-rats-wg.github.io/draft-ietf-rats-ear/draft-ietf-rats-ear.html"
pi: [toc, sortrefs, symrefs]

author:
- name: Thomas Fossati
  org: NVIDIA
  email: tfossati@nvidia.com
- name: Eric Voit
  org: Cisco
  email: evoit@cisco.com
- name: Sergei Trofimov
  org: Arm Limited
  email: sergei.trofimov@arm.com
- name: Henk Birkholz
  org: Fraunhofer SIT
  email: henk.birkholz@ietf.contact
  street: Rheinstrasse 75
  code: '64295'
  city: Darmstadt
  country: Germany

normative:
  RFC7519: jwt
  RFC8392: cwt
  RFC8610: cddl
  RFC7517: jwk
  RFC5280: pkix
  STD94:
    -: cbor
    =: RFC8949
  STD96:
    -: cose
    =: RFC9052
  I-D.ietf-rats-ar4si: ar4si
  RFC9711: eat
  I-D.ietf-teep-protocol: teep
  RFC9782: eat-media-type
  RFC9999: cmw
  RFC10013: eat-mc

informative:
  RFC9839: unicode-subsets
  RFC9334: rats-arch
  I-D.ietf-rats-multi-verifier: multi-verifier
  I-D.ietf-rats-epoch-markers: epoch-markers
  I-D.ietf-rats-corim: corim
  I-D.ffm-rats-cca-token: cca-token
  RFC7942: impl-status
  RFC4151: tag-uri
  IANA.cwt:
  IANA.jwt:

entity:
  SELF: "RFCthis"

--- abstract

This document defines the EAT Attestation Result (EAR) message format.

EAR is used by a Verifier to encode the result of the appraisal over an
Attester's Evidence.
It embeds an AR4SI's "trustworthiness vector" to present a normalized view of
the evaluation results, thus easing the task of defining and computing
authorization policies by Relying Parties.
Alongside the trustworthiness vector, EAR provides contextual information bound
to the appraisal process.
This allows a Relying Party (or an auditor) to reconstruct the frame of
reference in which the trustworthiness vector was originally computed.
EAR supports simple devices with one Attester as well as composite devices that
are made of multiple Attesters, allowing the state of each Attester to be
separately examined.
EAR can also accommodate registered and unregistered extensions.
It can be serialized and protected using either CWT or JWT.

--- middle

# Introduction

This document defines the EAT {{-eat}} Attestation Result (EAR) message format.

EAR is used by a Verifier to encode the result of the appraisal over an
Attester's Evidence.
It embeds an AR4SI's "trustworthiness vector" {{-ar4si}} to present a
normalized view of the evaluation results, thus easing the task of defining and
computing authorization policies by Relying Parties.
Alongside the trustworthiness vector, EAR provides contextual information bound
to the appraisal process.
This allows a Relying Party (or an auditor) to reconstruct the frame of
reference in which the trustworthiness vector was originally computed.
EAR supports simple devices with one Attester as well as composite devices that
are made of multiple Attesters (see {{Section 3.3 of -rats-arch}}) allowing the
state of each Attester to be separately examined.
EAR can also accommodate registered and unregistered extensions.
It can be serialized and protected using either CWT {{-cwt}} or JWT {{-jwt}}.

# Conventions and Definitions

This document uses terms and concepts defined by the RATS architecture.
For a complete glossary see {{Section 4 of -rats-arch}}.

This document uses the terms Composite Attester, Component Attester, Composite Evidence, Partial Evidence, Lead Verifier and Component Verifier defined in {{-multi-verifier}}.

The terminology from CBOR {{-cbor}}, CDDL {{-cddl}} and COSE {{-cose}} applies;
in particular, CBOR diagnostic notation is defined in {{Section 8 of -cbor}}
and {{Section G of -cddl}}.

{::boilerplate bcp14-tagged}

# EAT Attestation Result {#sec-ear}

EAR is an EAT token which can be serialized as JWT {{-jwt}} or CWT {{-cwt}}.

The EAR claims-set is as follows:

~~~cddl
{::include cddl/ear.cddl}
~~~
{: #fig-cddl-ear title="EAR (CDDL Definition)" }

Where:

{:vspace}
`eat_profile` (mandatory)
: The EAT profile ({{Section 6 of -eat}}) associated with the EAR claims-set
and encodings defined by this document.
It MUST be the following tag URI ({{-tag-uri}})
`tag:ietf.org,2026:rats/ear#07`.

`ear_status` (optional)
: The overall appraisal status for the Attester, or the Composite Attester, represented as one of the five trustworthiness tiers ({{Section 3.2 of -ar4si}}).
The `none` tier is the neutral element of this computation: it does not affect the result and MUST NOT be used as the value of this claim.
The value of this claim MUST be set to a tier of no higher trust than the tier corresponding to the worst status found across all submods, regardless of whether a given submod is represented as an `EAR-appraisal`, a nested `EAR`, or a `Nested-Token` (see {{sec-nested-submods}}), and of no higher trust than the tier of `ear_components_bound` if present (see {{sec-components-bound}}).
When a submod is a `Nested-Token` whose contents the Verifier cannot parse or independently verify -- for example, because it uses a serialization or a signature scheme the Verifier does not support, or because it does not contain an EAR -- the Verifier MUST treat that submod as having the `incomplete` tier ({{Section 3.2 of -ar4si}}) for the purposes of computing this claim.
That is, the Verifier was unable to complete the appraisal of that submod, and therefore cannot vouch for the trustworthiness of the Attester it represents.
The Verifier MUST NOT infer from the opaque submod any tier it has not itself established.
Relying Parties that need to know whether the whole tree has been appraised have to inspect the `Nested-Token` submods individually.
This claim exists to help Relying Parties easily determine the overall status of the appraisal without having to inspect each submod.

`ear_status_details` (optional)
: A non-empty array of strings, each giving a reason for the value of `ear_status`.
See {{sec-details}} for the rules that apply to all `*_details` claims.

`iat` (mandatory)
: "Issued At" claim -- the time at which the EAR is issued.
See {{Section 4.1.6 of -jwt}} and {{Section 4.3.1 of -eat}} for the EAT-specific encoding restrictions (i.e., disallowing the floating point representation).

`exp` (optional)
: "Expiration Time" claim -- the time at which the EAR expires and MUST NOT be accepted for processing.
See {{Section 4.1.4 of -jwt}}.
Similar to `iat`, an EAR token MUST NOT contain an `exp` claim in floating-point format.
Any recipient of a token with a floating-point format `exp` claim MUST consider it an error.

`ear_verifier_id` (mandatory)
: Identifying information about the appraising Verifier.
See {{Section 3.3 of -ar4si}} for further details on its structure and serialization.

`ear_raw_evidence` (optional)
: The unabridged Evidence submitted for appraisal, including any signed
container/envelope, wrapped in a Record CMW (see {{Section 3.1 of -cmw}}).
This field may be consumed by other Verifiers in multi-stage verification
scenarios or by auditors.
There are privacy considerations associated with this claim.  See
{{sec-priv-cons}}.

`submods` (mandatory)
: A submodule map ({{Section 4.2.18 of -eat}}) holding, for each separately
appraised Attester or Component Verifier, one of: an `EAR-appraisal`; a nested `EAR`
claims-set; or a `Nested-Token` carrying a complete, independently signed EAR
produced by a Component Verifier.
The map MUST contain at least one entry.
For each appraised Attester or Component Verifier the Verifier chooses a unique
label.
For example, when Evidence is in EAT format, the label could be constructed
from the associated EAT profile.
A Verifier SHOULD publicly and permanently document its labelling scheme for
each supported Evidence type, unless EAR payloads are produced and consumed
entirely within a private deployment.
See {{sec-ear-appraisal}} for the details about the contents of an
`EAR-appraisal`, and {{sec-nested-submods}} for the recursive and tunnelled
cases.

`eat_nonce` (optional)
: A user supplied nonce that is echoed by the Verifier to provide freshness.
The nonce is a sequence of bytes between 8 and 64 bytes long. When serialized
as JWT, the nonce MUST be base64url encoded without padding, resulting in a
string between 12 and 86 bytes long.
See {{Section 4.1 of -eat}}.

`em` (optional)
: An Epoch Marker {{-epoch-markers}} that conveys the freshness of the Attestation Results, as an alternative to `eat_nonce` when the epoch-based model is used.

`eat_freshness_model` (optional)
: The freshness model ({{sec-freshness-model}}) the Verifier applied to produce this EAR.

`ear_device_topology` (optional)
: A map that describes the graph of the Component Attesters of a Composite Attester using adjacency lists.
Component Attesters are represented by their corresponding labels in the `submods` claim.
Each map key represents a Component Attester in the graph, and the associated map value is an array of labels representing the list of sub-Attesters for that Component Attester.
If the claim is present, the map MUST contain at least one element.

`ear_input_digest` (optional)
: A cryptographic digest of the appraisal request input that produced this EAR, used to bind the EAR to the exact input the Verifier received.
Its value is the `digest` type defined in {{Section 4.2 of -eat-mc}}.
See {{sec-ear-input-digest}} for the details.

`ear_components_bound` (optional)
: Whether the bindings between the Component Attesters of a Composite Attester, where used, were verified.
The value is one of `bound`, `not-bound` or `could-not-determine`.
See {{sec-components-bound}} for the details.

`$$ear-extension` (optional)
: Any registered or unregistered extension.
See {{sec-extensions}} for further details.

## Input Digest {#sec-ear-input-digest}

The `ear_input_digest` claim cryptographically binds an EAR to the exact appraisal request input received by the Verifier, providing a protection that `eat_nonce` alone does not provide.
While `eat_nonce` establishes freshness and confirms that the Verifier processed the requester's nonce, it does not bind the remainder of the request.

For example, an adversary positioned between the TLS terminator and the Verifier's trust boundary could substitute the Evidence carried in the request while leaving the nonce intact.
The Relying Party would then receive an EAR with a valid nonce, but for attacker-chosen Evidence.
`ear_input_digest` closes this attack by allowing the Relying Party to check that the digest matches the appraisal request input it originally sent (or caused to be sent), exposing any substitution.
Other, similar, attacks that rely on tampering with the appraisal request input without affecting the nonce are also expected to be closed by the same mechanism.

The digest is computed over the raw wire bytes of the complete appraisal request input:

* The sender computes the digest over the encoded request bytes, after encoding and before transmission, and retains those exact bytes for later verification.
* The Verifier computes the digest over the raw bytes as received on the wire, before any decoding or processing.

Because neither side re-encodes the input before hashing, encoding format and field ordering are irrelevant: the sender and the Verifier are comparing the same bytes -- the ones that were sent on the wire.
This also means `ear_input_digest` is transport-agnostic: it does not matter whether the bytes are carried in an HTTP body, a gRPC message, or any other framing, as long as the sender has access to, and retains, the exact bytes that the Verifier will hash.

When using `ear_input_digest`, use of CMW ({{-cmw}}) as the appraisal request format is RECOMMENDED.
CMW provides a well-defined encapsulation boundary that makes it straightforward for both parties to identify which bytes constitute the complete request input, and to apply the hash at the correct point in their respective pipelines.

### Applicability {#sec-ear-input-digest-applicability}

Deployments that produce or verify `ear_input_digest` MUST satisfy both of the following conditions:

1. Encapsulation: the appraisal request input MUST be carried in a single, self-delimiting encapsulation; between the sender's encoding step and the Verifier's hashing step, this encapsulation MUST NOT be modified.
2. Byte access: the sender MUST have access to, and retain, the literal octets of the encoded appraisal request input.

If either condition does not hold, `ear_input_digest` SHOULD NOT be produced or verified.

When both conditions hold, `ear_input_digest` provides strong end-to-end request binding, and Relying Parties SHOULD verify it.

## EAR Appraisal Claims {#sec-ear-appraisal}

~~~cddl
{::include cddl/ear-appraisal.cddl}
~~~
{: #fig-cddl-ear-appraisal title="EAR Appraisal Claims (CDDL Definition)" }

{:vspace}
`eat_profile` (optional)
: The EAT profile ({{Section 6 of -eat}}) associated with the `EAR-appraisal` claims-set.
Note that if multiple `EAR-appraisal` submods exist within the same `EAR` token, they may all have different values for this claim.
If the `EAR-appraisal` contains extensions, this claim SHOULD be present unless the profile can be implied by other means (e.g., via the application context or outer protocol elements).

`ear_status` (mandatory)
: The overall appraisal status for this Attester represented as one of the five
trustworthiness tiers ({{Section 3.2 of -ar4si}}).
The `none` tier is the neutral element of this computation: it does not affect the result and MUST NOT be used as the value of this claim.
The value of this claim MUST be set to a tier of no higher trust than the tier
corresponding to the worst trustworthiness claim across the entire
trustworthiness vector.

`ear_status_details` (optional)
: A non-empty array of strings, each giving a reason for the value of `ear_status`.

`ear_trustworthiness_vector` (optional)
: The AR4SI trustworthiness vector providing the breakdown of the appraisal for
this Attester.
See {{Section 3.1 of -ar4si}} for the details.
This claim MUST be present unless the party requesting Evidence appraisal
explicitly asks for it to be dropped, e.g., via an API parameter or similar
arrangement.  Such consumer would therefore rely entirely on the semantics of
the `ear_status` claim.  This behaviour is NOT RECOMMENDED because of the
resulting loss of quality of the appraisal result.

`ear_trustworthiness_vector_details` (optional)
: A map from trustworthiness vector categories to non-empty arrays of strings, each giving a reason for the value of the corresponding category.
Each key MUST be a category that is present in `ear_trustworthiness_vector`.

`ear_appraisal_policy_ids` (optional)
: A list of one or more unique identifiers for the Appraisal Policies for Evidence used to produce the appraisal.
The order of the identifiers in the list represents the order in which the policies are applied, with those appearing earlier being applied first.
The list MUST NOT be empty.

`eat_nonce` (optional)
: The nonce extracted from Evidence corresponding to this appraisal record.
Note that this is entirely distinct from the nonce in {{sec-ear}}.
It reflects Evidence freshness rather than Attestation Results freshness.
Specifically, it reflects the freshness of the Evidence whose Attestation Results are contained in this appraisal record.
This is useful when the Relying Party is the challenger in the remote attestation protocol and needs to verify that the nonce in the supplied Evidence matches, without having to parse the Evidence format.
See also {{Section 4.1 of -eat}}.

`em` (optional)
: The Epoch Marker {{-epoch-markers}} extracted from Evidence corresponding to this appraisal record.
Note that this is entirely distinct from the Epoch Marker in {{sec-ear}}.
It reflects Evidence freshness rather than Attestation Results freshness, in the same way as `eat_nonce`.

`eat_freshness_model` (optional)
: The freshness model ({{sec-freshness-model}}) under which the Evidence corresponding to this appraisal record was produced.
Note that this is entirely distinct from the freshness model in {{sec-ear}}.

`ear_attester_claims` (optional)
: A map containing claims with Attester authority, i.e., claims extracted from the appraised Evidence.

`ear_verifier_claims` (optional)
: A map containing claims with Verifier authority, i.e., claims added by the Verifier during appraisal and derived from evaluating the Appraisal Policy for Evidence.

`ear_endorser_claims` (optional)
: A map containing claims with Endorser authority, i.e., claims that are not present in the appraised Evidence and that the Verifier added during appraisal using Endorsements.
Each key identifies the supply chain entity that asserted the claims in the associated value, which is a map of claims.
Identifiers are subject to the rules given under `ear_reference_value_provider_claims`.

`ear_reference_value_provider_claims` (optional)
: A map containing claims with Reference Value Provider authority, i.e., claims that are present in the appraised Evidence and that the Verifier corroborated using Reference Values.
Each key identifies the supply chain entity that provided the Reference Values, and the associated value is a map of the corroborated claims.
A corroborated claim MAY be omitted from `ear_attester_claims`: the complete set of claims extracted from the Evidence is the union of the two maps.
The identifier is a human-readable string (e.g., "Arm" or "NVIDIA") that the Verifier derives from the cryptographic identity of the supply chain entity (e.g., the key that signed the Endorsements or Reference Values) when it ingests them, so that Relying Parties do not have to handle keys.
The same entity MUST be given the same identifier throughout an EAR, and an identifier MUST NOT be shared by distinct entities.
A claim asserted by more than one authority appears under the identifier of each of them.
Each occurrence is an independent assertion.
To avoid arbitrary values, the Verifier SHOULD derive the identifier from the first of the following sources that is available: the subject name (e.g., the organization or common name attribute) of the certificate of the key that signed the CoRIM conveying the Endorsements or Reference Values, provided the certification path validates to a trust anchor of the Verifier; the `entity-name` of the entity with the `manifest-signer` role in the `corim-entity-map` ({{Section 4.1.5 of -corim}}); the `signer-name` in the `corim-signer-map` ({{Section 4.2.3.1 of -corim}}); a name configured in the Appraisal Policy for Evidence.
The `entity-name` and `signer-name` are asserted by the signer itself, so the Verifier MUST NOT use them unless it has authenticated the binding between the name and the key that signed the CoRIM.

`eat_transport_identity_key` (optional)
: The public key that the appraised Attester uses to authenticate itself to its peer in a secure channel.
See {{sec-transport-identity-key}}.

`eat_secret_wrapping_keys` (optional)
: The public keys that the appraised Attester publishes so that a Relying Party can wrap a secret to it.
See {{sec-secret-wrapping-keys}}.

`$$ear-appraisal-extension` (optional)
: Any registered or unregistered extension.
See {{sec-extensions}} for further details.

## Transport Identity Key {#sec-transport-identity-key}

The `eat_transport_identity_key` claim identifies the key an Attester uses to authenticate itself in a secure channel, for example the end-entity key of a TLS certificate.
It lets a Relying Party tie an attestation to the entity it is talking to.
Like any EAT claim, it can also appear in Evidence, where the Attester asserts it, and in an Attestation Result, where it is present only if the Verifier appraised it in Evidence.

The value is one of:

* the DER encoding of the key's SubjectPublicKeyInfo ({{Section 4.1.2.7 of -pkix}}), as a byte string, or as a base64url-encoded string in JSON;
* a digest of that encoding, in the `digest` format of {{Section 4.2 of -eat-mc}}.

The SubjectPublicKeyInfo MUST be encoded exactly as the Attester presents it to its peer: the `subjectPublicKeyInfo` field of the end-entity certificate, or the raw public key itself when no certificate is used.
This lets the Relying Party compare encodings byte for byte, and makes the digest form reproducible.

The digest form identifies the hash algorithm, so that it can be used before the channel's algorithms are negotiated.
It suits Attesters whose Evidence carries only a digest of the key, and keeps Evidence and Attestation Results small when keys are large, as post-quantum keys are.

The claim only says that the key is resident in the Attester's Target Environment.
It does not prove that the peer holds the corresponding private key: the Relying Party obtains that proof from the channel's authentication step (e.g., CertificateVerify in TLS).
To tie the attestation to the peer, the Relying Party MUST compare the SubjectPublicKeyInfo of the key it authenticated with the claim byte for byte, hashing it with the algorithm named in the claim when the digest form is used.
A mismatch MUST be treated as an attestation failure.

## Secret Wrapping Keys {#sec-secret-wrapping-keys}

The `eat_secret_wrapping_keys` claim carries public keys that an Attester designates for encrypting, or establishing keys for, secrets released to it.
A Relying Party can release a secret to the Attester by wrapping it with one of the keys.
Secure key release protocols are an example of this use.
Like any EAT claim, it can appear in Evidence, where the Attester publishes the keys, and in an Attestation Result, where the Verifier conveys keys it obtained from appraised Evidence.

The value is a JWK Set ({{Section 5 of -jwk}}) in JSON, or a COSE_KeySet ({{Section 7 of -cose}}) in CBOR.
The set MUST NOT be empty.
The keys MUST be public keys: private and symmetric key parameters MUST NOT be present.
The claim defines no labels or roles for individual keys.
The algorithms, the intended use and any identifier of a key are conveyed by its own parameters (e.g., `alg`, `key_ops` and `kid`), which a Relying Party can use to select the key it needs.
A Relying Party MUST NOT wrap a secret with a key unless the key's own parameters (`alg` or `key_ops`) indicate that it is intended for encryption, key wrapping or key agreement.
If a set contains keys intended for other purposes, such as signature verification, the Relying Party MUST ignore them.

In an Attestation Result, the Verifier MUST include a key only if the appraised Evidence binds that key to the Attester, for example because the claim is in the signed Evidence, or through a digest of the key in a signed Evidence claim that the Verifier has checked.
The Verifier does not assert that the Attester holds the corresponding private keys, because this claim does not rely on proof of possession.
A Relying Party gets that assurance by using the key: a secret wrapped with a key whose private part the Attester does not hold cannot be unwrapped by it.

A Verifier that conveys this claim in an appraisal record MUST NOT also include it in `ear_verifier_claims`.
If the claim also appears in `ear_verifier_claims`, the Relying Party MUST use the claim in the appraisal record and ignore the other occurrence.

## Components Binding {#sec-components-bound}

The per-component results in `submods` say that each Component Attester was individually appraised, but they do not say that the appraised Component Attesters belong together.
A Composite Attester may tie the Partial Evidence of its Component Attesters to each other, for example by collecting it within the same challenge-response session, or by chaining the keys that sign it.
The `ear_components_bound` claim tells the Relying Party whether the Verifier verified these bindings.

The claim is only meaningful in the appraisal of a Composite Attester, and MUST NOT be present otherwise.
It is present if and only if the Composite Attester uses at least one binding between its Component Attesters.
Absence of the claim means that no binding is used, or that the Verifier makes no statement about it, for example because it does not implement the logic needed to verify the bindings.

The value is one of the following, serialized as a string in JSON and as an integer in CBOR.
The integers are AR4SI enumeration values ({{Section 3.2 of -ar4si}}), and each value maps to a trustworthiness tier:

{:vspace}
`bound` (2)
: All the bindings in use were verified.
The tier is `affirming`.

`not-bound` (96)
: At least one binding in use failed verification.
The tier is `contraindicated`.

`could-not-determine` (1)
: At least one binding is in use, but the Verifier could not evaluate it, for example because it does not support the binding scheme, or because a Component Verifier reported nothing about it.
The tier is `incomplete`.

A receiver that encounters a value it does not recognise MUST treat it as `could-not-determine`.

The tier of `ear_components_bound` is taken into account when computing `ear_status` like any other trustworthiness claim: `ear_status` MUST be of no higher trust than this tier.
A `not-bound` value is never benign.

A binding scheme is defined by how the Composite Attester arranges the collection of Evidence from its Component Attesters, and by the Evidence collection protocol it exposes or is used with.
The Verifier can report `bound` or `not-bound` only if it understands the binding scheme, and can verify the binding mechanics as they appear in the Evidence.
Examples of binding schemes are a shared nonce, a common session key, a certificate chain or another form of key delegation, and cross-signing between Component Attesters.

When the EAR has nested `EAR` or `Nested-Token` submods, the Lead Verifier computes its own value over the bindings it is in a position to verify, and combines it with the nested values by taking the one of lowest trust, in the same way as for `ear_status`.

A nested submod that carries no claim does not contribute a value.

A `bound` value does not imply that the individual components are trustworthy.
For example, the Realm token of a CCA Attester {{-cca-token}} can be bound to the Platform token while `ear_status` is `incomplete` because the Realm measurements have not been corroborated.

## Freshness Model {#sec-freshness-model}

{{Section 10 of -rats-arch}} defines three models for conveying freshness: nonce-based, timestamp-based and epoch-based.
The `eat_freshness_model` claim specifies which model applies, so that a Relying Party does not have to infer it from the presence of other claims, such as `eat_nonce`, `iat` or `em` {{-epoch-markers}}.
The inference is unreliable when more than one such claim is present.
For example, this may occur when a nonce is echoed inside an Epoch Marker or when `iat` is used to simply express the time at which the EAR was issued.

This claim is not specific to EAR; it can also be used in Evidence to state the freshness model used by the Attester.
In EAR, the exact meaning depends on where the claim is found:

EAR ({{sec-ear}})
: The model the Verifier applied to the Attestation Results.
It is determined by the appraisal API exposed by the Verifier, which defines the freshness inputs it accepts.

EAR-appraisal ({{sec-ear-appraisal}})
: The model under which the appraised Evidence was produced, as observed by the Verifier.
It is determined by the Evidence collection API exposed by the Attester, which is usually outside the control of the Verifier.
When the Evidence carries `eat_freshness_model`, the Verifier reports that value.

The value is one of the following, serialized as a string in JSON and as an integer in CBOR:

{:vspace}
`nonce` (1)
: Nonce-based freshness ({{Section 10.1 of -rats-arch}}), conveyed in `eat_nonce`.

`timestamp` (2)
: Timestamp-based freshness ({{Section 10.2 of -rats-arch}}), conveyed in `iat`.

`epoch` (3)
: Epoch-based freshness ({{Section 10.3 of -rats-arch}}), conveyed in `em` {{-epoch-markers}}.

The set of values mirrors the freshness models defined in {{Section 10 of -rats-arch}}, and it is not extensible.
Supporting a new model requires updating the RATS architecture specification first.

The absence of the claim means that the model is not stated.
This does not imply that no freshness mechanism is in use.

## Details Claims {#sec-details}

The `ear_status_details` and `ear_trustworthiness_vector_details` claims let a Verifier tell the Relying Party the reasons for the values of `ear_status` and of the trustworthiness vector categories.
They are optional, and are intended for values other than `affirming`.

Each string states one reason, in text meant for people (e.g., logs, diagnostics, support).
The text is not standardised: it can change between Verifiers, versions of the same Verifier and, if localised, languages.
A Relying Party MUST NOT base automated decisions on it.
Those rely entirely on `ear_status` and `ear_trustworthiness_vector`, which remain authoritative.

The text can reproduce data controlled by the Attester (e.g., file names found in the Evidence), so a Relying Party MUST treat it as untrusted input (see {{sec-sec-cons}}).
It can also reveal details of the Attester's state, see {{sec-priv-cons}}.

## Recursive and Tunnelled Submods {#sec-nested-submods}

In addition to a flat `EAR-appraisal`, a submod MAY instead carry a nested
`EAR` or a `Nested-Token` ({{Section 4.2.18.3 of -eat}}).
This gives the EAR a recursive structure that can directly reflect the
topology of a mesh of cooperating Verifiers, e.g., the Lead Verifier of the
Hierarchical pattern defined in {{-multi-verifier}}, which
dispatches the appraisal of Composite Evidence to one or more Component Verifiers
and then collects their results into its own EAR.

The three $submod-value alternatives serve different purposes:

{:vspace}
`EAR-appraisal`
: The existing, flat representation.
Used when the Verifier itself performs the appraisal of the associated
Attester, or restates a Component Verifier's result as its own appraisal.

`EAR`
: A complete EAR claims-set produced by a Component Verifier, embedded directly, in
the same serialization (JSON or CBOR) as the enclosing EAR.
This lets a Component Verifier's full result -- including its own `submods`,
potentially several levels deep -- be embedded as plain claims data,
integrity-protected only by the enclosing EAR's own signature.

`Nested-Token`
: A complete, independently signed EAR produced by a Component Verifier and
tunnelled opaquely, using the nesting mechanics described in {{Section 4.2.18.3 of -eat}}.
This is the only alternative that supports a Component Verifier whose EAR uses a
different serialization than the enclosing token (e.g., a JWT-serialized
sub-EAR nested inside a CWT-serialized top-level EAR, or vice versa).
The nested token's encoding is self-describing, so the consumer needs no
out-of-band knowledge of it: for CBOR it is given by the CBOR tag found after
removing the byte string wrapping, for JSON by the `JSON-Selector` name
({{Section 4.2.18 of -eat}}).
EAR restricts `Nested-Token` to its `"JWT"` and `"CBOR"` forms; the
`"BUNDLE"` and `"DIGEST"` forms defined by {{-eat}} for detached claims-sets
are out of scope for EAR.
The content of a `Nested-Token` MUST be an EAR.
The CDDL cannot enforce this, because the token is opaque to the schema; a
Verifier that finds otherwise treats the submod as `incomplete` (see `ear_status`
in {{sec-ear}}).

The existing flat representation of device topology, the
`ear_device_topology` claim ({{sec-ear}}), is unaffected by, and can be used
independently of, the above; it remains the appropriate choice when a single
Verifier appraises a Composite Attester made up of several Component Attesters
without delegating appraisal to other Verifiers.

A Relying Party that only consumes the top-level `ear_status` claim (see
{{sec-ear}}) does not need to understand any of the above: correctness only
depends on the Verifier correctly rolling up the status of every submod,
regardless of its representation, into that claim.
A Relying Party that wants a full audit trail, however, needs to be able to
recurse into nested `EAR` submods and to decode `Nested-Token` submods --
which, per above, may require support for a different serialization or
signature scheme than the one used by the enclosing token.

{{fig-ex-json-3}} shows a Lead Verifier's EAR for a confidential computing
scenario: a confidential VM ("cvm") running on a confidential platform
("cpu") and using a trusted device ("gpu") to offload a specialized ML
workload.
Each submod uses a different $submod-value kind, reflecting a realistic split
of appraisal responsibilities across independent, vendor-specific Verifiers:
"cvm" is appraised directly by the Lead Verifier and carries a flat
`EAR-appraisal`; "cpu" is appraised by Vendor-A's confidential computing
Verifier, whose full EAR claims-set, including its own "platform" submod, is
embedded in-band as a nested `EAR`, because it happens to use the same
(JSON) serialization as the enclosing token; "gpu" is appraised by Vendor-B's
confidential computing Verifier, whose EAR is tunnelled opaquely as a
`Nested-Token`, JWT-serialized regardless of the serialization of the
enclosing token.
The Lead Verifier's `ear_status` reflects the worst status found across all
three; the one it cannot itself parse is accounted for as `incomplete`.

~~~cbor-diag
{::include-fold cddl/examples/ear-json-3.diag}
~~~
{: #fig-ex-json-3 title="JSON claims-set: recursive and tunnelled submods" }

## JSON Serialisation

### Examples

The example in {{fig-ex-json-1}} shows an EAR claims-set corresponding to a
"contraindicated" appraisal, meaning the Verifier has found some problems with
the Attester's state reported in the submitted Evidence.
Specifically, the identified issue is related to unauthorized code or
configuration loaded in runtime memory (i.e., value 96 in the executables
category).
The appraisal is for a device with one Attester labelled "PSA".  Note that in
case there is only one Attester, the labelling can be freely chosen because
there is no ambiguity.

~~~cbor-diag
{::include cddl/examples/ear-json-1.diag}
~~~
{: #fig-ex-json-1 title="JSON claims-set: contraindicated appraisal" }

The breakdown of the trustworthiness vector is as follows:

* Instance Identity (affirming): recognized and not compromised
* Configuration (warning): known vulnerabilities
* Executables (contraindicated): contraindicated run-time
* File System (none): no claim being made
* Hardware (affirming): genuine
* Runtime Opaque (none): no claim being made
* Storage Opaque (none): no claim being made
* Sourced Data (none): no claim being made

The example in {{fig-ex-json-2}} contains the appraisal for a composite device
with two Attesters named "CCA Platform" and "CCA Realm" respectively.
Both Attesters have either "affirming" or (implicit) "none" values in their
associated trustworthiness vectors.
Note that the "none" values can refer to either an AR4SI category that is
unapplicable for the specific Attester (ideally, the applicability should be
specified by the Evidence format itself), or to the genuine lack of information
at the Attester site regarding the specific category.  For example, the
reference values for the "CCA Realm" executables (i.e., the confidential
computing workload) may not be known to the CCA platform Verifier.
In such cases, it is up to the downstream entity (typically, the Relying Party)
to complete the partial appraisal.

~~~cbor-diag
{::include cddl/examples/ear-json-2.diag}
~~~
{: #fig-ex-json-2 title="JSON claims-set: simple affirming appraisal" }

## CBOR Serialisation

### Examples

The example in {{fig-ex-cbor-1}} is semantically equivalent to that in
{{fig-ex-json-1}}.  It shows the same "contraindicated" appraisal using the
more compact CBOR serialization of the EAR claims-set.

~~~cbor-diag
{::include cddl/examples/ear-cbor-1.diag}
~~~
{: #fig-ex-cbor-1 title="CBOR claims-set: contraindicated appraisal" }

The example in {{fig-ex-cbor-2}} shows an "affirming" appraisal that uses the epoch-based freshness model.
Both the EAR and the appraisal record contain an Epoch Marker in `em`, which is a CBOR epoch-based time (tag 1).
The JSON serialization of the same claim-set uses the base64url encoding without padding of the CBOR-encoded Epoch Marker.

~~~cbor-diag
{::include cddl/examples/ear-cbor-2.diag}
~~~
{: #fig-ex-cbor-2 title="CBOR claims-set: epoch-based freshness" }


# EAR Extensions {#sec-extensions}

EAR provides core semantics for describing the result of appraising
Evidence.
However, a given application may offer extra functionality to its Relying
Parties, or tailor the Attestation Result to the needs of the application (e.g.,
TEEP {{-teep}}).
To accommodate such cases, both `EAR` and `EAR-appraisal` claims-sets can be
extended by plugging new claims into the `$$ear-extension` (or
`$$ear-appraisal-extension`, respectively) CDDL socket.

The rules that govern extensibility of EAR are those defined in {{-cwt}} and
{{-jwt}} for CWTs and JWTs respectively.

An extension MUST NOT change the semantics of the `EAR` and `EAR-appraisal`
claims-sets.

Whether or not an extension requires a new EAR profile identifier depends on whether it must be understood by all consumers of that EAR token.

If an extension is optional, meaning a receiver that does not understand it can safely ignore it while still processing the rest of the EAR correctly, then the existing EAR profile identifier MAY be retained.
(This is enabled by the requirement to ignore unknown claims stated in {{Section 4 of -eat}}.)

However, if an extension introduces claims that MUST be understood and acted upon by all consumers, i.e., a receiver that does not recognise the extension cannot safely process the EAR, then a new EAT profile identifier MUST be used to signal this requirement.
Such a profile identifier would typically be defined in a specification document alongside the mandatory extension claims.

## Unregistered claims

An application-specific extension will normally mint its claim from the "private
space" - using integer values less than -65536 for CWT, and Public or
Private Claim Names as defined in {{Sections 4.2 and 4.3 of -jwt}} when
serializing to JWT.

It is RECOMMENDED that JWT EARs use Collision-Resistant Public Claim Names
({{Section 2 of -jwt}}) rather than Private Claim Names.

## Registered claims {#sec-registered-claims}

If an extension will be used across multiple applications, or is intended to be
used across multiple environments, the associated extension claims
SHOULD be registered in one, or both, the CWT and JWT claim registries.

In general, if the registration policy requires an accompanying specification
document (as it is the case for "specification required" and "standards
action"), such document SHOULD explicitly say that the extension is expected to
be used in EAR claims-sets identified by this profile.

An up-to-date view of the registered claims can be obtained via the
{{IANA.cwt}} and {{IANA.jwt}} registries.

## Choosing between registered and unregistered claims

If an extension supports functionality of a specific application, its claims MAY be registered.

If an extension supports a protocol that may be applicable across multiple
applications or environments (e.g., TEEP), its claims SHOULD be registered.

Since, in general, there is no guarantee that an application will be confined
within an environment, it is RECOMMENDED that extension claims that have
meaning outside the application's context are always registered.

It is also possible that claims that start out as application-specific acquire
a more stable meaning over time. In such cases, it is RECOMMENDED that new
equivalent claims are created in the "public space" and are registered as
described in {{sec-registered-claims}}. The original "private space" claims
SHOULD then be deprecated by the application.

## Grouping Claims Under a Single Top-Level Key

EAR places no constraint on the type of value carried by an extension claim.
An extension may therefore use any CBOR or JSON value type that is appropriate for the information it conveys.

However, when an extension introduces more than one logically related claim and those claims are intended to be registered in the CWT or JWT claim registries, it is RECOMMENDED to group them as members of a single map value carried under one top-level registered key.
This minimises consumption of the public codepoint namespace, which is a finite shared resource.

This recommendation does not apply to claims minted from the private space (integer values less than -65536 for CWT, and Private Claim Names as defined in {{Section 4.3 of -jwt}} for JWT), where namespace pressure is not a concern.

## TEEP Extension {#sec-extensions-teep}

The TEEP protocol {{-teep}} specifies the required claims that an Attestation
Result must carry for a TAM (Trusted Application Manager) to make decisions on
how to remediate a TEE (Trusted Execution Environment) that is out of
compliance, or update a TEE that is requesting an authorized change.

The list is provided in {{Section 4.3.1 of -teep}}.

EAR defines a TEEP application extension for the purpose of conveying such claims.

~~~cddl
{::include cddl/ext-teep.cddl}
~~~
{: #fig-cddl-teep title="TEEP Extension (CDDL Definition)" }

### JSON Serialization Example

~~~cddl
{::include cddl/examples/ext-teep-json-1.diag}
~~~

### CBOR Serialization Example

~~~cddl
{::include cddl/examples/ext-teep-cbor-1.diag}
~~~

# Media Types

Media types for EAR are automatically derived from the base EAT media type
{{-eat-media-type}} using the profile string defined in {{sec-ear}}.

For example, a JWT serialization would use:

~~~
application/eat+jwt; eat_profile="tag:ietf.org,2026:rats/ear#07"
~~~

A CWT serialization would instead use:

~~~
application/eat+cwt; eat_profile="tag:ietf.org,2026:rats/ear#07"
~~~

# Implementation Status

This section records the status of known implementations of the protocol
defined by this specification at the time of posting of this Internet-Draft,
and is based on a proposal described in {{-impl-status}}.
The description of implementations in this section is intended to assist the
IETF in its decision processes in progressing drafts to RFCs.
Please note that the listing of any individual implementation here does not
imply endorsement by the IETF.
Furthermore, no effort has been spent to verify the information presented here
that was supplied by IETF contributors.
This is not intended as, and must not be construed to be, a catalog of
available implementations or their features.
Readers are advised to note that other implementations may exist.

According to {{-impl-status}}, "this will allow reviewers and working groups to
assign due consideration to documents that have the benefit of running code,
which may serve as evidence of valuable experimentation and feedback that have
made the implemented protocols more mature.
It is up to the individual working groups to use this information as they see
fit".

## Project Veraison

The organization responsible for this implementation is Project Veraison, a
Linux Foundation project hosted at the Confidential Computing Consortium.

The organization currently provides four separate implementations: one in
Golang, one in Rust, one in Python and another in C17.

The developers can be contacted on the Zulip channel:
[](https://veraison.zulipchat.com/#narrow/stream/357929-EAR/).

### `github.com/veraison/ear`

The software, hosted at [](https://github.com/veraison/ear), provides a Golang
package that allows encoding, decoding, signing and verification of EAR
payloads together with a CLI (`arc`) to create, verify and visualize EARs on
the command line.
The maturity level is currently alpha; both JWT and CWT serializations are
implemented.
The license is Apache 2.0.
The package is used by the Project Veraison Verifier to produce Attestation
Results.

### `github.com/veraison/c-ear`

The software, hosted at [](https://github.com/veraison/c-ear), provides a C17
library that allows verification and partial decoding of EAR payloads.
The maturity level is currently pre-alpha, and only the JWT serialization is
implemented.
The license is Apache 2.0.
The library targets Relying Party applications that need to verify Attestation
Results.

### `github.com/veraison/rust-ear`

The software, hosted at [](https://github.com/veraison/rust-ear), provides a
Rust (2021 edition) library that allows verification and partial decoding of
EAR payloads. The maturity level is currently alpha.
Both JWT and COSE serializations are implemented.  The
license is Apache 2.0.  The library targets Verifiers that need to produce
Attestation Results as well as Relying Party applications that need to verify
and consume Attestation Results.

### `github.com/veraison/python-ear`

The software, hosted at [](https://github.com/veraison/python-ear), provides a Python library that allows verification and decoding of EAR payloads.
The maturity level is currently pre-alpha; both JWT and CWT serializations are implemented.
The library targets Relying Party applications that need to verify Attestation Results.

# Security Considerations {#sec-sec-cons}

EAR is a profile of the EAT specification {{-eat}}, it also reuses the CWT specification {{-cwt}}.
The security considerations of these specifications therefore apply here too.

Any textual fields (e.g., the strings in `ear_status_details` and `ear_trustworthiness_vector_details`) that are stored in a file, inserted into a database, or displayed to humans must be properly sanitized to prevent attacks and undesirable behavior.
Further discussion and references on this topic can be found in {{Section 7 of -unicode-subsets}}.

The `ear_endorser_claims` and `ear_reference_value_provider_claims` claims attribute claims to supply chain entities.
The attribution is the Verifier's.
Relying Parties cannot see or check the keys and signatures on which it is based.
Consequently, they rely on the Verifier's mapping from cryptographic identities to identifiers and on the integrity protection of the EAR.

## Releasing Secrets to Published Keys

A Relying Party that wraps a secret with a key in `eat_secret_wrapping_keys` (see {{sec-secret-wrapping-keys}}) MUST check that the EAR is fresh for its request, for example by verifying `eat_nonce`, and that `ear_status` is acceptable under its Appraisal Policy for Attestation Results.
Otherwise, a stale EAR could direct a secret to an environment that has since been compromised.

## Binding EAR to the Appraisal Request

`eat_nonce` alone only proves that the Verifier processed a request carrying a given nonce; it does not prove that the request contained the Evidence (or any other input) that the requester actually sent.
An on-path attacker able to tamper with the appraisal request without disturbing the nonce -- for example, by substituting the Evidence while leaving the nonce intact -- can therefore cause a Relying Party to accept an EAR that has a valid nonce but does not reflect the Evidence the Relying Party asked to have appraised.

The `ear_input_digest` claim (see {{sec-ear-input-digest}}), when applicable, mitigates this class of attack by binding the EAR to the exact wire bytes of the appraisal request the Verifier received.
Implementers and deployers are strongly encouraged to read {{sec-ear-input-digest}} in full before deciding to produce or verify `ear_input_digest`, since an inappropriate deployment topology can silently negate its security benefit.

# Privacy Considerations {#sec-priv-cons}

EAR is designed to expose as little identifying information as possible about
the Attester.
However, certain EAR claims have direct privacy implications.
Implementations should therefore allow applying privacy-preserving techniques
to those claims, for example allowing their redaction, anonymisation or
outright removal.
Specifically:

* It SHOULD be possible to disable inclusion of the optional
  `ear_status_details` and `ear_trustworthiness_vector_details` claims
* It SHOULD be possible to disable inclusion of the optional `ear_raw_evidence`
  claim
* It SHOULD be possible to disable inclusion of the optional
  `ear_attester_claims`, `ear_verifier_claims`, `ear_endorser_claims` and
  `ear_reference_value_provider_claims` claims
* It SHOULD be possible to allow redaction, anonymisation or removal of
  specific claims from the `ear_attester_claims`, `ear_verifier_claims`,
  `ear_endorser_claims` and `ear_reference_value_provider_claims` objects

EAR is an EAT, therefore the privacy considerations in {{Section 8 of -eat}}
apply.

# IANA Considerations

## New EAT Claims {#sec-iana-ear-claims}

This specification adds the following values to the "JSON Web Token Claims"
registry {{IANA.jwt}} and the "CBOR Web Token Claims" registry {{IANA.cwt}}.

Each entry below is an addition to both registries.

The "Claim Description", "Change Controller" and "Specification Documents" are
common and equivalent for the JWT and CWT registries.
The "Claim Key" and "Claim Value Types(s)" are for the CWT registry only.
The "Claim Name" is as defined for the CWT registry, not the JWT registry.
The "JWT Claim Name" is equivalent to the "Claim Name" in the JWT registry.

### EAR Status

* Claim Name: ear_status
* Claim Description: EAR Status
* JWT Claim Name: ear_status
* Claim Key: 1000 (suggested)
* Claim Value Type(s): unsigned integer (0, 2, 32, 96, 127)
* Change Controller: IESG
* Specification Document(s): {{sec-ear-appraisal}} of {{&SELF}}

### Trustworthiness Vector

* Claim Name: ear_trustworthiness_vector
* Claim Description: EAR Trustworthiness Vector
* JWT Claim Name: ear_trustworthiness_vector
* Claim Key: 1001 (suggested)
* Claim Value Type(s): map
* Change Controller: IESG
* Specification Document(s): {{sec-ear-appraisal}} of {{&SELF}}

### EAR Raw Evidence

* Claim Name: ear_raw_evidence
* Claim Description: EAR Raw Evidence as CMW
* JWT Claim Name: ear_raw_evidence
* Claim Key: 1002 (suggested)
* Claim Value Type(s): array
* Change Controller: IESG
* Specification Document(s): {{sec-ear}} of {{&SELF}}

### EAR Appraisal Policy Identifier

* Claim Name: ear_appraisal_policy_ids
* Claim Description: EAR Appraisal Policy Identifiers
* JWT Claim Name: ear_appraisal_policy_ids
* Claim Key: 1003 (suggested)
* Claim Value Type(s): array
* Change Controller: IESG
* Specification Document(s): {{sec-ear-appraisal}} of {{&SELF}}

### Verifier Software Identifier

* Claim Name: ear_verifier_id
* Claim Description: AR4SI Verifier Software Identifier
* JWT Claim Name: ear_verifier_id
* Claim Key: 1004 (suggested)
* Claim Value Type(s): map
* Change Controller: IESG
* Specification Document(s): {{sec-ear}} of {{&SELF}}

### Attester Claims

* Claim Name: ear_attester_claims
* Claim Description: Attester Claims
* JWT Claim Name: ear_attester_claims
* Claim Key: 1005 (suggested)
* Claim Value Type(s): map
* Change Controller: IESG
* Specification Document(s): {{sec-ear-appraisal}} of {{&SELF}}

### Verifier Claims

* Claim Name: ear_verifier_claims
* Claim Description: Verifier Claims
* JWT Claim Name: ear_verifier_claims
* Claim Key: 1006 (suggested)
* Claim Value Type(s): map
* Change Controller: IESG
* Specification Document(s): {{sec-ear-appraisal}} of {{&SELF}}

### Device Topology

* Claim Name: ear_device_topology
* Claim Description: Device Attesters Arrangement
* JWT Claim Name: ear_device_topology
* Claim Key: 1007 (suggested)
* Claim Value Type(s): map
* Change Controller: IESG
* Specification Document(s): {{sec-ear}} of {{&SELF}}

### EAR Input Digest

* Claim Name: ear_input_digest
* Claim Description: Digest of the EAR Appraisal Request Input
* JWT Claim Name: ear_input_digest
* Claim Key: 1008 (suggested)
* Claim Value Type(s): array
* Change Controller: IESG
* Specification Document(s): {{sec-ear-input-digest}} of {{&SELF}}

### EAR Components Bound

* Claim Name: ear_components_bound
* Claim Description: Verification Outcome of the Bindings Between Component Attesters
* JWT Claim Name: ear_components_bound
* Claim Key: 1009 (suggested)
* Claim Value Type(s): text (JSON) or integer (CBOR)
* Change Controller: IESG
* Specification Document(s): {{sec-components-bound}} of {{&SELF}}

### Status Details

* Claim Name: ear_status_details
* Claim Description: EAR Status Details
* JWT Claim Name: ear_status_details
* Claim Key: 1010 (suggested)
* Claim Value Type(s): array
* Change Controller: IESG
* Specification Document(s): {{sec-ear}} and {{sec-ear-appraisal}} of {{&SELF}}

### Trustworthiness Vector Details

* Claim Name: ear_trustworthiness_vector_details
* Claim Description: EAR Trustworthiness Vector Details
* JWT Claim Name: ear_trustworthiness_vector_details
* Claim Key: 1011 (suggested)
* Claim Value Type(s): map
* Change Controller: IESG
* Specification Document(s): {{sec-ear-appraisal}} of {{&SELF}}

### Transport Identity Key

* Claim Name: eat_transport_identity_key
* Claim Description: Transport Identity Key
* JWT Claim Name: eat_transport_identity_key
* Claim Key: 1012 (suggested)
* Claim Value Type(s): byte string or text string (SubjectPublicKeyInfo), or array (digest)
* Change Controller: IESG
* Specification Document(s): {{sec-transport-identity-key}} of {{&SELF}}

### Secret Wrapping Keys

* Claim Name: eat_secret_wrapping_keys
* Claim Description: Secret Wrapping Keys
* JWT Claim Name: eat_secret_wrapping_keys
* Claim Key: 1013 (suggested)
* Claim Value Type(s): map (JWK Set) or array (COSE_KeySet)
* Change Controller: IESG
* Specification Document(s): {{sec-secret-wrapping-keys}} of {{&SELF}}

### Endorser Claims

* Claim Name: ear_endorser_claims
* Claim Description: Endorser Claims
* JWT Claim Name: ear_endorser_claims
* Claim Key: 1014 (suggested)
* Claim Value Type(s): map
* Change Controller: IESG
* Specification Document(s): {{sec-ear-appraisal}} of {{&SELF}}

### Reference Value Provider Claims

* Claim Name: ear_reference_value_provider_claims
* Claim Description: Reference Value Provider Claims
* JWT Claim Name: ear_reference_value_provider_claims
* Claim Key: 1015 (suggested)
* Claim Value Type(s): map
* Change Controller: IESG
* Specification Document(s): {{sec-ear-appraisal}} of {{&SELF}}

### EAT Freshness Model

* Claim Name: eat_freshness_model
* Claim Description: Freshness Model
* JWT Claim Name: eat_freshness_model
* Claim Key: 1016 (suggested)
* Claim Value Type(s): text (JSON) or integer (CBOR)
* Change Controller: IESG
* Specification Document(s): {{sec-freshness-model}} of {{&SELF}}

--- back

# Collated CDDL

~~~
{::include-fold cddl/ear-base-autogen.cddl}
~~~

# Open Policy Agent Example

Open Policy Agent [OPA](https://www.openpolicyagent.org) is a popular and
flexible policy engine that is used in a variety of contexts, from cloud to
IoT.  OPA policies are written using a purpose-built, declarative programming
language called
[Rego](https://www.openpolicyagent.org/docs/latest/policy-language/).  Rego has
been designed to handle JSON claim-sets and their JWT envelopes as first class
objects, which makes it an excellent fit for dealing with JWT EARs.

The following example illustrates an OPA policy that a Relying Party would use
to make decisions based on a JWT EAR received from a trusted Verifier.

~~~ rego
package ear

ear_appraisal = {
    "verified": signature_verified,
    "appraisal-status": status,
    "trustworthiness-vector": trust_vector,
} {
    # verify EAR signature is correct and from one of the known and
    # trusted verifiers
    signature_verified := io.jwt.verify_es256(
        input.ear_token,
        json.marshal(input.trusted_verifiers)
    )

    # extract the EAR claims-set
    [_, payload, _] := io.jwt.decode(input.ear_token)

    # access the attester-specific appraisal record
    app_rec := payload.submods.PARSEC_TPM
    status := app_rec["ear_status"] == "affirming"

    # extract the trustworhiness vector for further inspection
    trust_vector := app_rec["ear_trustworthiness_vector"]
}

# add further conditions on the trust_vector here
# ...
~~~

The result of the policy appraisal is the following JSON object:

~~~ json
{
    "ear_appraisal": {
        "appraisal-status": true,
        "trustworthiness-vector": {
            "executables": 2,
            "hardware": 2,
            "instance-identity": 2
        },
        "verified": true
    }
}
~~~

For completeness, the trusted Verifier public key and the EAR JWT used in the
example are provided below.

~~~
=============== NOTE: '\' line wrapping per RFC 8792 ================
{
    "ear_token": "eyJhbGciOiJFUzI1NiIsInR5cCI6IkpXVCJ9.eyJlYXIucmF3L\
WV2aWRlbmNlIjoiTnpRM01qWTVOek0yTlRZek56UUsiLCJlYXIudmVyaWZpZXItaWQiO\
nsiYnVpbGQiOiJ2dHMgMC4wLjEiLCJkZXZlbG9wZXIiOiJodHRwczovL3ZlcmFpc29uL\
XByb2plY3Qub3JnIn0sImVhdF9wcm9maWxlIjoidGFnOmdpdGh1Yi5jb20sMjAyMzp2Z\
XJhaXNvbi9lYXIiLCJpYXQiOjEuNjY2NTI5MTg0ZSswOSwianRpIjoiNTViOGIzZmFkO\
GRkMWQ4ZWFjNGU0OGYxMTdmZTUwOGIxMWY4NDRkOWYwMTg5YmZlZDliODc1MTVhNjc1N\
DI2NCIsIm5iZiI6MTY3NzI0Nzg3OSwic3VibW9kcyI6eyJQQVJTRUNfVFBNIjp7ImVhc\
i5hcHByYWlzYWwtcG9saWN5LWlkIjoiaHR0cHM6Ly92ZXJhaXNvbi5leGFtcGxlL3Bvb\
GljeS8xLzYwYTAwNjhkIiwiZWFyLnN0YXR1cyI6ImFmZmlybWluZyIsImVhci50cnVzd\
HdvcnRoaW5lc3MtdmVjdG9yIjp7ImV4ZWN1dGFibGVzIjoyLCJoYXJkd2FyZSI6Miwia\
W5zdGFuY2UtaWRlbnRpdHkiOjJ9LCJlYXIudmVyYWlzb24ua2V5LWF0dGVzdGF0aW9uI\
jp7ImFrcHViIjoiTUZrd0V3WUhLb1pJemowQ0FRWUlLb1pJemowREFRY0RRZ0FFY2pTc\
DhfTVdNM2d5OFR1Z1dPMVRwUVNqX3ZJa3NMcEMtZzhsNVMzbHBHYjdQV1dHb0NBakVQO\
F9BNTlWWndMWGd3b1p6TjBXeHVCUGpwYVdpV3NmQ1EifX19fQ.3Ym-f1LEgamxePUM7h\
6Y2RJDGh9eeL0xKor0n1wE9jdAnLNwm3rTKFV2S2LbqVFoDtK9QGalT2t5RnUdfwZNmg\
",
    "trusted_verifiers": {
        "keys": [
            {
                "alg": "ES256",
                "crv": "P-256",
                "kty": "EC",
                "x": "usWxHK2PmfnHKwXPS54m0kTcGJ90UiglWiGahtagnv8",
                "y": "IBOL-C3BttVivg-lSreASjpkttcsz-1rb7btKLv8EX4"
            }
        ]
    }
}
~~~

# Open Issues

<cref>Note to RFC Editor: please remove before publication.</cref>

The list of currently open issues for this document can be found at
[](https://github.com/ietf-rats-wg/draft-ietf-rats-ear/issues).

# Acknowledgments
{:numbered="false"}

Many thanks to
Dave Thaler,
Dhawal Kumar,
Ding Ma,
Greg Kostal,
Hannes Tschofenig,
Jerry Yu,
Mikko Ylinen,
Raghuram Yeluri,
Simon Frost,
Steven Bellock,
Tobin Feldman-Fitzthum,
Yogesh Deshpande
for helpful comments and discussions that have shaped this document.
