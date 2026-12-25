# Speccify desktop component beta

This branch is a test channel for the shared web client. The packages are components for an installed Speccify desktop host. They are unsuitable for standalone installation.

Hosts select the directory under `beta/` matching their bundled Core revision. Each directory can offer a shared UI and a platform-specific Core. The pinned public key authenticates each manifest. The signed digest identifies its ZIP. A missing manifest means no update is offered.

This beta supports Apple silicon and Windows x64. The Windows components have signed manifests and do not have a Windows publisher signature. This channel is separate from the native desktop and production release channels.
