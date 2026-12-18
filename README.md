<p align="center"><img src="https://raw.githubusercontent.com/bristol-silicon/.github/main/assets/social-briss-peripheral-template.svg" alt="BriSS peripheral template" width="100%"></p>

# <Peripheral name>

[![tests](../../actions/workflows/test.yaml/badge.svg)](../../actions/workflows/test.yaml) ![Team](https://img.shields.io/badge/team-YOUR%20TEAM-lightgrey?style=flat-square) ![status](https://img.shields.io/badge/status-writing%20spec-lightgrey?style=flat-square) [![docs](https://img.shields.io/badge/docs-briss--docs-5CC8FF?style=flat-square)](https://bristol-silicon.github.io/briss-docs/)

**Team:** <AND / OR / XOR / NAND / NOR / NOT> · **Sub-group:** <name> · **Owners:** <two names>

**Progress:** 📝 Spec (Fri 29 Jan) → v0.1 (Fri 12 Feb) → v0.2 (Fri 5 Mar) → v1.0 design freeze (Fri 26 Mar)

<!-- Owners: when you reach a milestone, change the "status" badge above, e.g. status-v0.1-blue, status-v0.2-blue, status-v1.0-brightgreen -->

Part of the **Bristol Silicon Society (BriSS)** RISC-V games chip: TinyQV plus our own peripherals, taped out on the Tiny Tapeout GF180 shuttle.

- 📄 **Spec:** [SPEC.md](SPEC.md). Read this first.
- 🤝 **How to contribute:** [CONTRIBUTING.md](CONTRIBUTING.md)
- 🗺️ **The whole chip:** [briss-docs](https://github.com/bristol-silicon/briss-docs)

## What's in this repo

| Path | What it is |
|---|---|
| `src/peripheral.v` | Your peripheral's Verilog. Rename the module from `tqvp_example` to `tqvp_briss_<name>` |
| `src/tt_wrapper.v` | Connects your peripheral to the test harness. Change line 41 to your module name |
| `test/test.py` | Automated tests (cocotb). One test per check in `SPEC.md` |
| `docs/info.md` | Datasheet text for Tiny Tapeout |
| `SPEC.md` | Our spec: registers, behaviour, checks |

## Running the tests on your laptop

You need Python 3.11+ and Icarus Verilog.

```bash
pip install -r test/requirements.txt
cd test
make
```

The same tests run automatically on GitHub every time you push. Look for the green tick (or red cross) next to your commit.

## Where this came from

This repo is based on Tiny Tapeout's [TinyQV full peripheral template](https://github.com/TinyTapeout/tinyqv-full-peripheral-template) (Apache-2.0). Thanks to Tiny Tapeout for the template, and for sponsoring two of our tiles.
