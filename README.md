# YouTube Video Sampling and Download Pipeline

This repository provides a reproducible pipeline for sampling, downloading, and organizing YouTube videos based on user watch history data exported as YouTube watch history JSON files. The workflow is designed for researchers aiming to create transparent and ethically sourced datasets for digital media analysis.

This pipeline is the first module (M1) of [MAVIC](https://github.com/2U2N/MAVIC), the Multimodal Assessment Vocabulary for Interpretability and Coverage, which extracts visual, audio and linguistic features from the downloaded videos.

This is part of a larger project, "YouTube Video Classification", headed by [David Wegmann](https://orcid.org/0000-0002-7372-9850), under the ARTS Social Media Influence project of DATALAB – Center for Digital Social Research, Aarhus University. The processed YouTube videos are from participants in the [Data donation as a method for investigating trends and challenges in digital media landscapes at national scale](https://norden.diva-portal.org/smash/record.jsf?pid=diva2%3A1954799&dswid=9605) Project. The project investigates how digital platforms influence public discourse and develops ethical, legally compliant methods for collecting and processing user-contributed data.


## Overview

The workflow enables you to:

- **Ingest** watch history JSON files from participants.
- **Clean and standardize** metadata into a consistent dataset.
- **Sample and download** YouTube videos and related information for research.
- **Organize outputs** for transparent and reproducible downstream analysis.

The pipeline uses [yt-dlp](https://github.com/yt-dlp/yt-dlp), an actively maintained open-source tool for downloading YouTube content and metadata.

For a detailed discussion of the dataset and research framework, see:  
[Data donation as a method for investigating trends and challenges in digital media landscapes at national scale](https://norden.diva-portal.org/smash/record.jsf?pid=diva2%3A1954799&dswid=737).

---

## Repository Structure

| File / Notebook                 | Description                                                                                 |
| ------------------------------- | ------------------------------------------------------------------------------------------- |
| `Pre_Download.ipynb`            | Preprocessing: import watch history JSON files, clean metadata, and prepare manifest files. |
| `Video_Download_Pipeline.ipynb` | Main pipeline: sample, download, and organize videos using `yt-dlp`.                        |
| `download_utils.py`             | Reusable helper functions for downloading and organizing videos.                            |
| `environment.yml`               | Conda environment specification for reproducibility.                                        |
| `ytutils/`                      | Loading of the donated watch histories, used in `Pre_Download.ipynb`.                       |

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/AU-DATALAB/Youtube-Video-Sampling-And-Download-Pipeline.git
cd Youtube-Video-Sampling-And-Download-Pipeline
```

### 2. Set up the environment

Using **conda**:

```bash
conda env create -f environment.yml
conda activate datalab-env
```

### 3. Run the pipeline

The workflow is notebook-based:

1. Start with **`Pre_Download.ipynb`** to prepare and clean the watch history dataset.
2. Proceed to **`Video_Download_Pipeline.ipynb`** to sample and download the videos.

The download functions (`download_video`, `download_unique_videos`) are defined in `Video_Download_Pipeline.ipynb`; `download_utils.py` holds the logging and bookkeeping helpers they use.

Each video is saved as `<video_id>.mp4` with its metadata in `<video_id>.info.json`, the layout MAVIC's feature extractor reads.

---

## Integration with Downstream Analysis

After downloading, point [MAVIC](https://github.com/2U2N/MAVIC)'s feature extractor at the download folder. See its README for installation and usage.

---

## License

This project is licensed under the [MIT License](LICENSE). The license covers the code in this repository only; it does not grant any rights to participant data or to downloaded YouTube content.

---

# AU-DATALAB

DATALAB – Center for Digital Social Research is an interdisciplinary research center at the School of Communication and Culture. The center is based on the vision that technology and data systems should maintain a focus on people and society, supporting the principles of democracy, human rights and ethics.


All research and activities of the center is focusing on three contemporary challenges facing the digital society, that is the challenge of 1) preserving conditions for privacy, autonomy and trust among individuals and groups; 2) sustaining the provision of and access to high-quality content online to safeguard democracy; and 3) maintaining a suitable and meaningful balance between algorithmic and human control in connection with automation.

<p align="center">
  <img width="460" src="https://github.com/AU-DATALAB/AU-DATALAB/blob/main/images/Datalab_logo_blue_transparent.png">
</p>

For more information, visit [DATALAB's website](https://datalab.au.dk/).
