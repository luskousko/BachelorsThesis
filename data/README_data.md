# README_data.md

## Dataset Download Instructions

This project uses the **CL-Drive** dataset introduced in:

> Angkan, P. et al.  
> *Multimodal Brain-Computer Interface for In-Vehicle Driver Cognitive Load Measurement*  
> arXiv (2023)  
> https://arxiv.org/abs/2304.04273

The dataset is **not redistributed** within this repository due to licensing and storage limitations.  
Users must download the dataset manually from the original authors.

---

## Official Dataset Repository

Original GitHub repository:

https://github.com/prithila05/cl-drive

Official dataset download page:

https://borealisdata.ca/dataset.xhtml?persistentId=doi:10.5683/SP3/JJ2YZZ

---

## Dataset Description

CL-Drive is a multimodal cognitive load assessment dataset collected during immersive simulated driving experiments.

The dataset contains recordings from **21 participants** and includes:

- EEG signals (Muse S, 4 channels)
- ECG signals
- Electrodermal Activity (EDA)
- Eye tracking data

EEG acquisition details:

- Device: Muse S headband
- Channels: AF7, AF8, TP9, TP10
- Sampling frequency: 256 Hz

Participants drove under multiple driving complexity conditions designed to induce different levels of cognitive workload.

---

## Download Procedure

1. Open the dataset page:

   https://borealisdata.ca/dataset.xhtml?persistentId=doi:10.5683/SP3/JJ2YZZ

2. Download all participant `.rar` archives manually.

3. Extract all archives.

4. Organize the extracted files into the following structure:

```text
data/
├── participant_01/
├── participant_02/
├── participant_03/
...
├── participant_21/