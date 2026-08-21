# Agent Note: Treat the dsh application as a profile platform peer

Status: implemented

English | [中文](2026-08-18-profile-dsh-platform-peer.zh.md)

## Problem

A dsh profile installs out-of-tree plugin packages, while the running `dsh` application and its built-in package closure stay in the application installation outside the profile's pnpm graph. A plugin can still require `@deepseek-ai/dsh` as a peer so a standalone npm installation acquires one complete host, but pnpm reports that peer as missing when the same package is installed into a profile. Installing the peer in the profile would create a second host, and the warning incorrectly tells users to do exactly that.

## Decision

The [profile and bundle architecture](../architecture/2026-08-05-profile-plugin-bundles.md) treats `@deepseek-ai/dsh` as an external platform peer of every profile workspace. New profiles list it under `peerDependencyRules.ignoreMissing` in the app-boot template. Before forwarding an operation to pnpm, `dsh plugin` parses an existing workspace, validates the rule fields, merges the host package with any existing ignored peers, and asks pnpm's project config writer to persist the merged object. Pnpm's YAML document update preserves profile-owned comments and unrelated settings.

This rule treats only the absence of the application package as intentional. Out-of-tree packages retain their required `@deepseek-ai/dsh` peer declaration, so standalone npm installation still selects a complete compatible host instead of a partial set of internal dsh packages.

## Verification

The built CLI E2E installs a packed bundle whose packed runtime dependency requires the dsh peer. It starts from an older profile workspace with another ignored peer and a comment, then verifies that installation emits no missing-host peer warning and that migration preserves both existing entries. The app-boot profile test pins the rule in newly generated workspaces.

## Alternatives considered

**Make the dsh peer optional in every plugin.** Rejected because npm would stop installing the complete host for standalone entry points and would stop enforcing their declared host range.

**Install `@deepseek-ai/dsh` into each profile.** Rejected because the profile would own a second application and could resolve internal packages from a version different from the process that mounted it.

**Declare pnpm peer rules in the plugin package.** Rejected because pnpm reads `peerDependencyRules` from the workspace root; dependency manifests cannot configure their installer's workspace.

**Suppress pnpm warnings for the plugin command.** Rejected because reporter-level suppression would also hide unrelated missing and incompatible peers.

## Consequences

An existing profile gains one idempotent workspace configuration update on its next plugin command; a configuration write failure stops the requested operation. Pnpm no longer recommends installing another dsh application into a profile, while warnings for every other peer remain visible. Because the host lives outside pnpm's graph, pnpm cannot compare its version with a plugin's declared range during profile installation; runtime compatibility remains the responsibility of the application and plugin.
