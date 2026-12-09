[![Automatic version updates](https://github.com/zopencommunity/qiskit-mitigationport/actions/workflows/bump.yml/badge.svg)](https://github.com/ZOSOpenTools/qiskit-mitigationport/actions/workflows/bump.yml)

# qiskit-mitigation

A toolbox for handling noise in quantum computations

# Installation and Usage

Use the zopen package manager ([QuickStart Guide](https://zopen.community/#/Guides/QuickStart)) to install:
```bash
zopen install qiskit-mitigation
```

# Building from Source

1. Clone the repository:
```bash
git clone https://github.com/zopencommunity/qiskit-mitigationport.git
cd qiskit-mitigationport
```
2. Build using zopen:
```bash
zopen build -vv
```

See the [zopen porting guide](https://zopen.community/#/Guides/Porting) for more details.

# Documentation


# Troubleshooting

# Contributing
Contributions are welcome! Please follow the [zopen contribution guidelines](https://github.com/zopencommunity/meta/blob/main/CONTRIBUTING.md).

## Building on z/OS

Pure Python port; no patches needed. Check phase: import + a qiskit
StatevectorEstimator run (exercises qiskit's Rust core, rustworkx,
orjson and numpy end to end).
