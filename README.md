# Crypto Registry

**Expose. Explore. Explain.**

Crypto Registry is a read-only inspector for the Linux Kernel Crypto API registry exposed by `/proc/crypto`.

Current release: **0.0.8**

Repository: <https://github.com/linspectacles/crypto-registry>

<p align="center">
  <a href="https://github.com/brunonlinespace/brunonlinespace/blob/main/linspectacles/crypto-registry.png">
    <img
      src="https://raw.githubusercontent.com/brunonlinespace/brunonlinespace/main/linspectacles/crypto-registry.png"
      alt="Crypto Registry screenshot"
      width="900"
    >
  </a>
</p>

## What Crypto Registry is

Crypto Registry answers a focused question: **which cryptographic implementations are registered with the running kernel, and what properties does the kernel report for each one?**

The applet reports information available from its documented Linux sources. Data that is unavailable, restricted, or not reported by those sources remains explicitly unavailable rather than being inferred.

## Highlights

- Every blank-line-delimited `/proc/crypto` record is retained as a separate registry entry.
- Multiple implementations with the same algorithm name remain separate rather than being deduplicated.
- Metadata Details preserves every reported key/value field, including implementation-specific fields.
- Search and category presentation operate on the acquired registry without modifying kernel crypto state.

## Data sources and acquisition

- `/proc/crypto`.

The applet uses those sources according to the acquisition paths implemented in this release. Optional tools or privileged helpers only affect the views/actions that explicitly use them; they are not treated as silent substitutes for unrelated sources.

## Interface

Crypto Registry follows the LinSpectacles inventory + **Metadata Details** pattern where applicable: an acquired inventory remains separate from the details for the selected record, and search/filter controls operate on the data the applet has actually collected.

The applet's **Options** surface provides the presentation/source/about controls implemented by this release, together with export controls where present in the source. Applet-specific actions remain explicit rather than being folded into background collection.

## Read-only and scope boundaries

Registration means an implementation is available to the Kernel Crypto API; it does not prove that a particular workload is using it. Crypto Registry never writes to `/proc/crypto` or changes kernel cryptographic configuration.

## Running from source

The supplied source is directly runnable on Linux. The Python-side requirements are:

- Python 3.
- PyQt6 for the graphical interface.

Create a local virtual environment if you do not already have the required Python packages in the environment you want to use:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install PyQt6
python3 linspectacles_crypto_registry/standalone.py
```

Linux commands, procfs/sysfs interfaces, system services, or optional helpers mentioned in **Data sources and acquisition** are applet-specific runtime inputs. Data that is unavailable, restricted, or not reported by those sources remains explicitly unavailable rather than being inferred.

No RPM installation instructions are included in this README.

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
├── standalone.py
├── LICENSE
├── applet.json
├── README.md
└── crypto_registry/
    ├── applet.py
    ├── _support.py
    └── icon.png
```

`applet.json` defines the applet's LinSpectacles identity and integration metadata. `standalone.py` provides direct standalone launching, while the applet entrypoint allows the same inspector to run inside LinSpectacles Hub.

## Configuration

Presentation and inspection preferences are persisted only through the settings mechanisms already implemented by the applet. Persisted UI state does not grant the applet permission to modify the inspected Linux subsystem.

## Scope

Crypto Registry is intentionally specialist. Related Linux information that belongs to another LinSpectacles subsystem remains outside this applet rather than being inferred or duplicated here.

## License

GNU General Public License v3.0 or later. See [`LICENSE`](LICENSE).

## Links

- LinSpectacles organisation: <https://github.com/linspectacles/>
- LinSpectacles Hub: <https://github.com/linspectacles/linspectacles-hub>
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
