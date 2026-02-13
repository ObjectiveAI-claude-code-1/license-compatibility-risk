# License Compatibility Risk: Function Tasks

This document defines the 3 core tasks that the **license-compatibility-risk** `scalar.function` must perform to evaluate the legal compatibility between a software library and the project that intends to adopt it.

## Task 1: Primary License Compatibility Assessment

**Purpose**: Evaluate the fundamental compatibility between the library's primary license and the project's licensing model, considering the project's distribution model and business constraints.

**What This Task Evaluates**:

This task determines whether the library's declared license is fundamentally compatible with the project context. It must identify the library's license (whether permissive like MIT/Apache/BSD, copyleft like GPL/AGPL/LGPL/MPL, proprietary/commercial, custom, or absent entirely) and assess its compatibility with the project's type (proprietary, open-source, internal-only, academic) and platform commitment (binary distribution, SaaS, embedded hardware, internal-use).

The task must understand the deep context-dependence of license compatibility:
- GPL/AGPL are near-disqualifying for proprietary projects but fully compatible with GPL open-source projects
- AGPL specifically targets SaaS distribution, making it uniquely dangerous for SaaS products
- LGPL creates moderate risk for proprietary projects, requiring architectural discipline (dynamic linking)
- MPL's file-level copyleft is more manageable than GPL but still requires compliance discipline
- Permissive licenses (MIT, BSD, Apache 2.0) are broadly compatible but have nuances (Apache 2.0's patent clauses, jurisdictional uncertainty around Unlicense/CC0)
- No license means all rights reserved—disqualifying risk regardless of project type
- Custom licenses create unpredictable risk proportional to their deviation from standard licenses

The task must also consider the project's maturity (exploration vs. production—same risk, different urgency) and criticality (peripheral utility vs. core functionality integration).

**Scoring Guidance**:
- **0.0 (Disqualifying)**: Fundamental incompatibility (GPL in proprietary project, AGPL in SaaS, no license, legally contradictory declarations)
- **0.0-0.2 (Severe)**: Serious legal exposure with untested or disputed compatibility theories (LGPL with static linking, custom license with ambiguous terms)
- **0.2-0.4 (Significant)**: Usable but requiring careful legal analysis and architectural choices (LGPL in proprietary with dynamic linking strategy, MPL requiring file-level isolation)
- **0.4-0.6 (Moderate)**: Probably compatible but with ongoing compliance burden (permissive license with some complexity, clear license but weak governance)
- **0.6-0.8 (Low)**: Compatible with minor caveats (permissive with attribution requirements, Apache 2.0's patent clauses in proprietary context)
- **0.8-1.0 (Very Low)**: Unambiguous compatibility (MIT/BSD in any context, library under same license as project)

**Binary Response Format**:
- **LOW**: The library's primary license creates significant-to-disqualifying risk given the project context. Fundamental incompatibility exists, or the license type/terms create serious legal exposure that would require project relicensing, architectural constraints, or extensive legal analysis.
- **HIGH**: The library's primary license is compatible or highly compatible with the project context. The license is permissive, matches the project's license, or is a manageable copyleft variant that fits the project's distribution model with acceptable compliance burden.

---

## Task 2: Transitive Dependency Contamination Risk

**Purpose**: Assess whether the library's dependency tree contains licenses that could "contaminate" the consuming project through transitive license obligations, particularly focusing on invisible copyleft risks deep in the dependency graph.

**What This Task Evaluates**:

This task addresses one of the most insidious forms of license risk: a library may have a compatible license itself, but depend on other libraries with incompatible licenses that propagate their obligations upward. If Library A is MIT-licensed but depends on Library B which is GPL-licensed, using Library A may trigger GPL obligations for the consuming project—even though the developer only investigated Library A's license.

The task must evaluate:
- **Presence of copyleft in the dependency tree**: Are there GPL, AGPL, LGPL, or other strong copyleft licenses anywhere in the transitive dependencies?
- **Depth and visibility**: Is the copyleft dependency direct (highly visible, clearly contaminating) or buried five levels deep (invisible, ambiguous)?
- **Usage pattern context**: Is the copyleft dependency a runtime dependency (contaminating), a build tool (non-contaminating), or a test framework (development-only, non-contaminating)?
- **Library's license hygiene**: Does the library maintainer demonstrate awareness of transitive license issues? Do they audit their dependency tree? Do they have documented policies for managing copyleft dependencies?

The uncertainty gradient:
- **Clear contamination**: Direct runtime dependency on GPL/AGPL code
- **Probable contamination**: Runtime dependency on copyleft code that could theoretically be isolated
- **Possible contamination**: Deep transitive copyleft dependency with unclear linking patterns
- **Unlikely contamination**: Copyleft dependency is build-time or development-only
- **No contamination**: Clean dependency tree with no copyleft licenses

The task must recognize that transitive contamination risk is:
- **Invisible**: Developers don't look past the immediate library's license
- **Deep**: Modern dependency trees can be hundreds of levels deep
- **Dynamic**: Dependencies update, and a clean tree can become contaminated by a transitive update

**Scoring Guidance**:
- **0.0-0.2**: Direct or highly probable copyleft contamination that fundamentally conflicts with project licensing
- **0.2-0.4**: Significant transitive contamination requiring legal analysis and potentially architectural isolation strategies
- **0.4-0.6**: Moderate contamination risk—copyleft present but potentially in non-contaminating contexts, or library shows poor license hygiene
- **0.6-0.8**: Low contamination risk—some weak copyleft or isolated instances, but library demonstrates good license management
- **0.8-1.0**: No meaningful contamination—clean dependency tree, or library actively manages and documents license compliance

**Binary Response Format**:
- **LOW**: The library's dependency tree contains significant copyleft contamination risk. There are GPL, AGPL, or other strong copyleft licenses in runtime dependencies, or the library demonstrates poor license hygiene with no evidence of transitive license management. The contamination could propagate incompatible obligations to the consuming project.
- **HIGH**: The library's dependency tree is clean or well-managed. There are no copyleft dependencies in runtime contexts, or any copyleft is limited to build/test contexts that don't contaminate. The library maintainers demonstrate awareness of and control over their transitive licensing situation.

---

## Task 3: License Clarity, Consistency, and Stability

**Purpose**: Evaluate the clarity, consistency, and stability of the library's licensing situation—assessing not just what the license says, but how clearly and reliably it says it, and whether it is likely to remain stable.

**What This Task Evaluates**:

This task recognizes that uncertainty itself is a form of risk. A library with a theoretically compatible license that is inconsistently declared, ambiguously documented, or historically unstable creates legal liability even if the license text would permit use.

The task must assess:

**Declaration Consistency**:
- Are license declarations consistent across LICENSE/COPYING file, package manifest (package.json, Cargo.toml, pom.xml), package registry (npm, PyPI, Maven Central), source file headers, and README/documentation?
- When declarations conflict (e.g., LICENSE file says MIT but package.json says Apache-2.0), it creates genuine legal uncertainty about which terms apply
- Are there multiple licenses declared without clarity about whether it's dual-licensing, multi-licensing, or license evolution?

**License Stability**:
- Has the library recently changed its license? Recent high-profile examples (Elasticsearch, Redis, HashiCorp) demonstrate this is not theoretical
- If changed: Does the change apply retroactively or can the project pin to a pre-change version? Was the change driven by community consensus, commercial pressure, or dispute?
- Is the transition complete across all declarations, or are there remnants creating ambiguity?
- Libraries that have changed once may change again—this historical pattern is a risk factor

**Copyright Ownership Clarity**:
- Is copyright ownership clear and enforceable?
- Single maintainer with contributions from many developers but no CLA creates ambiguous ownership
- Only copyright holders can enforce license terms, relicense, or clarify ambiguities
- Contributions without CLAs carry implicit license grants of uncertain legal standing across jurisdictions

**Dual-Licensing Clarity** (if applicable):
- For "GPL or Commercial" or similar arrangements: Are commercial terms publicly available or must they be negotiated?
- Is it clear which version of the library each license applies to?
- Is pricing transparent or opaque?
- Ambiguous dual-licensing creates risk because the project may depend on terms it hasn't understood

The task embodies the philosophical principle that **uncertainty is risk**: an ambiguous license is not "probably fine"—it is a liability.

**Scoring Guidance**:
- **0.0-0.2**: Contradictory declarations, no clear license, or severe stability issues (disputed license changes, legally invalid declarations)
- **0.2-0.4**: Significant inconsistency or ambiguity—conflicting declarations across important files, recent contested license change, unclear dual-licensing
- **0.4-0.6**: Moderate clarity issues—minor declaration inconsistencies, recent but clean license change, weak copyright governance
- **0.6-0.8**: Generally clear with minor concerns—consistent declarations with small gaps, stable licensing with some historical changes, adequate CLA processes
- **0.8-1.0**: Exemplary clarity and stability—perfectly consistent declarations, stable license history, clear copyright ownership, well-governed project

**Binary Response Format**:
- **LOW**: The library's licensing situation is ambiguous, inconsistent, or unstable. There are contradictory license declarations, recent or contested license changes, unclear copyright ownership, or ambiguous dual-licensing arrangements. The uncertainty itself creates legal risk even if the license might theoretically be compatible.
- **HIGH**: The library's licensing situation is clear, consistent, and stable. License declarations are consistent across all files and registries, the license has remained stable over time, copyright ownership is unambiguous, and any dual-licensing is clearly documented. The legal standing is solid and predictable.

---

## Integration Notes

These three tasks together compose the complete license compatibility risk assessment:

1. **Task 1** evaluates the **direct, immediate compatibility** of the library's own license with the project's constraints
2. **Task 2** evaluates the **hidden, transitive risks** from the dependency tree that could contaminate despite Task 1 passing
3. **Task 3** evaluates the **meta-risk of uncertainty**—whether the licensing situation is clear and stable enough to rely upon

A library must score well on all three dimensions to achieve a high overall compatibility score. Failure on any single dimension—even if the other two are perfect—creates meaningful risk:
- Perfect primary compatibility but copyleft contamination in dependencies → still risky
- Perfect primary compatibility and clean dependencies but ambiguous declarations → still risky
- Clean declarations and dependencies but fundamentally incompatible license → disqualifying

The function's final score should reflect the **most conservative** assessment across all three tasks, embodying the philosophical principle of **conservatism over permissiveness** in license risk evaluation.
