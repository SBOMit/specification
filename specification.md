# SBOMit Specification

This document is the draft 0.3.0 specification for SBOMit (SBOM on in-toto). It is not yet stable.

The key words "MUST", "MUST NOT", "REQUIRED", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

## 1 Introduction

### 1.1 Motivation

The accuracy of a Software Bill of Materials (SBOM) is limited by the evidence available to the tool that generates it. SBOMs are usually produced by scanning, from one of two kinds of evidence:

- **Declarations**, such as manifests and lockfiles, state what a build intends to use. They cover every dependency the build could use, including those for other platforms or targets, and may leave versions to be decided during the build.
- **Finished artifacts**, such as packages and container images, show what remains after the build. They omit tools and dependencies that influenced the result but left no trace in it.

Neither records which dependencies a particular build actually used, and neither reliably says where they came from. Only the build itself provides that evidence.

SBOMit derives SBOM content from evidence collected while the software is built. Each build step is observed, and what it read, ran, wrote, and downloaded is recorded as an [in-toto](https://in-toto.io) attestation, signed by the party that performed the step. That evidence corrects and completes an SBOM produced by conventional means: it corroborates what was used, adds what was used but left no trace, and records which version the build actually used and, where network access was recorded, where it came from.

in-toto serves two purposes here. Its attestation format carries the observations, so that any tool which records build activity can supply them. Its signatures and policies let a consumer authenticate them, establishing that each observation was made by a party trusted to perform that step. An SBOM derived from unauthenticated observations is more accurate than a scan alone but carries no stronger guarantee (§7.2).

### 1.2 Scope

This specification defines:

- what an attestation MUST record for SBOM content to be derived from it (§4);
- how attested artifacts are resolved into packages and files (§5);
- how resolved packages are reconciled into an SBOM (§6);
- what verification of the attestations must establish, and how a consumer corroborates the resulting SBOM (§7).

It does not define attestation signing or policy formats; it states what a policy check must establish and relies on existing mechanisms to perform it. It does not define an SBOM format; SBOMit output is expressed in existing formats such as SPDX and CycloneDX.

### 1.3 Goals

- **Accuracy.** An SBOM lists what the build used, as observed, rather than only what the software declares.
- **Traceability.** Every entry derived from an attestation can be traced to the observation and the signed step that produced it.
- **Compatibility.** Attestations use existing in-toto predicates, and SBOMs use existing formats. Existing SBOM generators can adopt SBOMit without changing their output format.
- **Independence.** A conformant implementation can be built from this document alone. The reference implementations, [witness](https://github.com/in-toto/witness) for attestations and [sbomit](https://github.com/sbomit/sbomit) for resolution, are not required.

### 1.4 Non-goals

- Judging whether a component, a build step, or a practice is secure, maintained, or appropriately licensed.
- Establishing the correct name or root of trust for the software being installed.
- Describing the contents of components the build did not itself open, such as the packages inside a base container image the build only references.

### 1.5 History

- July 2023: version 0.1.0 drafted.

## 2 Terminology

- **Software supply chain:** the sequence of steps taken to create a software product, from committing source to installing the product on a client's system.
- **Step:** a single action in the supply chain, such as a build, performed by a functionary.
- **Project owner:** the party that defines the supply chain: its steps, the functionaries trusted for each, and which steps inform the SBOM (§3.1).
- **Functionary:** the party, human or automated, that performs a step and signs the attestation that records it.
- **Client:** a user or automated tool that consumes the software and its SBOM.
- **Policy:** a signed statement by the project owner that a verifier checks attestations against, such as an in-toto layout or a witness policy (§7.1).
- **Attestation:** a signed in-toto Statement ([ITE-6](https://github.com/in-toto/attestation)) recording what was observed during a step.
- **Artifact:** a file recorded in an attestation, with its path and digests.
- **Observation:** a single piece of attested evidence about a package: an artifact's path, or a network request.
- **Package identity:** an ecosystem, name, and version, expressed as a [package URL](https://github.com/package-url/purl-spec) (PURL).
- **Acceptance rule:** a rule, set per package manager, naming which kinds of observation may establish that a package is in the SBOM (§5.4).
- **Base SBOM:** the SBOM that attestations are reconciled into: one produced by conventional means, such as scanning, or an empty one.
- **Reconciliation:** applying the packages resolved from attestations to a base SBOM (§6).
- **Corroboration:** checking that an SBOM's attestation-derived claims follow from the attestations it cites (§7.3).

## 3 Overview

### 3.1 Parties

There are three parties, each identified by the key it signs with.

1. **Project owner.** Defines the supply chain in a policy: the steps, the functionaries trusted for each, and the evidence each must supply. The project owner also designates which steps inform the SBOM, typically those that fetch and build dependencies. The policy key is the root of trust.
2. **Functionaries.** Perform steps and sign attestations recording them. SBOM generation MAY itself be a step, in which case the functionary performing it signs the resulting SBOM.
3. **Clients.** Consume the software and its SBOM. A client who obtains the attestations can verify them (§7.1) and corroborate the SBOM against them (§7.3); one who does not obtains the guarantees of any signed SBOM.

### 3.2 Workflow

1. **Attest.** Each designated step runs under a tool that observes it and records the files its processes opened, the network requests they made, and its inputs and outputs. The functionary signs the record (§4).
2. **Authenticate.** The attestations are verified against the project owner's policy (§7.1). This step is OPTIONAL, but without it the SBOM MUST NOT be presented as verified (§7.2).
3. **Resolve.** The attestations are resolved into packages and files: artifacts that describe the build machine are discarded, the rest are grouped into packages by path layout and registry URL, and the remainder is left as files (§5).
4. **Reconcile.** Acceptance rules decide which resolved packages may be listed, and those packages are reconciled into a base SBOM (§6). With an empty base SBOM, the result is an SBOM derived from attestations alone.
5. **Corroborate.** A client holding the SBOM and the attestations it cites checks that its attestation-derived claims follow from them (§7.3).

```
 base SBOM ─────────────────────────────────────────┐
                                                     ▼
 step ─▶ attestation ─▶ authenticate ─▶ resolve ─▶ reconcile ─▶ SBOM ─▶ corroborate
          (§4)            (§7.1)         (§5)        (§6)                 (§7.3)
```

### 3.3 Components

Implementers provide one or more of the following. A single tool may provide several, and SBOMit places no requirement on how they are divided.

- **Attestation producer:** observes a step and emits an attestation meeting §4, such as witness.
- **Policy engine:** verifies attestations against a policy (§7.1), such as `witness verify`.
- **Resolver:** turns attestations into packages and files, meeting §5, such as sbomit's `resolve` package.
- **SBOM generator:** produces the base SBOM and reconciles resolved packages into it, meeting §6, such as a scanner extended to read attestations.
- **Corroborator:** checks an SBOM against its attestations, meeting §7.3.

## 4 Attestations

### 4.1 Scope of a step

The scope of a step is defined by the data its corresponding attestation contains. SBOMit assumes that this attestation is the complete list of in scope activities and does take any additional measures to expand or reduce the scope of said step. An attestation generator MUST NOT lose activity silently for any process or workflow it sets out to observe.

Additionally, SBOMit treats each qualifying evidence equivalently, meaning that it cannot differentiate between build tools or dependencies when the presence of both are recorded in the same attestation. Which activity gets included in the scope for a complete SBOM is decided by the project owner's policy (7.1), and not something that is inferred from an input attestation.

Consider the following example:

A CI job installs test tools, runs tests, and then proceeds with with installing dependencies and building a release:

```bash
pip install pytest==9.2.0
pytest
pip install requests>=2.34.2
make release
```

The scope of what appears in the SBOM depends on what steps were observed when generating the attestation:

| Attested step | In scope | Packages resolved |
|---|---|---|
| The whole job | All four commands | `pytest`, `requests`, and their dependencies |
| `pip install` and `make release` | Installing dependencies and building the release | `requests` and its dependencies |

The choice between these is made by the project's policy. In the first, SBOMit treats both `pytest` and `requests` as a dependency and does not make any distinction between them.

### 4.2 Evidence Categories

An attestation covers a step with the following categories of evidence:

1. **Materials:** the files present in the working directory before the step runs. Per file: path and a secure, collision-resistant digest of its contents.
2. **Products:** the files present after the step runs. Per file: path and a secure digest.
3. **Process execution:** the processes started during the step. Per process: binary path, arguments, exit status.
4. **Files opened:** the files opened by processes started during the step, distinct from its materials and products. Per file: path and a secure digest. Where the producer cannot compute a digest, the path MUST still be recorded.
5. **Network access:** the outbound connections made during the step. Per connection: destination host, port, and protocol. Where requests can be recovered (e.g., through TLS-terminating interception), each request's URL, the client's User-Agent, and a digest of the response body.

Of these, files opened is mandatory since it is the basis of package identity (§5.3). Network access is typically used as evidence a package's source, however for some package managers it also serves as the basis for identifying a package's version (§5.4).

A producer MUST record all activity for the categories it collects for all the processes it observes, and it MUST NOT emit at attestation that omits any activity. In case of a failure to record a given activity for instance due to an unresolvable exception, the producer should fail instead.

### 4.3 Recognized predicate types

A category may be satisfied by any predicate that carries its required fields; categories are not tied to one predicate schema, and a single observation may appear in more than one attestation. So that a resolver can locate the evidence, the following `predicateType`s are recognized. This list may be extended.

| `predicateType`                                              | Materials | Products | Process execution | Files opened | Network access |
| ------------------------------------------------------------ | :-------: | :------: | :---------------: | :----------: | :------------: |
| `https://witness.dev/attestations/material/v0.1`             |     X     |          |                   |              |                |
| `https://witness.dev/attestations/product/v0.1`              |           |    X     |                   |              |                |
| `https://witness.dev/attestations/command-run/v0.1`          |           |          |         X         |     X\*      |                |
| `https://witness.dev/attestations/network-trace/v0.1`        |           |          |                   |              |       X        |
| `https://in-toto.io/attestation/runtime-trace/v0.1`          |     X     |          |         X         |      X       |       X        |
| `https://witness.testifysec.com/attestation-collection/v0.1` |   X\*\*    |   X\*\*   |       X\*\*        |     X\*\*     |      X\*\*      |

\*: only through the optional `processes[].openedfiles` field.

\*\*: a container predicate whose `predicate.attestations[]` holds sub-attestations, each with its own type. A resolver MUST recurse into it.

An attestation MUST be signed by the functionary that performed the step, either directly or as part of a signed collection, and SHOULD be wrapped in a [DSSE](https://github.com/secure-systems-lab/dsse) envelope. A resolver MUST accept both a DSSE envelope and a bare in-toto Statement.

### 4.4 Containerized and delegated builds

A build that generates a container image or is built through builder daemons need a redefined scope. A producer normally observes a build command at the process tree that this command starts, however in the case of `docker build ...`, this would only cover the client process, missing all packages installed by `RUN` instructions that are run in separate build containers.

When generating an SBOM for the resulting container image, the producer must expand the scope of by observing these build containers and background builder daemons while recording the same categories of evidence (4.2). This attestation is resolved in the same way (5).

### 4.5 Example

The following [witness](https://witness.dev/) invocation produces an attestation that meets §4.2 for a Go build:

```bash
witness run \
  --step build-binary \
  --experimental \
  -a network-trace \                          # record network access
  --trace \                                   # record files opened
  --attestor-command-run-trace-backend=ebpf \
  --signer-file-key-path ./testkey.pem \      # the functionary's signing key
  -o build-binary.intoto.json \
  -- go build -o bin/example ./cmd/example    # the observed command: what it does is the step's scope
```

See the [witness documentation](https://github.com/in-toto/go-witness/) for details.

## 5 Artifact Resolution

### 5.1 Overview

Attestations record paths with digests and network requests; an SBOM is expressed in packages and files. Resolution bridges the two in three stages, in order:

1. **Exclusion.** Artifacts whose paths show them to be properties of the build machine rather than of the software are discarded (§5.2).
2. **Package resolution.** Artifacts and requests that establish a package identity are grouped into packages, and the files belonging to each package are attributed to it (§5.3).
3. **Remainder.** Artifacts that survive both stages are reported as files (§5.5).

A resolver reports what the attestation shows and makes no decision about what an SBOM lists; that is left to acceptance (§5.4) and reconciliation (§6).

### 5.2 Excluded paths

An artifact is excluded when its path shows it to be a property of the environment in which the build ran. Such artifacts are not components of the software. Five categories are excluded:

| Category | Rationale | Representative paths |
|---|---|---|
| Operating system and machine state | Describes the host, not the software. Includes kernel pseudo-filesystems, system libraries and headers, system binaries, trust stores, and machine configuration. | `/proc/`, `/sys/`, `/dev/`, `/run/`, `/usr/include/`, `/usr/lib/`, `/usr/share/`, `/usr/bin/`, `/lib/`, `/lib64/`, `/etc/ssl/`, `/etc/hosts`, `/etc/resolv.conf`, `/etc/ld.so.cache`, `/etc/localtime` |
| Language toolchain installations | The compiler, its standard library, and build tools are attributes of the step, not dependencies the build resolved. Defined by what the directory contains rather than where it lives, since toolchain managers install to many locations. | `/usr/local/go/`, `.rustup/toolchains/`, `.local/share/mise/installs/`, `/opt/maven/` |
| Build-tool scratch and isolation directories | Intermediate state created and consumed by the build tool, including compiler caches, link scratch space, compiled output trees, and isolated build environments. | `/tmp/go-build`, `/tmp/cgo-`, `/tmp/pip-unpack-`, `/tmp/build-env-`, `target/debug/`, `target/release/`, `.fingerprint/` |
| Version control, editor, and operating system metadata | Incidental to the working tree; carries no component information. | `.git/`, `.svn/`, `.hg/`, `.idea/`, `.vscode/`, `.DS_Store`, `Thumbs.db`, `.gitconfig`, `.docker/`, `.swp`, `.swo`, `.log`, `.tmp` |
| Caches that do not carry package content | Derived or transient state stored beside package caches: compiled bytecode, download scratch, telemetry, and checksum-database caches, which record that a module was verified rather than what it contains. | `__pycache__/`, `.pyc`, `.pyo`, `.cache/`, `.npm/`, `node_modules/.cache/`, `.config/go/telemetry/`, `pkg/mod/cache/download/sumdb/` |

### 5.3 Resolved packages

A package requires a complete identity: an ecosystem, a name, and a version, sufficient to form a PURL. The PURL is what allows a package derived from an attestation to be recognized as the same package in a base SBOM (§6.1), and it is the identity under which a resolver merges observations: a result has one package per PURL.

**Path evidence.** Package managers install into path layouts. Some layouts encode both name and version; others encode only the name, with the version kept elsewhere (often in a lockfile whose *content* the attestation does not record). Only the first kind yields a package from path evidence. A resolver SHOULD recognize at least the following layouts. Layouts may appear under any prefix, including a container's root as seen from the host.

| Ecosystem | Path layout | Name | Version |
|---|---|---|---|
| PyPI | `site-packages/` or `dist-packages/` containing `<name>-<version>.dist-info` or `<name>-<version>.egg-info` | normalized per PEP 503 | from the metadata directory |
| Conda | `<pkgs dir>/<name>-<version>-<build>/info/`, or `conda-meta/<name>-<version>-<build>.json` | package name | from the directory or record name |
| Go | `pkg/mod/<module>@<version>/`, or `pkg/mod/cache/download/<module>/@v/<version>.{mod,zip,info,ziphash}` | module path, with proxy case-escaping decoded | from the path |
| Cargo | `registry/cache/<name>-<version>.crate`, or `registry/src/.../<name>-<version>/` | crate name, lowercased | from the directory or archive name |
| npm (pnpm) | `node_modules/.pnpm/<name>@<version>/node_modules/<name>/` | package name, scope preserved | from the pnpm store segment |
| npm (Yarn Berry) | `.yarn/cache/<name>-npm-<version>-<hash>-<hash>.zip` | package name; the scope is recovered only from a `node_modules/@<scope>/<name>/` path | from the archive name |
| Maven | `.m2/repository/<group as path>/<artifact>/<version>/` | group and artifact identifiers | from the version directory |
| Maven (Gradle) | `modules-2/files-2.1/<group>/<artifact>/<version>/<sha1>/<file>` | group and artifact identifiers | from the version directory |

Layouts that encode only a name, such as npm's flat `node_modules/<name>/` and Go's `vendor/`, do not yield a package from path evidence.

**Network evidence.** Where an attestation records requests, each connection is attributed to the ecosystem that owns its destination host, and each request is matched against that registry's URL layout. The package manager that made a request is identified from its User-Agent, since several package managers share one registry.

| Ecosystem | Registry hosts | URL layout |
|---|---|---|
| Go | `proxy.golang.org`, and the storage backend it redirects to, for which the canonical proxy URL is recovered from the request's referrer | `/<module>/@v/<version>.{zip,mod,info}` |
| PyPI | `pypi.org`, `files.pythonhosted.org`, `pypi.python.org` | wheel and sdist filenames; `/pypi/<name>/<version>/json` |
| Conda | `conda.anaconda.org`, `conda-forge.org` | `/<channel>/<subdir>/<name>-<version>-<build>.{conda,tar.bz2}` |
| npm | `registry.npmjs.org`, `registry.yarnpkg.com`, `npm.pkg.github.com` | `/<name>/-/<name>-<version>.tgz`; `/<name>/<version>` |
| Cargo | `crates.io`, `static.crates.io`, `index.crates.io` | `/crates/<name>/<name>-<version>.crate`; `/api/v1/crates/<name>/<version>/download` |
| Maven | `repo.maven.apache.org`, `repo1.maven.org`, `plugins.gradle.org`, and other Maven repositories | `/<group as path>/<artifact>/<version>/<artifact>-<version>.<ext>` |

Path and network evidence are complementary, and a package observed by both is resolved as a single package with the PURL as the key.

**Observations.** For each package, a resolver MUST report every observation it rests on:

- Source: an attested path, or a network request,
- Package manager whose path layout or User-Agent it is, where known,
- Location: the path as recorded, or the request URL,
- the digests recorded for the location.

### 5.4 Acceptance rules

An acceptance rule defines, per package manager, which kinds of observations are enough evidence to list a package in the SBOM. A package is listed only if at least one of its observations is accepted. In compliance with (5.3), any additional observation is still retained as provenance.

These rules are needed because not every observations about a package unambigiously identifies the name and version that was used. Consider the case of npm where the install path of `node_modules/<name>/` does not contain a version which must then be derived from the network observation. However, universally allowing network observations to build package nodes is also unideal. Go, for instance, downloads multiple candidate versions of the same module.

The RECOMMENDED default acceptance rule is:

- **Path evidence** is accepted for every package manager.
- **Network evidence** is accepted only for package managers whose install paths do not record a version, and only where the request is for the package artifact itself, not its metadata.

Acceptance rules SHOULD be configurable.

### 5.5 Unresolved files

Artifacts that are neither excluded nor resolved into a package are reported as files. This is the expected outcome for most of a typical build: the project's own source, tests, documentation, and generated assets are components of the software, are correctly described at file granularity, and have no package identity.

## 6 Reconciliation with a Base SBOM

Evidence derived from attestations can be optionally supplemented with a "base SBOM" which supplies information that an attestation cannot such as depedency structures, suppliers, licenses, and packages not observed during a build. These base SBOMs are typically generated using Software Composition Analysis (SCA) techniques.

The resulting SBOM post reconciliation MUST clearly mark which packages were corroborated by an attestation. Each entry is either _attestation derived_, meaning that it was added or matched through an observation, or _base only_, meaning that it only carries the guarantees of the base SBOM only. The SBOM generator and the project owner can make further decisions on how to represent this distinction. For instance, a project owner can decide to prune packages from the base SBOM that is not corroborated by an attestation.

### 6.1 Matching and outcomes

A resolved package matches an entry in the base SBOM when their ecosystem, name, and version are equal. Names MUST be compared in the ecosystem's normalized form (e.g., PEP 503 for PyPI, so `PyYAML` matches `pyyaml`); otherwise the same package is listed twice.

The table below gives the outcome for each package an attestation resolves. `pkg:<type>/<name>@<version>` is the package's PURL, and `<v1>` and `<v2>` are two different versions of the same package.

| Base SBOM | Attestation | Outcome |
|---|---|---|
| `pkg:<type>/<name>@<v1>` | `pkg:<type>/<name>@<v1>` | The observation is recorded on every matching entry in the base SBOM. |
| No entry for the package | `pkg:<type>/<name>@<v1>` | If the package is accepted (§5.4), an entry is added and the observation is recorded on it. Otherwise, nothing is added. |
| `pkg:<type>/<name>@<v1>` | `pkg:<type>/<name>@<v2>` | The versions do not match, so `<v2>` is handled as in the previous row. The entry for `<v1>` is not corroborated by this observation. |

While only packages accepted under (5.4) are added, if observations are made for a package that has a matching entry in the base SBOM, these observations MAY still be recorded.

A package found by several attestations is added only once.

A generator that removes uncorroborated entries SHOULD do so only for ecosystems the resolver covers and only for entries whose name and version are both known, since an attestation cannot corroborate anything else.

### 6.2 Representation

An SBOM generator SHOULD record the evidence in the resulting SBOM as follows:

For each attestations used:
- It SHOULD be identified by its digest.
- The SBOM SHOULD state whether it was authenticated (7.1)

For each attestation derived entry:
- The entry MUST be distinguishable from base only entries. This can be done using _AttestedBy_ relationship edges between an entry and an attestation.
- This relationship SHOULD carry the observations listed in (5.3).
- This relationship SHOULD cite the source attestation that carried this observation.

## 7 Verification

Two checks apply, at different times. Authentication (§7.1) establishes that the attestations are genuine before they are used. Corroboration (§7.3) establishes that an SBOM's claims follow from the attestations it cites.

### 7.1 Authenticating attestations

The attestations SBOMit consumes are ITE-6 Statements, often bundled in a collection, rather than classic in-toto link metadata. ITE-6 defines the envelope and Statement but leaves policy evaluation to the verifier. This specification therefore does not prescribe a policy format. It requires that, for an SBOM's attestation-derived entries to be presented as verified, verification of each cited attestation establishes:

1. **Authenticity.** The attestation's envelope is signed by a functionary the policy trusts for its step.
2. **Designation.** The step is one the policy designates as informing the SBOM.
3. **Completeness.** The step carries the evidence the policy requires, at least files opened (§4.2), so that the absence of a package from it is meaningful.
4. **Binding.** The attestation's subjects, directly or through the chain of steps the policy defines, include the software the SBOM describes.

Mechanisms that can establish these include:

- a **witness policy** (`https://witness.testifysec.com/policy/v0.1`), verified with `witness verify`. Its `steps` name each step's `functionaries` (public keys or certificate constraints) and required `attestations` (by type, optionally with Rego policies on their content), and `artifactsFrom` chains one step's materials to another's products. Verification also requires the software's digest to match a subject, which establishes binding;
- an **in-toto layout**, for attestations that use the [link predicate](https://github.com/in-toto/attestation/blob/main/spec/predicates/link.md);
- any other policy engine that verifies DSSE signatures and evaluates ITE-6 predicates.

### 7.2 What an SBOM establishes

An SBOM whose attestations were not authenticated MUST NOT be presented as verified. It carries the guarantees of its base SBOM and of any signature on the SBOM itself, with the addition that each attestation-derived entry can later be checked against the attestation it cites. Where SBOM generation is a designated step, the SBOM is signed by the functionary performing it, and a client can confirm that it was produced by a party the project owner trusts.

### 7.3 Corroborating an SBOM

A client holding an SBOM and the attestations it cites corroborates it as follows:

1. Check that each cited attestation's digest matches the one the SBOM records.
2. Optionally, authenticate the attestations (§7.1).
3. Resolve the attestations (§5) with the resolver and version the SBOM records, and check that each recorded observation appears in the attestation it is attributed to, and that each attestation-derived entry follows from its observations under §5.4 and §6.

Each entry is then:

- **corroborated:** its attestation-derived claims follow from the attestations;
- **base-only:** it makes no attestation-derived claim, and SBOMit says nothing about it;
- **contradicted:** it claims an observation the attestations do not contain, or a package or version they do not resolve to. A contradicted entry indicates a faulty or compromised generator, or a later edit to an attested entry.

Corroboration requires resolution to be deterministic for a given resolver version, since a resolver that recognizes more layouts may resolve more packages from the same attestation. A client MUST NOT treat an entry as contradicted on the strength of a resolver version other than the recorded one; packages that another version additionally resolves are informational.

### 7.4 Threat model

SBOMit aims to degrade gracefully: where an attacker gains capabilities, it limits the damage or makes the compromise traceable. It provides two kinds of protection:

- **Traceability:** a party holding the attestations can later determine which step and which functionary produced a given entry. Because attestations are signed, a functionary cannot deny evidence it signed.
- **Prevention:** an attack fails to have an effect because authentication (§7.1) or corroboration (§7.3) rejects it.

These protections rest on the following assumptions about each step:

- The kernel and the attestation producer are trustworthy. An attacker who controls either can alter or omit evidence before it is signed.
- The observed processes do not deliberately evade observation. SBOMit targets conventional builds, not adversarial workloads.
- Inputs reach the build through interfaces the producer observes, such as file opens and network connections. Inputs that bypass them, such as shared memory or RDMA traffic, are out of scope (§4.1).

SBOMit observes a step and does not police it: detecting or blocking unexpected processes or network activity is out of scope.

| Attacker capability | Impact |
|---|---|
| Compromises a functionary's key, or tampers with a step | Can forge evidence for that step. Policy verification prevents evidence outside what the policy allows for the step; traceability in all cases. |
| Acts out of a step's scope (§4.1) | The activity is not recorded, so the SBOM is incomplete. Prevented only to the extent the policy requires the relevant activity to be in scope (§7.1). |
| Interferes with the network during a step | Can cause downloads that are recorded as network evidence. Limited by acceptance rules (§5.4), which by default do not let network evidence alone establish a package. |
| Becomes a man-in-the-middle between steps | Without further capabilities, no impact: attestations are signed. |
| Compromises SBOM generation, or its signing key | Can list packages no attestation supports, or omit ones it does. Detected by corroboration (§7.3) for attestation-derived entries; base-only entries are unprotected, as in any SBOM. |
| Edits the SBOM after generation | Edits to attestation-derived entries are detected by corroboration. Edits to base-only entries are not. |
| Compromises the project owner's policy key | Can authorize arbitrary functionaries. Traceability only: later analysis can show the cause, but clients will trust a new policy that replaces the functionaries' keys. |

Orthogonal systems address what SBOMit does not: frameworks such as SLSA attest to the quality of steps, and systems such as Sigstore establish the root of trust for the software's name.

## 8 Known Gaps and Roadmap

- **Build tooling.** A package used only to build the software (a build backend, a code generator) is resolved like any other dependency. Attestations do not yet distinguish build-time from runtime use.
- **Network over-reporting.** Network evidence includes downloads that were never installed. Acceptance rules (§5.4) limit the effect but cannot remove it for package managers whose path layouts record no version.
- **Layouts without versions.** Vendored dependencies (Go `vendor/`, `cargo vendor`), Cargo git checkouts, and flat `node_modules/` trees yield no package from path evidence. A scanner that reads lockfiles performs better here.
- **Content-addressed stores.** Files read from a content-addressed store (e.g., pnpm's `store/v10/files/`) cannot be attributed to a package and are reported as unresolved files.
- **Files written during a step.** Producers that hash a file when it is opened record the digest of its content at that time, which is empty for files the step creates.
- **Binding to the subject.** Where the software is not a file, such as a container image, nothing yet ties the attestation to it (§4.4, §7.1).
- **Format loss.** SBOM formats differ in whether they can express a package-to-attestation relationship and its observations (§6.2).
- **Untested ecosystems.** System package managers (dpkg, rpm, apk), RubyGems, Composer, and NuGet have no layouts defined in §5.3.
