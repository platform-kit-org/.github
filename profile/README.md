# platform-kit

Welcome. platform-kit is a set of open-source building blocks for bare-metal
Kubernetes platforms. Each component owns one layer of the stack, from the
server hardware up to the cluster.

**Start at [platform-kit.org](https://platform-kit.org/).** It has the
overview and the links to the documentation of each component.

## Components

| Component | What it does | Documentation | Repository |
| --- | --- | --- | --- |
| **pk-metal** | A Kubernetes operator that installs Talos Linux on bare-metal servers through their BMCs. A person approves each change before the operator does it. | [metal.platform-kit.org](https://metal.platform-kit.org/) | [metal](https://github.com/platform-kit-org/metal) |
| **pk-lab** | A virtual site on one workstation: simulated BMCs and QEMU machines. Use it to try the stack and to test a change with no hardware. | [lab.platform-kit.org](https://lab.platform-kit.org/) | [lab](https://github.com/platform-kit-org/lab) |
| **kit** | The parts that all components share: Go packages, the documentation system and the rules for coding agents. | [kit.platform-kit.org](https://kit.platform-kit.org/) | [kit](https://github.com/platform-kit-org/kit) |
| **pk-net** | The network layer: an operator for the switches of a site. Planned. | | [net](https://github.com/platform-kit-org/net) |

## Status

The project is new. No component has a release yet. pk-metal runs in the
virtual lab, with real Talos installs on simulated hardware.

## Try it

You need a Linux workstation, and no hardware. Follow the tutorial
[Your first cluster in the lab](https://metal.platform-kit.org/learn/lab-first-cluster/).

## Contribute

- Each repository has a `CONTRIBUTING.md` file with its rules.
- To report a vulnerability, read the `SECURITY.md` file of the repository. Do not open a public issue.
- The code is under the Apache License 2.0.
