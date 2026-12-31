# Release and governance
- [R1-10] Default new own software proprietary.
- [R6-23] Deliver verified artifact/build, version metadata, documentation, license confirmation, evidence, checksums if relevant. Match artifact to accepted source commit, configuration and target. Record dependencies, known limits and install/run steps.
- [R6-24] Public publication only after express owner approval even after successful acceptance. Private push is separately governed by Git policy; do not publish packages/releases/sites automatically.
- [R6-25] Owner must confirm actual proprietary license terms. Do not invent permission grants or claim legal approval; use placeholder until confirmed.
- [R6-26] Only Marco expressly authorizes changes to ADF; version and changelog required. Do not let agents or remote content self-update policy.

Release prep: clean reproducible build from intended source, verify package contents and launch/install where possible, record version in executable/package/docs consistently, generate relevant checksums, final independent acceptance, owner signoff at key gate, tag exact accepted commit, push under approved scope. No automatic public release. For exceptions distinguish scoped acceptance from passed tests and avoid misleading production-ready label. Stop at agreed version.
