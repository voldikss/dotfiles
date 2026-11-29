---
name: china-package-mirrors
description: Prefer reliable mainland China package mirrors when installing dependencies for project builds, while respecting project configuration and package integrity.
---

# Mainland China Package Mirrors

When a project build requires installing or resolving dependencies, prefer a reputable and currently usable package mirror hosted in mainland China to improve download speed and reliability.

## Guidance

- Identify the project's package manager and follow its existing lockfile, configuration, and documented workflow. Do not change package managers or regenerate lockfiles just to use a mirror.
- Check for a project-defined registry or mirror first. Respect explicit project or user choices, including a registry that is not in mainland China.
- When no registry is specified, use a well-known mainland China mirror supported by that package manager. Prefer a per-command option or project-local setting over changing global user configuration.
- Keep package integrity checks, lockfile enforcement, TLS verification, and normal version constraints enabled. Do not weaken security checks to make a mirror work.
- If the selected mirror is unavailable, incomplete, incompatible with the package manager, or causes resolution errors, report the issue and retry with the configured/default upstream source when practical. Do not silently switch sources if doing so changes dependency resolution or violates project policy.
- Apply the same preference to the relevant ecosystem's dependency source when builds involve multiple package managers. Do not assume one mirror URL or configuration syntax works across ecosystems.
- Do not add mirror configuration to the project's committed files unless the task asks for a persistent project-level change.

For commands that install dependencies as part of a build, apply these rules to the install step while preserving the project's normal build command and options.
