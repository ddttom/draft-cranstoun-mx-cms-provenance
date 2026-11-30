---
title: "An MX Profile of the Content Provenance Specification for Content Management Systems"
abbrev: "MX CMS Provenance Profile"
docname: draft-cranstoun-mx-cms-provenance
date: 2026-11-28
consensus: false
keyword:
  - provenance
  - content management
  - metadata
  - machine experience
author:
  -
    fullname: Tom Cranstoun
    organization: CogNovaMX
    email: info@cognovamx.com
normative:
  RFC2119:
  RFC8174:
  CPS-0.4:
    title: "Content Provenance Specification, Draft 0.4"
    author:
      -
        fullname: Olivier Dobberkau
    date: 2026-11-13
    target: https://github.com/dkd-dobberkau/content-provenance-spec/blob/draft-0.4/specification.md
  HTML:
    title: "HTML Living Standard"
    author:
      -
        organization: WHATWG
    target: https://html.spec.whatwg.org/
informative:
  RFC3339:
  W3C-JSON-LD11:
    title: "JSON-LD 1.1"
    author:
      -
        organization: W3C
    date: 2020-07-16
    target: https://www.w3.org/TR/json-ld11/
  TYPO3-DEMO:
    title: "Content Provenance Specification demonstration site (TYPO3)"
    author:
      -
        organization: dkd Internet Service GmbH
    target: https://demo.cms-provenance.org/
  MX-CORE:
    title: "MX Core Metadata"
    author:
      -
        organization: CogNovaMX
    target: https://mx.allabout.network/specs/core-metadata.html

--- abstract

This document defines a profile of the Content Provenance Specification (CPS) for content management systems. A page published under this profile carries the CPS Provenance Record unchanged, a fixed set of MX metadata names in its HTML head, and a Markdown alternate whose front matter points back to the Record. The profile adds no member to the Record. It fixes the names, values and order of the head metadata so that a reader that does not process JSON-LD can find the Record, the Document URL and the Document's dates, and so that two independent implementations emit the same bytes for the same facts.

--- middle

# Introduction

The Content Provenance Specification {{CPS-0.4}} defines a signed JSON-LD Provenance Record for each published page, a canonical text hash over the page, fact-level addressing and a well-known audit endpoint. CPS is the authority for how a content management system records, signs, addresses and lists the provenance of what it publishes.

Many readers of a published page do not process JSON-LD. A crawler, a link preview, a search indexer or a language model reading the head of a page looks for named metadata elements. MX {{MX-CORE}} names a small set of such elements for the canonical location of a document, its summary, the specification it conforms to, its training-data policy and its dates.

Two independent implementations emit the elements this profile defines: the TYPO3 demonstration site for CPS {{TYPO3-DEMO}} and the Intent CMS. This document records the shape both emit, so that a third implementation can produce the same output and a reader can rely on it.

This profile does not define a provenance record, a signature format, a fact model or an audit endpoint. Each of those is defined by CPS, and a conforming implementation follows CPS for them.

# Conventions and Definitions

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 {{RFC2119}} {{RFC8174}} when, and only when, they appear in all capitals, as shown here.

The following terms are used:

Document:
: A page published by a content management system, served as HTML {{HTML}}.

Document URL:
: The absolute URL at which the Document is served, and the URL its canonical link names.

Record:
: The CPS Provenance Record for the Document, as defined by {{CPS-0.4}}, serialised as JSON-LD {{W3C-JSON-LD11}}.

Head metadata:
: The `meta` elements with a `name` attribute in the `head` element of the Document.

Markdown alternate:
: A Markdown rendering of the Document's content, linked from the Document with a `link` element whose `rel` is `alternate` and whose `type` is `text/markdown`.

Publisher:
: The software that composes and serves the Document.

# The Record {#record}

A Publisher conforming to this profile MUST include the Record in the Document as the content of a `script` element whose `type` is `application/ld+json`.

The Record MUST conform to {{CPS-0.4}}. This profile adds no member to the Record and changes none. A Publisher MUST NOT add a member to the Record to carry a value this profile defines.

The Record MAY be unsigned. A Publisher that signs the Record MUST follow {{CPS-0.4}} for the signature, and the signature MUST NOT change any value from which this profile's head metadata is derived.

# Head Metadata {#head-metadata}

## Names and Values {#names}

A Publisher conforming to this profile MUST emit the following head metadata, each as a `meta` element with the given `name` and the given value in its `content` attribute:

`mx:canonicalUri`:
: REQUIRED. The Document URL.

`mx:summary`:
: RECOMMENDED. A one-sentence summary of the Document. Where the Document carries a `meta` element named `description`, the value SHOULD equal that element's value.

`mx:conformsTo`:
: REQUIRED. The URL of the version of the Content Provenance Specification the Record follows. For a Record that follows {{CPS-0.4}}, the value is `https://github.com/dkd-dobberkau/content-provenance-spec/blob/draft-0.4/specification.md`.

`mx:trainingDataPolicy`:
: OPTIONAL. A statement, in natural language, of the terms on which the Document may be used to train a machine learning model.

`mx:created`:
: REQUIRED. The calendar date, in the form `YYYY-MM-DD` {{RFC3339}}, of the Record's `datePublished`.

`mx:modified`:
: REQUIRED. The calendar date, in the form `YYYY-MM-DD` {{RFC3339}}, of the Record's `dateModified`, or of its `lastSubstantiveRevision` where the Record has no `dateModified`.

A Publisher MUST NOT emit any of these names more than once in a Document.

## Derivation {#derivation}

The values of `mx:created` and `mx:modified` MUST be derived from the Record, so that the head metadata and the Record cannot disagree. A Publisher MUST NOT set either value from a source other than the Record.

The value of `mx:canonicalUri` MUST equal the Document URL that the Record's signature covers, when the Record is signed.

## Order

A Publisher SHOULD emit the head metadata in the order in which the names are listed in {{names}}. A Publisher that emits a `meta` element named `author` SHOULD emit it immediately before `mx:canonicalUri`.

Order carries no meaning for a reader. A fixed order lets two Publishers emit identical bytes for identical facts, which lets a test compare their output directly.

# The Markdown Alternate {#markdown-alternate}

A Publisher SHOULD provide a Markdown alternate for each Document.

A Markdown alternate that begins with YAML front matter MAY carry a top-level `cps` mapping with the following members:

`record`:
: The value of the Record's `@id`.

`signedDocument`:
: The Document URL.

`contentHash`:
: The value of the Record's `contentHash`.

The mapping MAY also carry:

`conformance`:
: The value of the Record's `cpsConformance`.

`key`:
: The URL of the public key that verifies the Record's signature, as {{CPS-0.4}} lists it at its audit endpoint.

When the `cps` mapping is present, each member MUST equal the corresponding value of the Record, and the Markdown alternate MUST NOT be treated as a replacement for the Record. A reader that needs to verify provenance MUST verify the Record served with the Document, as {{CPS-0.4}} defines.

# Stable Names Shared With CPS {#stable-names}

{{CPS-0.4}} adopts or refers to the following MX names. An implementation of this profile MUST NOT rename them:

`maintainedDate`:
: The date on which the content was last confirmed accurate. CPS adopts this name for the same meaning. It is distinct from `lastSubstantiveRevision`, which records the last substantive edit.

`provenanceOrigin`:
: The MX counterpart of the CPS `generator` member. It records the balance of human and machine work in producing the content, not the software that produced it.

`mxCompliance`:
: The MX conformance claim. CPS names its own conformance member differently so that the two claims are not confused.

# Conformance

A Publisher conforms to this profile when every Document it publishes meets the requirements of {{record}} and {{head-metadata}}. {{markdown-alternate}} applies to a Publisher that provides a Markdown alternate. {{stable-names}} applies to any specification or implementation that builds on this profile.

A conformance test for {{head-metadata}} can read the head metadata of a Document, parse the Record, and compare each value with the value derived from the Record.

# Implementation Status

This section is informative.

The TYPO3 demonstration site for CPS {{TYPO3-DEMO}} emits a signed Record, the head metadata in the names and order defined in {{head-metadata}}, and a Markdown alternate with a `cps` mapping.

The Intent CMS, a content management system by CogNovaMX, emits an unsigned Record with its `contentHash` computed from the canonical text of the Document as served, the head metadata in the names and order defined in {{head-metadata}}, and a Markdown alternate with a `cps` mapping. Signing of the Record with a site key is not yet implemented.

# Security Considerations

Head metadata is not covered by the Record's signature. A reader MUST NOT treat a value of head metadata as verified provenance. Where a value of head metadata and the Record disagree, the Record governs.

A Publisher that derives `mx:created` and `mx:modified` from the Record, as {{derivation}} requires, cannot emit dates that contradict the Record. A reader that finds such a contradiction SHOULD treat the Document as altered after publication.

The `cps` mapping in a Markdown alternate is a pointer, not evidence. An attacker able to alter the Markdown alternate can alter the mapping. A reader verifies provenance against the Record and its signature, as {{CPS-0.4}} defines.

`mx:trainingDataPolicy` is a declaration by the Publisher. It does not enforce the terms it states, and a reader that honours it relies on the Publisher's good faith.

# IANA Considerations

This document has no IANA actions.

--- back

# Acknowledgments

{:numbered="false"}

The names and order in this profile are those the TYPO3 reference implementation of the Content Provenance Specification already emits. The author thanks Olivier Dobberkau and the maintainers of that implementation, with whom the shape of the head metadata was agreed.
