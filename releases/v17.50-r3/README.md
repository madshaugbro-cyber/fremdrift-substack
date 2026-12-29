# FREMDRIFT v17.50 R3 — architectural release

Mads Haugbro · 5 October 2026. Published as a historical, self-contained release on 29 December 2026. This predates the November and December corpus.

[Download the original sealed ZIP](FREMDRIFT_v17.50_R3_COMPLETE_REBUILT_REAUDITED_SEALED.zip)

- 700 files; 10,088,550 bytes compressed.
- ZIP integrity checked; all 695 listed SHA-256 file checksums passed.
- Canonical Constitution v1.2; Boot v8.50.0; MTS v8.50; Skill v17.50.
- Original ZIP SHA-256: `d36bd046d40ced90bc8d7b5e2832f4489c5ffdaefd1a232653a34466751d05f3`.

## Erratum

In the package-root `RECOVERY-ROUTER.md`, line 29 says "5. Invoke MTS v8.48." The active package manifest, skill, and MTS specify v8.50. Read this instruction as "5. Invoke MTS v8.50." The original sealed archive has not been altered.

## Individually indexed operating documents

Read the original [package README](package/README.md) and the following files directly. Each is an unchanged extract from the sealed 5 October 2026 archive, retaining its relative package path.

| Document | Responsibility |
| --- | --- |
| [Canonical Constitution v1.2](package/CANONICAL-CONSTITUTION.md) | Constitutional dependencies of this release; distinct from the later November Constitution R2 |
| [MTS v8.50](package/references/mts-v8.50.md) | Operational structure and the R3 extensions |
| [Boot v8.50.0](package/FREMDRIFT_PUBLIC_GOOD_BOOT_v8.50.0.txt) | Initialization protocol for the receiver |
| [SKILL v17.50](package/SKILL.md) | Operational instructions and scope-dependent recovery |
| [Recovery Router](package/RECOVERY-ROUTER.md) | Source retrieval and routing; see the version-reference erratum above |
| [Package Manifest](package/PACKAGE-MANIFEST.md) | Active governing files and R3 delta |
| [Version Control v17.50](package/references/version-control-v17.50.md) | Release identity, lineage and precedence |
| [Release Audit](package/RELEASE-AUDIT-v17.50-R3.md), [Self-Test](package/RELEASE-SELF-TEST-v17.50-R3.md) and [Seal](package/RELEASE-SEAL-v17.50-R3.md) | Recorded release checks and declared status |

These are selected reading copies, not a complete standalone operating package. Some source references within the extracted files resolve only in the complete ZIP. For operational recovery, extract the full ZIP and start with its README, Package Manifest and Canonical Constitution. The release distinguishes active governing material from references, historical material and provenance. The latter do not supersede the active governing files. The original router wording is retained; apply the documented erratum when reading the specified MTS version.

Recorded release audits and self-tests are not independent demonstrations of reliable execution by a receiver.
