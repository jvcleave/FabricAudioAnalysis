# FabricAudioAnalysis Beta 2 migration

- December 14, 2026, 14:23 EST
- FabricAudioAnalysis 1c19a9c on codex/fabric-beta-2

## Objective

Build and verify against Fabric aa9be37f while preserving existing scene connections.

## Current milestone

Source qualification passed on macOS 15.8 arm64 and Xcode 26.3.

## Repository state

Local candidate for Fabric 1.0 Beta 2, Satin 77dbff5a. No publication.

## Decisions and constraints

Preserved port ordering, names and types. The signed Editor rejects local
bundles due to different Team IDs. Use a matching source-built Debug host.

## Relevant files

FabricAudioAnalysis/FabricAudioAnalysis/Nodes, project build settings, README and verifier.

## Verification

The workspace build exposed a missing libzstd dependency. Added the pinned
Clang module map and headers to both configurations. The three workspace
packages passed 34 tests. Repeated the core tests and standalone Xcode
builds from extracted source archives against a fresh Beta 2 checkout.
All three plug-ins loaded and registered the expected 11 nodes.

The synthetic verifier passed waveform, onset, settings, Iterator and nested scene checks. Live microphone capture was not exercised.

## Remaining issues

Prebuilt binary distribution is outside this source test.

## Next exact action

Record the local component commit in the workspace source release.
