---
name: dictionary-interface-bootstrap
description: Use when a user explicitly asks to bootstrap an AMPCS/XML mission dictionary-interface implementation from XML exemplars; inspect the target directory first, use DemoSat as the reference adaptation, and stop for contract-mapping decisions.
---

# Dictionary Interface Bootstrap

This skill will build a first draft of a mission's
`[mission]_dictionary_interface` adapter from AMPCS/XML source material.

The standard adaptation example is `demosat_dictionary_interface`. The skill
will use its package structure, wrapper conventions, shared-contract usage,
fixtures, and tests as an exemplar, while asking for project-specific
information before generating anything. That project information is needed to
tell the mission's concepts apart from DemoSat-specific behavior, choose the
right XML parsers and versions, and map source elements to TTS contracts
without silently guessing.

The skill will need:

- a target directory where the repository will be built;
- the target project's full name and abbreviation;
- a target git remote, or a configured remote name;
- the dictionary parser families the user wants;
- an AMPCS/XML exemplar for every requested parser;
- the preferred source version when multiple versions exist; and
- confirmation of proposed contract fields and XPath mappings.

It changes the target working tree, but never commits, pushes, or opens a
pull request.

## Target directory first

Begin by asking:

> Which existing directory should this skill build the repository in?

If the directory does not exist, tell the user and ask:

> The directory does not exist. Would you like me to create it and continue?

Create the directory only after the user explicitly confirms. If the user
declines, ask for another target directory. Do not assume the current working
directory is the target.

Inspect the supplied directory before asking dictionary questions:

1. Determine whether it is empty, an existing repository, or another project.
2. Inspect its git remotes and current package/layout.
3. If it is a repository that appears unrelated to the requested project,
   show the detected remote and contents and ask the user to confirm before
   proceeding.
4. If no remote is configured, ask for either:
   - a remote URL; or
   - a remote name that can be resolved by the configured `gh` CLI.

Make the `gh` requirement explicit: a remote name only works when the
corresponding repository is available through the user's configured GitHub
CLI credentials and host configuration. Default a supplied URL's remote name
to `origin`.

Once the target directory has been inspected, ask for the remaining intake
information in one clear prompt:

Begin that prompt with this standalone statement:

> **Supported format for this skill: AMPCS/XML only. F-Prime/JSON and AIT/YAML
> are not supported yet.**

> The target directory exists and is empty (or summarize its existing
> repository state). Before I inspect source files, please provide:
>
> 1. Mission/project full name and abbreviation, for example
>    `Europa Clipper / EURC`.
> 2. Target git remote: a repository URL, or a configured remote name
>    resolvable through your `gh` CLI. If you provide a URL, I will use
>    `origin`.
> 3. Which AMPCS/XML dictionary parsers to build, such as channels,
>    commands, EVRs, APIDs, or parameters.
>
Do not begin source inspection until the user has selected the parser scope.

## Reference implementation

Use `demosat_dictionary_interface` as a reference implementation, not as a
source of mission-specific behavior. Find it in the workspace first. If it is
not present, locate its repository or ask the user for its path. Study its:

- root dictionary classes and parser modules;
- `SemanticDictionary`/`BaseSemanticDictionary` mappings;
- wrapper and nested-model conventions;
- shared contract usage;
- XML fixtures and contract-focused tests;
- package data, project metadata, and `docs/agents/README.md`.

Preserve the target repository's existing package and test conventions when
they already exist. For an empty target repository, follow the DemoSat
structure with the target mission's names substituted.

## Intake

Ask these questions progressively. Do not ask for decisions that require
source inspection until the source has been inspected.

1. What is the mission/project full name and abbreviation? Use examples such
   as `Europa Clipper / EURC` and `Mars 2020 / M20`.
2. What is the target git remote? If the current repository is the target,
   inspect its configured remote and ask the user to confirm it.
3. Which dictionary parsers does the user want built? Ask explicitly for each
   desired parser, such as channels, commands, EVRs, APIDs, parameters, or
   another named dictionary family. Do not infer the requested scope only from
   files discovered later.
4. Where is the source dictionary? Accept:
   - a deployed TTS-style repository named `[mission]_dict`;
   - a directory containing XML exemplars; or
   - individual XML exemplar files.

The target implementation convention is `[mission]_dictionary_interface`.

### Format gate

AMPCS/XML is the only supported format in this skill.

If the user selects F-Prime/JSON or AIT/YAML, explain that the format is not
supported yet. If XML was also selected, ask whether to continue with XML
only. If no supported format remains, stop without modifying the repository.

## Source discovery

Inspect the target repository and source material before proposing code.

For every explicitly requested parser:

1. Locate its exemplar XML.
2. Identify candidate roots, repeated item elements, identifiers, nested
   collections, and cross-references.
3. Identify all available version directories or versioned dictionary
   packages.
4. If multiple versions exist, ask which version is the best implementation
   target. Tell the user they may say the versions have no appreciable
   difference.
5. If the required exemplar is missing, warn the user and skip that parser.
   Continue with the requested parsers that have exemplars.

Show discovery results before generating code. Include requested parser,
exemplar found or missing, available versions, and any structural differences
that could affect the mapping.

When a path is uncertain, display a bounded, line-numbered XML excerpt. Show
the relevant parent, children, attributes, and sibling structure; do not dump
an unnecessarily large file. Include the candidate XPath beside the excerpt.
Ask the user to select or correct the path in place. If the user does not know,
warn that the draft will continue but remain incomplete until the required
mapping is resolved.

## Contract assessment

Inspect the current `tts_dictionary_interface` contract definitions instead of
copying a stale contract list. Explain the basic idea before asking for
confirmation:

> A contract is the shared, format-independent interface that a dictionary
> object promises to expose. It lets downstream tools consume channels,
> commands, arguments, or events without knowing whether the source was
> AMPCS/XML or another dictionary format. Required fields must be implemented;
> optional fields may be unavailable and resolve to `None`.

Assess every contract that the source evidence supports. Include nested
contracts and models when they are feasible and the agent is confident they
are a good match. Ask the user before inventing a concept or mapping that the
evidence does not support.

Present one confirmation table per proposed contract:

```text
Contract: ChannelContract
Meaning: A telemetry definition that can be identified, named, categorized, and typed.

Field              Candidate XPath             Status
channel_id         @id                         confirmed/inferred/uncertain
channel_name       @name                       confirmed/inferred/uncertain
opscat             @component                  confirmed/inferred/uncertain
type               @type                       confirmed/inferred/uncertain
module             unavailable                 optional / None
measurement_id     unavailable                 optional / None
```

Explain each contract in plain language before asking the user to confirm it.
Allow the user to confirm the whole table, correct individual fields, exclude
the contract, or leave a field unresolved.

Required mappings that remain unresolved must be visible in the generated
draft and its tests. Optional fields absent from the source should use the
normal contract behavior and resolve to `None`.

Classify every mapping in the final handoff as:

- `confirmed`: the user approved the source mapping;
- `inferred`: the agent made a high-confidence mapping from source evidence;
- `unresolved`: implementation needs a user decision or better source data.

## Implementation

After contract confirmation, inspect the target repository's current
implementation.

### Existing repository

Extend compatible dictionary roots, wrappers, and tests. Preserve existing
behavior and public names. Use the target's established package layout.
Generate explicit mappings for contract fields while leaving non-contract
fields to the dictionary engine's normal source traversal behavior.

Choose the implementation style from the source and target:

- use declarative `ITEM_XPATHS`/`ATTR_XPATHS` or the current path mappings when
  the XML structure is stable and direct;
- use explicit properties or nested wrappers when transformations,
  cross-references, variants, or irregular XML require them.

Record that choice in the handoff.

### Empty repository

Create the DemoSat-shaped first draft, replacing mission-specific names:

- package and project metadata;
- parser/root dictionary modules;
- wrapper and nested model modules justified by the exemplars;
- contract-focused tests and representative fixtures;
- package-data declarations for dictionary resources;
- agent documentation pointer and repository metadata.

Generate only the user-selected parsers with available exemplars. Do not copy
unrelated DemoSat mission concepts merely because they exist there.

### Fixtures

Ask before copying source files into the target repository. Prefer small
representative fixtures or sanitized excerpts. Keep large or proprietary
source files at their existing location when repository storage is
inappropriate, and make the test setup explicit about that dependency.

## Demo notebook

Generate a Jupyter demo notebook for the target repository at:

`<target>/notebooks/<mission_id>_dictionary_interface_demo.ipynb`

`<mission_id>` is the lowercase mission abbreviation, such as `m20`.

The notebook should show, for each generated parser:

- loading the root dictionary from a fixture or a user-provided path;
- one lookup by identifier and one iteration over items;
- the contract fields for one representative item;
- an unresolved required field, shown as the `NotImplementedError` it raises;
- an optional field that resolves to `None`.

Use fixtures inside the repository so the notebook runs without the source
dictionary. Do not hard-code absolute paths. If the source is needed, use a
variable the user sets at the top of the notebook.

Execute the notebook after generation and confirm every cell completes
without error. Leave outputs in the notebook so the handoff can show them.

## Verification and handoff

Run the target repository's discoverable tests, formatter, and type checks
after generation. Add contract-focused tests for:

- root dictionary loading and requested parser lookup;
- required and optional contract fields;
- lookup identifiers, iteration, and nested wrappers;
- XML cross-references and transformations when generated;
- unresolved required mappings remaining visibly incomplete;
- non-contract source traversal behavior.

Reuse the DemoSat XML adapter's tests as prior art: root/container tests,
lookup tests, nested model tests, optional-field tests, and contract
compliance tests.

Produce a concise handoff containing:

- project identity and target remote;
- requested parsers and skipped parsers;
- source exemplars and selected versions;
- generated modules, tests, and the demo notebook path;
- confirmed, inferred, and unresolved mappings;
- checks run and their results, including notebook execution;
- next decisions needed from the user.

Leave the target working tree with the draft changes uncommitted. Do not
commit, push, create a branch, or open a pull request.

## Completion criteria

The workflow is complete only when all of the following are true:

- the user explicitly selected the parser scope;
- unsupported formats were handled by the format gate;
- every selected parser was either generated from an exemplar or reported as
  skipped because its exemplar was missing;
- the user received version choices and selected a target version or declared
  versions equivalent;
- each proposed contract was explained and confirmed, excluded, or marked
  unresolved;
- generated code and tests reflect all confirmed mappings;
- unresolved required fields are visible in code, tests, and the handoff;
- the demo notebook exists at the required path and executes without error;
- available checks were run and results were reported;
- no git side effects beyond working-tree edits occurred.
