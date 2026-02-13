# License Compatibility Risk Function

## Overview

The `license-compatibility-risk` function is a scalar ObjectiveAI function that evaluates the legal compatibility risk between a software library and the project that intends to adopt it. It produces a normalized score from 0 to 1, where:

- **0.0** = Disqualifying license risk (e.g., GPL for proprietary project, AGPL for SaaS, no license)
- **1.0** = Very low license risk (permissive license, clear declarations, clean dependency tree)

## Use Cases

- **Dependency Evaluation Pipelines**: Evaluate new library proposals early in the adoption process
- **Portfolio Auditing**: Audit existing dependencies in large codebases to identify licensing risks
- **License Change Impact Assessment**: Quickly assess impact when a library changes its license
- **Open-Source Governance**: Ensure new dependencies don't compromise downstream license compatibility

## Evaluation Criteria

The function evaluates three key dimensions:

### 1. Primary License Compatibility
Assesses whether the library's primary license is fundamentally compatible with the project context:
- **Permissive licenses** (MIT, BSD, Apache 2.0, ISC) are broadly compatible with any project
- **GPL v2/v3** is disqualifying for proprietary projects but fully compatible with GPL projects
- **AGPL** is specifically dangerous for SaaS products due to network interaction clauses
- **LGPL** creates moderate risk for proprietary projects requiring dynamic linking discipline
- **No license** means all rights reserved—disqualifying risk
- **Custom licenses** carry unpredictable risk proportional to deviation from standards

### 2. Transitive Dependency Contamination
Evaluates whether the library's dependency tree contains copyleft licenses that could propagate incompatible obligations:
- **Direct GPL/AGPL runtime dependencies** cause immediate contamination
- **Build-time or development-only** copyleft dependencies do NOT contaminate
- **Library's compliance maturity** affects how well transitive licensing is managed
- **Unclear linking patterns** increase uncertainty and risk

### 3. License Clarity and Stability
Assesses clarity, consistency, and stability of the licensing situation:
- **Declaration consistency** across LICENSE files, manifests, registries, headers, and documentation
- **License stability** - history of changes and whether changes were clean or contested
- **Copyright holder clarity** - whether ownership is clear and enforceable
- **Dual-licensing clarity** - for commercial licenses, whether terms are publicly available

## Context Sensitivity

The same library can score very differently depending on project context:

```
MIT library + proprietary project = HIGH (0.9-1.0)
GPL library + proprietary project = DISQUALIFYING (0.0-0.1)
GPL library + GPL open-source project = HIGH (0.9-1.0)
AGPL library + SaaS product = DISQUALIFYING (0.0-0.05)
```

## Input Schema

```json
{
  "library_item": "Library representation (text, image, audio, video, or composite array)",
  "project_context": {
    "project_type": "proprietary|open-source|internal-only|academic",
    "project_license": "Project's own license (if open-source)",
    "platform_commitment": "binary-distribution|saas|embedded-hardware|internal-use",
    "project_maturity": "exploration|active-development|production",
    "criticality": "peripheral|moderate|core",
    "compliance_requirements": ["Optional: defense, healthcare-hipaa, finance-soc2, government"]
  }
}
```

## Output

A single normalized score from 0.0 to 1.0 representing overall license compatibility risk.

## Philosophy

The function embodies five core principles:

1. **Conservatism Over Permissiveness**: Fails conservatively; uncertainty is treated as risk
2. **Context Is Not Optional**: Meaningless without project context; context determines all compatibility
3. **Uncertainty Is Risk**: Ambiguous licenses score lower than clear ones even if theoretically compatible
4. **Transitive Awareness**: Looks beyond immediate license to full dependency tree
5. **Stability Matters**: Recent or contested license changes increase risk perception

## Examples

### High Risk: GPL in Proprietary Project
```json
{
  "library_item": "GPL v2 licensed database library",
  "project_context": {
    "project_type": "proprietary",
    "platform_commitment": "binary-distribution",
    "project_maturity": "production",
    "criticality": "core"
  }
}
```
**Score**: ~0.05 (DISQUALIFYING)

### Very Low Risk: MIT in Proprietary Project
```json
{
  "library_item": "MIT-licensed utility library",
  "project_context": {
    "project_type": "proprietary",
    "platform_commitment": "binary-distribution",
    "project_maturity": "production",
    "criticality": "peripheral"
  }
}
```
**Score**: ~0.95 (HIGHLY COMPATIBLE)

### Moderate Risk: Transitive Contamination
```json
{
  "library_item": "MIT library with direct GPL v2 dependency",
  "project_context": {
    "project_type": "proprietary",
    "platform_commitment": "binary-distribution",
    "project_maturity": "production",
    "criticality": "core"
  }
}
```
**Score**: ~0.2 (SIGNIFICANT RISK)

### High Risk: AGPL in SaaS
```json
{
  "library_item": "AGPL v3 licensed library",
  "project_context": {
    "project_type": "proprietary",
    "platform_commitment": "saas",
    "project_maturity": "production",
    "criticality": "core"
  }
}
```
**Score**: ~0.02 (DISQUALIFYING)

## Best Practices

1. **Evaluate early**: Check license compatibility before adoption, not after integration
2. **Check transitive**: Don't just check the library's license; audit its full dependency tree
3. **Consistency matters**: Verify license declarations are consistent across all documentation
4. **Regulatory awareness**: Factor in industry-specific compliance requirements
5. **Document decisions**: Record why you chose to accept or reject a particular license risk

## Further Reading

- [GNU Licensing FAQ](https://www.gnu.org/licenses/gpl-faq.html)
- [SPDX License List](https://spdx.org/licenses/)
- [Open Source Initiative Licenses](https://opensource.org/licenses)
