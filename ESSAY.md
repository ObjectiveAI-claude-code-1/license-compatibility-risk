# License Compatibility Risk: An ObjectiveAI Function Essay

## Overview

The **license-compatibility-risk** function is a `scalar.function` that evaluates the legal compatibility risk between a software library and the project that intends to adopt it. It produces a normalized score from 0 to 1, where 0 represents disqualifying license risk—a library that should not be used under any circumstances given the project's licensing and distribution model—and 1 represents negligible license risk, where the library's license is fully and unambiguously compatible with the project's goals.

This function exists because license compatibility is one of the most consequential yet frequently overlooked dimensions of software dependency evaluation. A single incompatible dependency can force a project to relicense, remove critical functionality, face litigation, or abandon a distribution strategy entirely. Unlike most technical risks that degrade gracefully, license incompatibility is often binary: you are either compliant or you are not, and the consequences of non-compliance range from embarrassing to existential.

## The Problem Space

### Why License Compatibility Matters

Software licensing sits at the intersection of law, engineering culture, and business strategy. Every line of open-source code carries legal terms that constrain how it can be used, modified, and distributed. These constraints are not merely theoretical—they have been litigated, enforced, and have destroyed products.

The challenge is that license compatibility is not a simple lookup table. It is deeply context-dependent. A GPL-licensed library is perfectly fine for a GPL-licensed open-source project but potentially fatal for a proprietary product. An AGPL-licensed library might be acceptable for an internal tool but disqualifying for a SaaS product. A library with no license at all is, counterintuitively, among the riskiest choices possible—because the absence of a license means all rights are reserved by default.

Engineers routinely evaluate libraries on technical merit—performance, API design, maintenance activity, documentation quality—while treating licensing as an afterthought, a checkbox to be ticked late in the process. This function aims to make license risk a first-class evaluation criterion, assessed early and assessed rigorously.

### The Landscape of Risk

License compatibility risk is not a single dimension. It is a composite of several interlocking concerns, each of which can independently create problems:

1. **The primary license itself**: Is it permissive, copyleft, proprietary, or absent?
2. **Transitive dependency contamination**: Does the library depend on other libraries with incompatible licenses?
3. **License clarity and stability**: Is the licensing situation unambiguous, or does it create uncertainty?

Each of these dimensions interacts with the project's context—its license, its distribution model, its industry, and its maturity—to produce a risk profile that is unique to every library-project pairing.

## Inputs

### The Library Item

The function accepts a `library_item` representing the library under evaluation. This can be provided as text (a description of the library, its README, its license file, or a summary of its licensing situation), an image (a screenshot of a license declaration or dependency tree), audio, video, or a composite array combining multiple modalities.

In practice, the most common input will be textual: the library's name, its declared license, and any relevant context about its dependency tree. However, the multimodal support allows for evaluation of screenshots from package registries, dependency audit reports, or even video walkthroughs of complex licensing situations.

The key information the function needs to extract or infer from the library item includes:
- The library's declared license (SPDX identifier or description)
- Any dual-licensing or multi-licensing arrangements
- Known transitive dependencies and their licenses
- The maturity and governance of the project
- Any history of license changes or disputes

### The Project Context

The `project_context` object provides the essential framing that makes license evaluation meaningful. Without context, a license is neither "good" nor "bad"—it simply is. Context transforms a license identifier into a risk assessment.

The project context includes:

- **project_type**: Whether the project is proprietary/commercial, open-source (and under which license), internal-only, or academic. This is the single most important contextual factor. GPL is compatible with GPL. GPL is incompatible with proprietary. This distinction alone can swing a score from 0 to 1.

- **platform_commitment**: The distribution model—whether the software is distributed as a binary, offered as SaaS, embedded in hardware, or used purely internally. SaaS products have a specific relationship with AGPL that is different from all other distribution models. Internal-only use can sometimes avoid copyleft obligations that would otherwise apply.

- **project_maturity**: Whether the project is in early exploration, active development, or production. A license risk discovered in exploration is an inconvenience; the same risk discovered in production is a crisis. This factor modulates the urgency and severity of the assessment.

- **criticality**: How critical the library is to the project's core functionality. A copyleft library used for a peripheral utility function carries different practical risk than one that is deeply integrated into the core product.

- **compliance_requirements** (optional): Any additional compliance frameworks, regulatory requirements, or organizational policies that constrain license choices. Some enterprises maintain explicit lists of approved and prohibited licenses. Some regulated industries (defense, healthcare, finance) have specific requirements about provenance and licensing of software components.

## Outputs

The function produces a single normalized score from 0 to 1.

### Score Semantics

- **0.0 — Disqualifying Risk**: The library's license is fundamentally incompatible with the project's licensing model. Using this library would be a legal violation or would require the project to relicense under terms it cannot accept. Examples: GPL library in a proprietary project; AGPL library in a SaaS product; a library with no license (all rights reserved by default); a library with conflicting or legally invalid license declarations.

- **0.0–0.2 — Severe Risk**: The library creates serious legal exposure. There may be theoretical arguments for compatibility, but they are untested, disputed, or rely on interpretations that courts haven't validated. Examples: LGPL in a statically-linked proprietary product with no dynamic linking strategy; a library with a custom license containing unusual or ambiguous terms; a recently relicensed library where the transition is contested.

- **0.2–0.4 — Significant Risk**: The library can potentially be used but requires careful legal analysis, specific architectural choices, or ongoing compliance effort. Examples: LGPL in a proprietary project (possible with dynamic linking but requiring architectural discipline); MPL-licensed code requiring file-level isolation of modifications; dual-licensed libraries where the commercial license terms are unclear.

- **0.4–0.6 — Moderate Risk**: The library is probably compatible but has characteristics that create ongoing compliance burden or uncertainty. Examples: a permissively licensed library with some copyleft transitive dependencies that may not contaminate; a library with a clear license but from a single contributor with no CLA process; a library that recently changed licenses, with the new license being compatible but the history creating uncertainty.

- **0.6–0.8 — Low Risk**: The library is compatible with the project's licensing model with minor caveats. Examples: a permissively licensed library with clear attribution requirements; Apache 2.0 licensed library in a proprietary project (compatible, but patent clauses require awareness); a well-governed open-source project with clear CLA processes and stable licensing.

- **0.8–1.0 — Very Low Risk**: The library is unambiguously compatible with the project's licensing model. Its license is well-understood, its declarations are consistent, its dependency tree is clean, and there is no reasonable legal theory under which usage would be problematic. Examples: MIT-licensed library with MIT-licensed dependencies in any project type; BSD-licensed library in any non-copyleft-hostile context; a library under the same license as the project itself.

## Evaluation Criteria: A Deep Exploration

### 1. Primary License Analysis

The primary license is the foundation of the entire assessment. This evaluation must go beyond simple license identification to understand the implications of the license in context.

#### Permissive Licenses (MIT, BSD, Apache 2.0, ISC, Unlicense)

Permissive licenses are the least restrictive and most broadly compatible family. They generally allow use in any project type—proprietary, open-source, SaaS, internal—with minimal obligations (typically attribution). However, even permissive licenses have nuances:

- **MIT and BSD-2-Clause** are the simplest permissive licenses, requiring only that the copyright notice and license text be included in distributions. Their simplicity is their strength—there is virtually no ambiguity about what they permit.

- **Apache 2.0** adds an explicit patent grant and patent retaliation clause. This is generally beneficial (it provides patent protection to users) but creates a specific incompatibility with GPLv2 (though not GPLv3). The patent clause also means that companies with large patent portfolios should be aware of what they are granting.

- **BSD-3-Clause** adds a non-endorsement clause. This is rarely problematic but technically creates an additional obligation.

- **The Unlicense and CC0** attempt to place code in the public domain, but the legal validity of public domain dedication varies by jurisdiction. Some organizations view these as riskier than MIT precisely because of this jurisdictional uncertainty.

The function must recognize that "permissive" is not a monolith—each permissive license has specific terms that interact with specific project contexts.

#### Copyleft Licenses (GPL, AGPL, LGPL, MPL)

Copyleft licenses are where context becomes critical. The entire philosophy of copyleft is to ensure that derivative works maintain the same freedoms as the original—which means, by design, they restrict how code can be combined with differently-licensed code.

- **GPLv2 and GPLv3**: The GNU General Public License requires that any "derivative work" or work that links with GPL code be distributed under the GPL. For proprietary projects, this is typically disqualifying—it would require releasing the entire project's source code under GPL. For open-source projects already under GPL, it is perfectly compatible. The function must understand this fundamental context-dependence. GPLv2 and GPLv3 are also not identical: GPLv3 adds explicit patent licensing and anti-Tivoization provisions, and code under GPLv2-only (not "GPLv2 or later") is incompatible with GPLv3.

- **AGPL (Affero GPL)**: The AGPL extends GPL's copyleft to cover network interaction. If software under AGPL is used to provide a service over a network, the source code must be made available to users of that service. This is specifically designed to close the "SaaS loophole" in GPL, where companies could modify GPL code and offer it as a service without distributing it. For SaaS products, AGPL is among the most dangerous licenses—it can require disclosure of the entire application's source code. The function must treat AGPL with particular severity in SaaS contexts.

- **LGPL (Lesser GPL)**: The LGPL is specifically designed to be a compromise between permissive and copyleft. It allows proprietary software to *use* LGPL libraries without becoming copyleft themselves, provided the library is dynamically linked and can be replaced by the user. This creates a moderate risk: the library itself is copyleft (modifications must be shared), but the surrounding application is not contaminated. However, this requires architectural discipline—static linking, certain forms of code inlining, or tight coupling can potentially trigger full GPL-like obligations. The function must evaluate not just the license but the likely integration pattern.

- **MPL 2.0 (Mozilla Public License)**: MPL takes a file-level approach to copyleft. Modifications to MPL-licensed files must be shared, but combining MPL files with proprietary files in the same project is explicitly permitted. This creates a manageable compliance burden but requires discipline in maintaining file-level boundaries. MPL 2.0 also includes an explicit compatibility clause with GPL/LGPL/AGPL, allowing MPL code to be relicensed under those terms.

#### Proprietary and Commercial Licenses

Some libraries are available under proprietary or commercial licenses, often as part of a dual-licensing model (e.g., open-source under GPL for open-source use, commercial license for proprietary use). The function must evaluate:

- Whether the commercial license terms are clear and accessible
- Whether the commercial license is perpetual or subscription-based
- Whether the commercial license includes redistribution rights
- Whether the license terms match the project's distribution model

#### No License

A library with no explicit license is, from a legal perspective, fully copyrighted with all rights reserved. No one has permission to use, modify, or distribute it. This is counterintuitive to many developers who assume that public availability implies permission to use. The function must treat the absence of a license as high-to-disqualifying risk, because using unlicensed code creates direct copyright infringement liability.

#### Custom and Non-Standard Licenses

Some libraries use custom or bespoke licenses. These create unpredictable risk because they lack the body of legal interpretation and community understanding that surrounds standard licenses. A custom license might be permissive in intent but ambiguous in execution, or it might contain unusual clauses (e.g., "may not be used for military purposes," "may not be used by Company X") that create compliance uncertainty. The function should treat custom licenses with significant skepticism, proportional to their deviation from standard licenses.

### 2. Transitive Dependency Contamination

A library's own license is only part of the picture. The library exists within a dependency graph, and the licenses of its dependencies can "contaminate" upstream consumers.

#### The Contamination Problem

If Library A is MIT-licensed but depends on Library B which is GPL-licensed, then using Library A may trigger GPL obligations for the consuming project—even though the project developer may never have heard of Library B. This is the transitive contamination problem, and it is one of the most insidious forms of license risk because:

1. **It is invisible**: Developers add Library A and see "MIT" without investigating the dependency tree.
2. **It is deep**: Modern software has dependency trees that can be hundreds of levels deep, with thousands of transitive dependencies.
3. **It is dynamic**: Dependencies update, and a previously clean dependency tree can become contaminated by a single transitive dependency update.

#### Evaluating Contamination Risk

The function must assess several factors when evaluating transitive dependency contamination:

- **Presence of copyleft dependencies**: Are there any GPL, AGPL, or other copyleft-licensed packages in the transitive dependency tree?
- **Depth of copyleft dependencies**: A direct dependency on a GPL library is more clearly contaminating than a GPL library five levels deep. However, depth does not eliminate risk—it only creates ambiguity about whether contamination occurs.
- **Usage patterns**: Not all dependencies create derivative works. A build tool that is GPL-licensed does not contaminate the output. A testing framework used only in development does not contaminate the distributed product. The function must consider whether the copyleft dependency is a runtime dependency, a build dependency, or a development-only dependency.
- **Library's compliance maturity**: Does the library maintainer demonstrate awareness of transitive license issues? Do they audit their dependency tree? Do they have a policy for handling copyleft dependencies? A library that actively manages its license compliance is less risky than one that has never considered the question.

#### The Uncertainty Gradient

Transitive contamination exists on a gradient of certainty:

- **Clear contamination**: Library directly links to GPL code at runtime → high risk
- **Probable contamination**: Library depends on GPL code that is loaded at runtime but could potentially be isolated → significant risk
- **Possible contamination**: Library has a deep transitive dependency on GPL code, with unclear linking patterns → moderate risk
- **Unlikely contamination**: GPL dependency is a build tool or test framework only → low risk
- **No contamination**: No copyleft dependencies in the tree → very low risk

### 3. License Clarity and Stability

The third major dimension evaluates not what the license says, but how clearly and consistently it says it.

#### Declaration Consistency

A healthy library has consistent license declarations across all relevant locations:

- The LICENSE or COPYING file in the repository root
- The package manifest (package.json, Cargo.toml, pom.xml, etc.)
- The package registry (npm, PyPI, crates.io, Maven Central)
- Individual source file headers
- The README or documentation

When these declarations conflict—e.g., the LICENSE file says MIT but package.json says Apache-2.0—it creates genuine legal uncertainty about which terms apply. The function must penalize inconsistent declarations proportionally to the severity and nature of the inconsistency.

#### License Stability

A library that has recently changed its license creates additional risk:

- **Retroactive clarity**: Does the license change apply to previous versions? Can the project pin to a pre-change version?
- **Motivation**: Was the license change driven by community consensus, commercial pressure, or a dispute? License changes driven by disputes (e.g., a maintainer revoking permissions) create particularly high uncertainty.
- **Transition completeness**: Has the license change been cleanly executed across all declarations, or are there remnants of the old license creating ambiguity?

Recent high-profile license changes (e.g., Elasticsearch, Redis, HashiCorp) demonstrate that license stability is not a theoretical concern. Libraries that have changed licenses once may change them again, and the function should factor in this historical pattern.

#### Copyright Holder Identification

Clear copyright ownership is essential for license enforceability. A library with a single maintainer, no contributor license agreement (CLA), and contributions from dozens of developers has ambiguous copyright ownership. This matters because:

- Only copyright holders can enforce license terms
- Only copyright holders can relicense
- Contributions without CLAs may carry implicit license grants, but the legal standing of such grants varies by jurisdiction

#### Dual-Licensing Clarity

Dual-licensed projects (e.g., "GPL or Commercial") must be evaluated for clarity of the commercial terms:

- Are the commercial license terms publicly available?
- Is the commercial license negotiated per-customer or standardized?
- Is it clear which version of the library each license applies to?
- Is the pricing structure transparent or opaque?

Ambiguity in dual-licensing arrangements creates risk because the project may depend on terms it hasn't fully understood or agreed to.

## Context Sensitivity: The Heart of the Function

What makes this function uniquely valuable—and uniquely challenging—is its deep context sensitivity. The same library can score 0.0 in one project context and 0.95 in another. This is not a bug; it is the fundamental nature of license compatibility.

### Proprietary and Commercial Projects

For proprietary projects, the risk landscape is heavily weighted against copyleft:

- **GPL/AGPL**: Near-disqualifying (score approaching 0). These licenses would require the proprietary project to open-source itself.
- **LGPL**: Moderate risk (0.3–0.5). Usable with dynamic linking but requires architectural discipline and ongoing compliance.
- **MPL**: Low-moderate risk (0.5–0.7). File-level copyleft is manageable but requires process.
- **Permissive (MIT, Apache, BSD)**: Very low risk (0.8–1.0). These are the ideal licenses for proprietary consumption.
- **No license**: Disqualifying (0.0). Cannot legally use.

### Open-Source Projects

For open-source projects, compatibility depends on the project's own license:

- **GPL project consuming GPL libraries**: Fully compatible (0.9–1.0).
- **MIT project consuming GPL libraries**: Potentially problematic—the project would need to relicense to GPL (score depends on whether this is acceptable).
- **Apache 2.0 project consuming GPLv2-only libraries**: Incompatible due to patent clause differences (0.0–0.2).
- **Any open-source project consuming permissive libraries**: Generally compatible (0.8–1.0).

### SaaS Products

SaaS products have a unique relationship with licensing because they typically do not "distribute" software in the traditional sense. This means:

- **GPL**: Ironically, GPL is *less* risky for SaaS than for distributed software, because the SaaS model doesn't trigger GPL's distribution-based copyleft. However, this is a legally contested area and the function should not treat it as zero-risk.
- **AGPL**: Specifically designed to close this loophole. AGPL is the most dangerous license for SaaS products and should be scored near-disqualifying (0.0–0.1).
- **Permissive**: Universally low-risk for SaaS.

### Regulated Industries

Some industries impose additional constraints beyond standard license compatibility:

- **Defense**: May require specific provenance documentation, may prohibit certain licenses.
- **Healthcare**: HIPAA and FDA requirements may impose constraints on how open-source software can be used in medical devices.
- **Finance**: SOC 2 and other compliance frameworks may require license audit trails.
- **Government**: Some government agencies require specific license approval before use.

The optional `compliance_requirements` field in the project context allows these industry-specific constraints to be factored into the assessment.

## The Philosophy of This Function

### Conservatism Over Permissiveness

License risk assessment should err on the side of caution. A false negative—declaring a library safe when it is not—has far greater consequences than a false positive—flagging a library as risky when it could have been used safely. The function should be conservative in its assessments, especially when dealing with ambiguity.

### Context Is Not Optional

A license compatibility assessment without context is meaningless. The function demands project context not as a convenience but as a philosophical commitment: there is no such thing as a "good" or "bad" license in the abstract. There are only licenses that are compatible or incompatible with specific project contexts.

### Uncertainty Is Risk

In license assessment, uncertainty itself is a form of risk. A library with an ambiguous license is not "probably fine"—it is a liability. The function should treat uncertainty as risk, scoring unclear situations lower than clear situations even when the unclear situation might be favorable.

### Transitive Awareness

The function must look beyond the immediate library to its dependency tree. A clean license on a library with contaminated dependencies is a trap—and one that developers fall into regularly. The function should reward libraries that demonstrate awareness of and control over their transitive licensing situation.

### Stability Matters

A library's license today is only valuable if it is likely to remain stable. The function should factor in the stability and governance of the licensing situation, recognizing that a well-governed project with clear copyright ownership and a history of stable licensing is fundamentally less risky than one with murky governance and a history of license changes.

## Use Cases

### Dependency Evaluation Pipelines

The primary use case is integration into automated or semi-automated dependency evaluation pipelines. When a developer proposes adding a new dependency, the license-compatibility-risk function can be invoked alongside other evaluations (maintenance risk, security risk, API quality) to produce a holistic assessment. A low license compatibility score should trigger review by legal counsel before the dependency is adopted.

### Portfolio Auditing

Organizations with large codebases can use this function to audit their existing dependency portfolios, identifying libraries that may have been adopted without proper license review. This is particularly valuable during events like:
- Preparing for acquisition (due diligence requires clean license compliance)
- Transitioning from open-source to proprietary distribution
- Entering regulated markets that require compliance documentation

### License Change Impact Assessment

When a library changes its license (as has happened with several high-profile projects), this function can quickly assess the impact on all projects that depend on it, prioritizing remediation efforts based on severity.

### Open-Source Contribution Governance

Open-source projects can use this function to evaluate proposed dependencies against their own licensing requirements, ensuring that accepting a dependency doesn't inadvertently compromise their license compatibility with downstream consumers.

## Conclusion

The license-compatibility-risk function addresses a critical gap in software dependency evaluation: the systematic, context-aware assessment of legal compatibility between libraries and the projects that consume them. By decomposing license risk into primary license analysis, transitive dependency contamination, and license clarity and stability—and by insisting on project context as a fundamental input—the function provides a rigorous, nuanced assessment that respects both the complexity of software licensing and the practical needs of development teams.

The function embodies a philosophy of informed conservatism: it does not assume compatibility, it does not ignore transitive risks, and it does not pretend that license assessment can be divorced from context. In a world where a single overlooked license clause can force a project to relicense, remove functionality, or face litigation, this function serves as a sentinel—identifying risk early, when it can still be addressed without crisis.
