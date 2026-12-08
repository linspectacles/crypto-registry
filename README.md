# Crypto Registry

**Expose. Explore. Explain.**

Crypto Registry is a read-only inspector for the Linux Kernel Crypto API registry exposed by `/proc/crypto`.

Current release: **0.0.8**

Repository: <https://github.com/linspectacles/crypto-registry>

<p align="center">
  <a href="https://github.com/linspectacles/linspectacles/blob/main/screenshots/applets/crypto-registry.png">
    <img
      src="https://raw.githubusercontent.com/linspectacles/linspectacles/main/screenshots/applets/crypto-registry.png"
      alt="Crypto Registry screenshot"
      width="900"
    >
  </a>
</p>

## Overview

Crypto Registry answers a focused question: **which cryptographic implementations are registered with the running kernel, and what properties does the kernel report for each one?**

The applet reports information available from its documented Linux sources. Data that is unavailable, restricted, or not reported by those sources remains explicitly unavailable rather than being inferred.

## Highlights

- Every blank-line-delimited `/proc/crypto` record is retained as a separate registry entry.
- Multiple implementations with the same algorithm name remain separate rather than being deduplicated.
- Metadata Details preserves every reported key/value field, including implementation-specific fields.
- Search and category presentation operate on the acquired registry without modifying kernel crypto state.

## Data sources and acquisition

- `/proc/crypto`.

## Interface

Crypto Registry follows the LinSpectacles inventory + **Metadata Details** pattern where applicable: an acquired inventory remains separate from the details for the selected record, and search/filter controls operate on the data the applet has actually collected.

**Options** provides **Appearance**, **Sources**, **Export**, and **About**.

## Read-only and scope boundaries

Registration means an implementation is available to the Kernel Crypto API; it does not prove that a particular workload is using it. Crypto Registry never writes to `/proc/crypto` or changes kernel cryptographic configuration.

## Useful keyboard shortcuts

| Command | Shortcut |
| --- | --- |
| Show / hide Metadata Details | `F3` |
| Toggle Horizontal / Vertical details | `Ctrl+L` |
| Refresh inventory | `Shift+F5` |
| Options | `Ctrl+/` |

## Running from source

The supplied source is directly runnable on Linux. The Python-side requirements are:

- Python 3.
- PyQt6 for the graphical interface.

Create a local virtual environment if you do not already have the required Python packages in the environment you want to use:

The standalone launcher imports the `linspectacles_crypto_registry` package. If your extracted source folder has a different name (for example, `crypto-registry-main` after downloading from GitHub), rename it to `linspectacles_crypto_registry` first. Run the following commands from its parent directory:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install PyQt6
python3 linspectacles_crypto_registry/standalone.py
```

## LinSpectacles Hub

This applet can run independently, but it can also be installed and used inside **[LinSpectacles Hub](https://github.com/linspectacles/linspectacles-hub)**.

LinSpectacles Hub is the optional workbench for the LinSpectacles applet family. It provides shared applet discovery, navigation and management while each inspector remains independently runnable.

To install a portable or user applet through the Hub, open **Configuration... → Applets** and add the applet ZIP. Once discovered, the applet can be enabled and opened from the Hub navigation.

System-installed applets are discovered by the Hub from its system applet store and remain managed by the system package manager.

## Source layout and LinSpectacles integration

The applet source is contained in:

```text
linspectacles_crypto_registry/
├── __init__.py
├── applet.json
├── LICENSE
├── README.md
├── standalone.py
└── crypto_registry/
    ├── _support.py
    ├── applet.py
    └── icon.png
```

`applet.json` defines the applet's LinSpectacles identity and integration metadata. `standalone.py` provides direct standalone launching, while the applet entrypoint allows the same inspector to run inside LinSpectacles Hub.

## Configuration

The applet saves Metadata Details layout and Metadata Details visibility.

Persisted UI state does not grant the applet permission to modify the inspected Linux subsystem.

## License

GNU General Public License v3.0 or later. See [`LICENSE`](LICENSE).

## Links

- LinSpectacles organisation: <https://github.com/linspectacles/>
- LinSpectacles Hub: <https://github.com/linspectacles/linspectacles-hub>
- LinSpectacles Fedora COPR: <https://copr.fedorainfracloud.org/coprs/brunonlinespace/linspectacles/>
- Repository: <https://github.com/linspectacles/crypto-registry>
- Issues: <https://github.com/linspectacles/crypto-registry/issues>

<p align="center">
  <a href="https://github.com/linspectacles/crypto-registry">
    <img
      src="crypto_registry/icon.png"
      alt="Crypto Registry"
      width="256"
    >
  </a>
</p>
