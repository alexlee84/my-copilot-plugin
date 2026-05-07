# Linux CIP Upgrade Check Report

Use this structure when writing the conclusion.

## Scope

- Source branch:
- Target device branch:
- Device DTS, provided by user before analysis:
- Device defconfig:
- Defconfig naming rule, if used: `{branch_name}_defconfig`
- Workflow assumption: `shared` is updated from upstream or CIP first, then assessed for device-specific upgrade impact.
- Exclusions: pipeline behavior, GitVersion-related changes, and merge impact are not part of this analysis.

## Impacted Module Areas

List the impacted areas in descending risk.

For each area, write:
- area name
- why it is impacted
- whether the risk comes from direct driver changes or shared subsystem changes

Recommended area buckets:
- networking
- storage and flash
- SoC glue and platform drivers
- serial, I2C, RTC, watchdog, and management peripherals
- USB, when enabled on the device
- RT, timers, tracing, and scheduler-sensitive paths
- private board-specific drivers or services

## Device-Specific Notes

List any device-specific observations that affect test depth, for example:
- DTS nodes present but the related config is disabled
- features enabled by default through subsystem Kconfig rather than explicit defconfig lines
- private board devices that should be tested as runtime features rather than generic subsystem coverage

## Test Recommendations

Provide a prioritized list.

Recommended structure:
1. boot smoke test
2. networking regression
3. storage and flash regression
4. peripheral regression
5. USB regression when enabled
6. RT or timing regression
7. private feature regression

For each test area, say what should be validated on the device.

## Final Summary

Close with a short statement that separates:
- what still needs on-device regression
- which areas are highest priority for this specific device
- and that pipeline, GitVersion, and merge effects were intentionally excluded