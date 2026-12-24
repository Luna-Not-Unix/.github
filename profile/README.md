<p align="center"> <img width="200" height="200" alt="LUNA-NOT-UNIX-PHOTO" src="https://github.com/user-attachments/assets/3bc9887d-b018-43d5-ae45-508c9489baaa" /> </p>

<div align="center">
  <img src="https://raw.githubusercontent.com/Luna-Not-Unix/.github/main/profile/assets/luna-banner.svg" alt="Abstract orbital illustration in violet and cyan" width="100%" />
</div>

<h1 align="center">Luna Not Unix</h1>

<p align="center"><strong>Rethinking the operating system, from the kernel boundary to the desktop.</strong></p>

<p align="center">
  <a href="https://github.com/Luna-Not-Unix/lunaos">Explore LunaOS</a> ·
  <a href="https://github.com/Luna-Not-Unix/lunaos/blob/main/docs/ARCHITECTURE_BASELINE.md">Read the architecture</a> ·
  <a href="https://github.com/Luna-Not-Unix/lunaos/issues">Get involved</a>
</p>

<p align="center">
  <a href="https://github.com/Luna-Not-Unix/lunaos"><img alt="Target kernel: seL4" src="https://img.shields.io/badge/target_kernel-seL4-6C63FF?style=flat-square" /></a>
  <a href="https://github.com/Luna-Not-Unix/lunaos"><img alt="First environment: TUI" src="https://img.shields.io/badge/first_environment-TUI--first-4F46A5?style=flat-square" /></a>
  <a href="https://github.com/Luna-Not-Unix/lunaos-desktop"><img alt="Desktop: Qt 6" src="https://img.shields.io/badge/desktop-Qt_6-2D9CDB?style=flat-square&logo=qt&logoColor=white" /></a>
  <a href="https://github.com/Luna-Not-Unix"><img alt="Visitors" src="https://komarev.com/ghpvc/?username=Luna-Not-Unix&style=flat-square&color=6C63FF&label=VISITORS" /></a>
</p>

Luna Not Unix is an independent systems-software organization exploring a **security-first operating system** and the layers around it. LunaOS targets **seL4 as its single hardware-owning kernel**; services and applications are designed around explicit boundaries and least-authority capabilities. The first user environment is TUI-first, with a graphical shell developed separately.

> [!NOTE]
> This is an evolving engineering project—not a finished or production-certified operating system. The repositories include architecture, prototypes, experiments, and validated pieces of functionality.

## Architecture

The target execution path, from platform startup to the user environment:

<p align="center">
  <img src="https://raw.githubusercontent.com/Luna-Not-Unix/.github/main/profile/assets/architecture.svg" alt="Target boot and execution path: Firmware or UEFI, authenticated loader (planned), seL4 and LunaCore as the single hardware-owning kernel, isolated user-space services including ORBIT, then a TUI-first user environment with the separately maintained Qt desktop shell." width="100%" />
</p>

**Target flow:** Firmware / UEFI → authenticated loader *(planned)* → **seL4 / LunaCore** → isolated user-space services → TUI-first user environment. This is the intended topology, not a claim that every stage is implemented. Authority should be explicit at every boundary; **ORBIT is intended as user-space services, not a second kernel.**

## Projects

### [LunaOS](https://github.com/Luna-Not-Unix/lunaos) · the operating-system foundation

A security-first, TUI-first OS design built around seL4. The repository contains an architecture baseline, a reproducible AArch64 seL4/QEMU bring-up, and an evolving set of prototypes.

[Architecture](https://github.com/Luna-Not-Unix/lunaos/blob/main/docs/ARCHITECTURE_BASELINE.md) · [Security architecture](https://github.com/Luna-Not-Unix/lunaos/blob/main/docs/SECURITY_ARCHITECTURE.md) · [Roadmap](https://github.com/Luna-Not-Unix/lunaos/blob/main/docs/ROADMAP.md) · [Bring-up evidence](https://github.com/Luna-Not-Unix/lunaos/blob/main/docs/LUNACORE_STEP2.md)

### [LunaOS Desktop](https://github.com/Luna-Not-Unix/lunaos-desktop) · the graphical shell

A native Qt 6, QML, and C++20 Wayland compositor, shell services, and desktop applications. It is maintained separately from the OS core and its security enforcement.

[Desktop UX direction](https://github.com/Luna-Not-Unix/lunaos-desktop/blob/main/docs/DESKTOP_UX.md) · [Integration contract](https://github.com/Luna-Not-Unix/lunaos-desktop/blob/main/docs/ORBIT_INTEGRATION.md)

### [ORBIT](https://github.com/Luna-Not-Unix/Orbit) · system coordination experiments

Experimental boot-flow and system-coordination work associated with LunaOS. Its implementation and architecture are still evolving; consult the repository for its current scope.

## How we approach the work

- **Least authority:** grant only the capabilities a component needs.
- **Isolation by design:** make service and application boundaries explicit and enforceable.
- **A small privileged base:** keep highly privileged code narrow and reviewable.
- **Evidence over claims:** describe what a build or test demonstrates—and what it does not.

## Current state

A reproducible AArch64 seL4/QEMU bring-up is one concrete milestone. It validates a specific simulation path; it does **not** establish physical-hardware support or the security of a complete system. A production boot/update chain, supervisor, package manager, and user-facing services remain under development.

## Explore and contribute

Start with the [architecture baseline](https://github.com/Luna-Not-Unix/lunaos/blob/main/docs/ARCHITECTURE_BASELINE.md), [security architecture](https://github.com/Luna-Not-Unix/lunaos/blob/main/docs/SECURITY_ARCHITECTURE.md), or [roadmap](https://github.com/Luna-Not-Unix/lunaos/blob/main/docs/ROADMAP.md). Browse [all repositories](https://github.com/orgs/Luna-Not-Unix/repositories), read the relevant design documents, and check existing issues before starting substantial work.

Technical discussion, testing, documentation, and careful review are welcome. Keep proposals **concrete, testable, and consistent with the project's security boundaries**.

---

<p align="center"><strong>Designed with explicit boundaries. Built with evidence.</strong><br /><sub>Still a work in progress.</sub></p>
