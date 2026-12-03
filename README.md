<h1 align="center">Read Info from Evoked Data</h1>

<p align="center">
  Reads the .info attribute of each condition in an MNE evoked file and writes it to a text file for viewing.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.819"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.819-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Reads the .info attribute of each condition in an MNE evoked file and writes it to a text file for viewing.**

Small utility for inspecting the metadata (channels, sampling rate, filters, projectors) of evoked data. It loads the file with `mne.read_evokeds`, writes the `.info` of every condition to `out_dir/info.txt`, and shows the same text in the brainlife product view (`product.json`). It needs only the path to the evoked file; it reads no other configuration parameters.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/evoked` |
| **Outputs** | `neuro/meg/fif-override` (tag `info`) |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 1 CPU · 2 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.819](https://doi.org/10.25663/brainlife.app.819) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `evo` | `neuro/meeg/mne/evoked` | yes | MNE evoked data (one or more conditions) whose `.info` is read. Config key `evo` on brainlife.io; `epo` is accepted as an alias. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meg/fif-override` (tag `info`) | Text dump of each evoked condition's `.info` (`info.txt`). |

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

Open the App at [doi.org/10.25663/brainlife.app.819](https://doi.org/10.25663/brainlife.app.819), choose a `neuro/meeg/mne/evoked` dataset from your project as the `evo` input and press **Execute**. The text dump (`info.txt`) is saved to your project as `neuro/meg/fif-override` (tag `info`), and the same text is shown in the process viewer.

### Locally

You need [Singularity/Apptainer](https://apptainer.org/); the App runs in `brainlifemeeg/mne:1.12.1`.

1. Clone this repository with its submodules:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/info-evoked.git
   cd info-evoked
   ```

2. Create `config.json` with the path to your evoked file (`epo` is accepted as an alias of `evo`):

   ```json
   {
       "evo": "/path/to/sub-01_task-example_ave.fif"
   }
   ```

3. Run `./main`.

## Configuration Parameters

The App reads a single configuration key, its input file (see Inputs above); it has no processing parameters.

| key | type | default | description |
|---|---|---|---|
| `evo` | string | required | Path to the evoked MNE data (`.fif`) whose `.info` is read. This is the input id registered on brainlife.io. |
| `epo` | string | none | Alias of `evo`, used only when `evo` is absent or empty. |

If neither `evo` nor `epo` is set, the App writes an error message to `product.json` and exits.

## Local Testing

```bash
# Edit config.json to point "evo" (or its alias "epo") at an evoked file, then (with MNE-Python installed):
python main.py
```

## Technical Details

`main.py` loads the file with `mne.read_evokeds`, which returns one `Evoked` per condition, and writes `str()` of the list of their `.info` objects to `out_dir/info.txt`. The same string is added to `product.json` as a single message.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Read Info from Evoked Data. brainlife.io App. [doi:10.25663/brainlife.app.819](https://doi.org/10.25663/brainlife.app.819)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Kamilya Salibayeva (https://github.com/KSalibay)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
