# ML for Microscopy Hackathon 2026: EPFL team: MicroGirls

This repository holds two projects from a team of EPFL students. They are submitted separately; each folder is self-contained and has its own README, environment and instructions.

| Folder | Task | What it is |
|---|---|---|
| [`1.11-membrane/`](1.11-membrane) | 1.11 | **LaminaCaliper**: finds and measures the basement membrane in human lung electron microscopy images, and compares it with the expert's line |
| [`1.26-virus/`](1.26-virus) | 1.26 | **Beyond Diffusion**: single-particle trajectory analysis (see the folder README for the question and the results) |

## Team

- Mariia Sierikova, a current EPFL student: [LinkedIn](https://www.linkedin.com/in/mariia-sierikova-7950a224a?utm_source=share_via&utm_content=profile&utm_medium=member_ios)
- Yasmina Siddiki, an EPFL master's graduate: [LinkedIn](https://www.linkedin.com/in/yasmina-siddiki-310746331?utm_source=share_via&utm_content=profile&utm_medium=member_ios)

## Requirements

**1.11-membrane** (Python 3.12; no GPU needed)

    cd 1.11-membrane
    conda env create -f environment.yml
    conda activate lamina
    export LAMINA_DATA=/path/to/the/folder/that/contains/NOMAD
    streamlit run app/app.py

The microscopy images are not included. They are the public NOMAD lung TEM dataset; the link and the folder layout are in `1.11-membrane/README.md`.

**1.26-virus** (Python 3.11)

    cd 1.26-virus
    conda env create -f environment.yml
    conda activate beyonddiffusion

Inputs, order of the scripts and what each result means are in section 15 of `1.26-virus/README.md`.

## Disclosure and attribution

- Work done before the hackathon start: none. Both projects were started during the hackathon.
- External data: the NOMAD lung TEM dataset (the task data); a public mouse-kidney electron micrograph from Wellcome Collection (CC BY), used only for the 1.11 kidney demonstration.
- External code: open-source Python libraries (NumPy, SciPy, scikit-image, scikit-learn, PyTorch, Streamlit, pandas, matplotlib, h5py). No pretrained models were used.
- Literature searches were done with Valency.

## Licence

MIT, see [LICENSE](LICENSE).
