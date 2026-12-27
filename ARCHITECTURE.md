# Architecture

This repository contains educational documentation about cloud computing,
virtualization, and distributed systems. The content is written for
shakenfist.com and is synced into the main Shaken Fist documentation site.

The documentation itself is the product: [docs/index.md](docs/index.md)
is the introduction and navigation, and [docs/order.yml](docs/order.yml)
controls which pages are imported and in what order. This document
describes only how the repository is built and published.

## Repository Structure

```
cloudgood/
├── docs/                    # Markdown documentation files
│   ├── index.md             # Introduction and navigation
│   ├── order.yml            # Controls import order and titles
│   ├── technology-primer.md # Fast-paced technical primer
│   ├── fundamentals.md      # Core computing concepts
│   ├── accounting.md        # CPU and resource accounting
│   ├── virtualization-history.md  # History of virtualization
│   ├── userspace-initialization.md # Additional OS concepts
│   ├── containers.md        # Containers (placeholder)
│   ├── virtual-networking.md # Virtual networking (placeholder)
│   ├── neutron-legacy.md    # Neutron legacy routers (incomplete)
│   ├── galera.md            # Galera and WSREP replication
│   ├── storage.md           # Storage (placeholder)
│   ├── orchestration.md     # Orchestration (placeholder)
│   ├── device-passthrough.md # Device passthrough (placeholder)
│   └── advanced-hardware.md # RDMA, CXL, etc. (placeholder)
├── .github/workflows/       # CI lanes (see Continuous integration below)
├── tools/                   # mermaid-lint.sh, to lint diagrams by hand
├── examples/                # Runnable demonstrations referenced from docs/
│   ├── video/               # Bare metal VGA text mode and mode 13h demos
│   └── galera/
│       └── flow-control/    # Three node Galera cluster demonstrating that
│                            # one slow node stalls the whole cluster
├── LICENSE                  # CC BY-SA 4.0 license
├── STYLEGUIDE.md            # Documentation style conventions
├── .pre-commit-config.yaml  # Pre-commit hook configuration
└── .markdownlint.yaml       # Markdownlint configuration
```

## Documentation Flow

The documents are designed to be read in a specific order:

1. **technology-primer.md** - Fast overview for those with technical background
2. **fundamentals.md** - Core concepts (computers, kernels, system calls)
3. **accounting.md** - CPU time accounting for processes and VMs, cgroups
4. **virtualization-history.md** - Historical context (UML through modern DPUs)
5. **userspace-initialization.md** - Deeper OS concepts (memory, processes, boot)

The virtual networking chapters then progress from simple to complex
(virtual-networking, networking-shakenfist, neutron-linuxbridge,
neutron-legacy), after which **galera.md** covers the control plane's own
state: certification based replication, flow control, state transfers,
backup procedure, and replication network security.

Future chapters (currently placeholders):

6. **containers.md** - Containers and their relationship to VMs
7. **virtual-networking.md** - SDN, OVS, overlays, eBPF
8. **storage.md** - Block, object, distributed storage
9. **orchestration.md** - OpenStack, Kubernetes, infrastructure management
10. **device-passthrough.md** - PCI, SR-IOV, GPU, USB passthrough
11. **advanced-hardware.md** - RDMA, CXL, emerging technologies

## Build Process

This repository does not contain an mkdocs configuration. The content is
imported into `shakenfist/shakenfist/docs/components/cloudgood/` by a GitHub
Actions workflow that runs hourly. The import is controlled by:

- **order.yml** - Defines which files to import and in what order
- **sync_component_docs.py** - The import script in shakenfist/actions/tools/

Files commented out in order.yml are considered incomplete and won't be
imported to the live site.

## Markdown Features

The documentation uses mkdocs-material extensions:

- **Admonitions** - `!!! note`, `!!! info`, `!!! quote`, etc.
- **Collapsible admonitions** - `???+ info` (expanded) or `??? info` (collapsed)
- **Annotations** - Pop-up footnotes using `{ .annotate }` and numbered lists
- **Tables** - Standard markdown tables, often in "Want to know more?" sections

See STYLEGUIDE.md for detailed examples.

## Licensing

This documentation is licensed under Creative Commons Attribution-ShareAlike 4.0
International (CC BY-SA 4.0). This license differs from the main Shaken Fist
repository (Apache 2.0), which is appropriate for documentation versus software.

The sync_component_docs.py script automatically copies the LICENSE file to the
destination when syncing, since it differs from the main repository's license.

## Linting

Markdown files are linted with markdownlint-cli2. The configuration in
.markdownlint.yaml disables rules that conflict with mkdocs-material syntax.
skillsaw lints the agent context (AGENTS.md) for malformed frontmatter,
embedded credentials and invisible unicode.

Run linting manually:
```bash
pre-commit run --all-files
```

## Continuous integration

The workflows in .github/workflows/ are the fleet's standard lanes,
mostly copied verbatim from the templates in shakenfist/development:

- **lint.yml** - Runs every pre-commit hook on pull requests and pushes
  to main, so a commit made without the hooks installed is still checked.
- **mermaid-lint.yml** - Renders every mermaid diagram with the shared
  mermaid-lint action in shakenfist/actions, since mermaid fails at render time
  rather than at commit time.
- **pr-re-review.yml** - Commenting "@shakenfist-bot please re-review" on
  a pull request asks the automated reviewer for another review.
- **export-repo-config.yml** - Exports the repository's GitHub settings
  daily, through the shared workflow in shakenfist/actions.

Dependency bumps arrive from outside the repository: a single Renovate
runner in shakenfist/development works over the whole fleet, and
renovate.json here does nothing but extend that repository's fleet
preset, which holds the policy once for every repository.
