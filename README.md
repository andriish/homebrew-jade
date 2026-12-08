# homebrew-jade

Homebrew tap of the [JADE software](https://github.com/andriish/JADE) (the JADE experiment at PETRA, DESY)
for macOS on Apple Silicon.

```sh
brew tap andriish/jade
brew install andriish/jade/jade
```

| Formula | Version | Origin |
|---|---|---|
| `jade` | 2026.11.0.20261207 | the JADE software: a snapshot of the `master` branch of [andriish/JADE](https://github.com/andriish/JADE) (commit `87d2752`), the counterpart of the RPM `JADE.spec` of [HEPrpms](https://github.com/andriish/HEPrpms) (branch `JADE`); all programs, the static libraries, `share/JADESOFT` (calibration, luminosity table, data files) and the CMake configuration `share/JADE/cmake/JADEConfig.cmake` in one keg. Depends on `cernlib`, `hepmc3`, `gcc`, `root`, `openmotif`, `libx11`, `python@3.14` (for `manage_jade_data`) |
| `cernlib` | 2026.11.01.1 | based on the recipe of [davidchall/homebrew-hep](https://github.com/davidchall/homebrew-hep), plus `CMAKE_POLICY_VERSION_MINIMUM=3.5` for CMake 4 |
| `hepmc3` | 3.3.1 | based on the recipe of davidchall/homebrew-hep, updated to the release from the [HepMC3 project page](https://hepmc.web.cern.ch/hepmc/); no Python bindings, no ROOT I/O, examples not built |

`brew install andriish/jade/jade` installs `cernlib` and `hepmc3` first. `cernlib` and `hepmc3` alone are what is needed to
build the JADE software from its repository (`sh jadeinstall.sh --toolchain=GNU-16`).

## Bottles

The bottles (pre-built packages) are on GitHub Packages, `ghcr.io/andriish/jade/<formula>` (Homebrew drops the `homebrew-` of the repository name), built and uploaded by the workflow of this tap, for the newest macOS
(macOS 27, arm64) and are poured into the standard Homebrew prefix (`/opt/homebrew`). On another macOS version, or
on an Intel Mac, Homebrew builds the formulae from source, which takes hours. The packages must be public (package
settings, "Change visibility") for the anonymous download, the first time they are pushed.

## After the installation

- the programs (`superv`, `mcjade`, `jadez`, `fptobos`, `convert_hepmc_to_jade`, `jtjob`, `jade_h2root`, `jadedatainfo`,
  `ze4vdatainfo`, `manage_jade_data`, ...) are on the `PATH`;
- the calibration files, the luminosity table and the data files are in `$(brew --prefix jade)/share/JADESOFT`, the test
  suite and the examples in `$(brew --prefix jade)/share/JADE`;
- other CMake projects find the software with `cmake -DCMAKE_PREFIX_PATH=$(brew --prefix jade) ...`
  (`find_package(JADE)`);
- the binary files are big-endian: run the programs with the byte order settings of the test suite, e.g.
  `GFORTRAN_CONVERT_UNIT='big_endian;native:2' superv < card`;
- the event display `jadez` needs an X server: `brew install --cask xquartz`.

A quick check: `cp $(brew --prefix jade)/share/JADESOFT/lumi.dat . && echo "1 30397" | taklumi` prints the luminosity of all runs.

Update: `brew update && brew upgrade andriish/jade/jade`. Remove: `brew uninstall jade hepmc3 cernlib`.
A formula with the same name from another tap (e.g. an older `hepmc3` or `cernlib` of `davidchall/hep`) must be
uninstalled first. Pythia8 is `brew install pythia` (homebrew-core).

## Maintenance

To update a formula (a new version of the JADE software: the commit in the `url`, the date in the `version`, the `sha256` of the
archive), change it and push to `master`. The workflow `.github/workflows/bottles.yml` then removes the old `bottle do` block,
builds the bottle on the newest macOS image, uploads it to GitHub Packages and commits the new block. It can also be started by
hand with the list of the formulae (`cernlib hepmc3 jade`, in this order, `jade` links the other two). A change of `cernlib` or
`hepmc3` rebuilds `jade` as well. If a formula changes without a new version (a new patch, a new dependency), add or increase
`revision`, or the old bottle of the same version is not replaced on GitHub Packages.
