A scalar.function that evaluates license compatibility risk between a library and a project. Assesses whether the library's license is legally compatible with the project's licensing model and distribution strategy.

Input schema:
- library_item: The library representation (text, image, audio, video, or composite array)
- project_context: Object with project_type, platform_commitment, project_maturity, criticality, optional compliance_requirements

Evaluation criteria:
1. Primary License Analysis: Identify the license type (MIT, Apache, BSD, GPL, AGPL, LGPL, MPL, proprietary, custom, no license) and assess compatibility with project context. Permissive licenses (MIT/Apache/BSD) are universally low-risk. GPL is disqualifying for proprietary projects but compatible with GPL open-source projects. AGPL is specifically dangerous for SaaS products. LGPL creates moderate risk. Custom or no license creates unpredictable uncertainty.

2. Transitive Dependency Contamination: Assess whether the library has copyleft dependencies in its transitive dependency graph. Evaluate presence of GPL/AGPL dependencies, depth of dependencies, whether copyleft usage patterns might avoid contamination, and the library's license compliance maturity.

3. License Clarity and Stability: Evaluate clarity of licensing situation (clear, consistent license declarations vs. conflicting declarations), license stability (has license changed recently?), copyright holder identification, and for dual-licensed projects, clarity of commercial license terms.

Output: A normalized risk score from 0-1 where 0 indicates disqualifying license risk (e.g., GPL for proprietary project, AGPL for SaaS, no license, conflicting declarations) and 1 indicates very low license risk (permissive license, clear declarations, no copyleft dependencies, compatible with project type).

Context sensitivity:
- For proprietary/commercial projects: GPL/AGPL are near-disqualifying; permissive licenses score highest
- For open-source projects: GPL compatibility depends on project's own license; GPL-in-GPL is fine
- For SaaS products: AGPL is specifically dangerous due to network interaction clauses
- For regulated industries: Certain licenses may be prohibited by compliance frameworks