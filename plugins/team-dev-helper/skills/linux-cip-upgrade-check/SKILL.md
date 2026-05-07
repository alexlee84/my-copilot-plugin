---
name: linux-cip-upgrade-check
description: 'Analyze the impact of incoming shared Linux CIP kernel updates on a device-private branch. Use for shared branch upgrades, per-device defconfig review, DTS-aware module impact analysis, and regression test planning. Ask for the device DTS file before checking. Ignore pipeline, GitVersion, and merge impact.'
argument-hint: 'shared branch, target device branch, device DTS path, optional defconfig path'
user-invocable: true
---

# Linux CIP Upgrade Check

Use this skill when the shared kernel branch has been upgraded from upstream or CIP and you need to assess its device impact on a device-specific private branch.

This skill is intended for recurring per-device upgrade analysis in this repository, where:
- `shared` absorbs upstream or CIP updates first.
- Device branches carry private board support, drivers, DTS files, and config choices.
- Device defconfig names are usually derived from the branch name as `{branch_name}_defconfig`.
- Pipeline behavior, GitVersion-related changes, and merge impact are out of scope.

## What This Skill Produces

This skill helps produce a reusable upgrade-impact conclusion with:
- impacted module areas ordered by risk
- device-specific regression test recommendations

## Inputs

Provide these inputs when available:
- source branch, usually `shared`
- target device branch
- device DTS path, provided by the user before the analysis starts
- device defconfig path, defaulting to `arch/arm/configs/{target-branch}_defconfig` when that convention is used
- optional known private driver or board-support paths

## Core Principle

Estimate device impact from the intersection of three sets:
1. incoming changes from `merge-base(source, target)..source`
2. symbols enabled in the device defconfig
3. peripherals and buses actually instantiated in the device DTS

Ignore pipeline behavior, GitVersion-related file changes, and merge-specific effects when forming the impact conclusion.

## Procedure

1. Ask the user for the device DTS file path before running checks.
   - Do not silently infer the DTS path when the user has not provided it.
   - Use the provided DTS path as the board hardware anchor for the rest of the analysis.

2. Determine incoming scope.
   - Compute the merge base between source and target branches.
   - Review incoming files from merge base to source.
   - Prefer summaries scoped to kernel areas that matter to the device, such as `arch`, `drivers`, `net`, `block`, `fs`, `kernel/time`, and `kernel/trace`.

3. Build the enabled-feature map from the defconfig.
   - If the defconfig path is not provided, first try `arch/arm/configs/{target-branch}_defconfig`.
   - Extract enabled symbols for networking, storage, buses, serial, watchdog, FPGA, tracing, and private drivers.
   - Mark disabled symbols as low priority unless there is evidence of config drift.

4. Build the hardware map from DTS.
   - Identify instantiated MACs, PHY or switch chips, MMC or SDHCI hosts, SPI or QSPI NOR, I2C devices, RTCs, UIO devices, FPGA bridges, and board-private nodes.
   - Treat DTS nodes without matching enabled config as a drift check rather than a main regression target.

5. Intersect incoming changes with enabled features.
   - Prioritize changed files that directly match enabled drivers, SoC glue, or shared subsystem paths used by the device.
   - Separate direct device-driver changes from shared subsystem changes.

6. Focus on runtime-relevant risk.
   - Runtime coverage must explicitly cover probe success, DMA or IRQ behavior, timing changes, bridge or netfilter behavior, storage I/O, USB behavior when enabled, and private device flows.

7. Produce the final conclusion using the report structure in [report-template.md](./references/report-template.md).

## Prioritization Guidance

Use this order unless the device specifics suggest otherwise:
1. network data path and board networking customizations
2. boot-critical storage and flash paths
3. SoC platform glue and bus drivers
4. RT, timer, tracing, or scheduler-sensitive paths
5. control and management peripherals such as I2C, RTC, serial, and watchdog
6. private UIO, FPGA, security, or board-service devices

Elevate any area that satisfies one or more of these conditions:
- touched by incoming `shared` changes
- enabled in defconfig
- instantiated in DTS
- required for boot, networking, storage, upgrade, or field diagnostics

## Expected Output

The final answer should:
- explain the workflow assumption that `shared` is upstream-integrated before device-specific upgrade analysis
- identify impacted module groups, not just raw files
- explain why each group is impacted
- provide a prioritized regression test list
- explicitly state that pipeline, GitVersion, and merge impact were excluded from the analysis

Keep the conclusion concise, but concrete.

## Suggested Command Patterns

Use small, targeted checks instead of broad exploration:
- `git merge-base <target> <source>`
- `git diff --name-only <base>..<source>`
- `git diff --dirstat=files,0 <base>..<source>`
- grep the defconfig for enabled symbols relevant to networking, storage, buses, and private drivers
- grep DTS for instantiated peripherals and aliases
- exclude `GitVersion.yml` and similar versioning-only files from the impact summary

## Repo-Specific Reminder

In this repository, the most important upgrade risks are usually not syntax errors. They are runtime behavior changes in shared subsystems and device-facing drivers that remain build-clean.