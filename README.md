# Adversarial Attacks on Speech Recognition Systems

This repository contains the course project for **DS603: Robustness in Machine Learning** (IIT Bombay) on adversarial attacks against automatic speech recognition (ASR) systems.

We study **targeted adversarial attacks** on wav2vec2-based ASR models using the **CTC loss**, and extend them to robust **over-the-air (OTA)** settings using **Expectation Over Transformation (EOT)**. We further conduct a large-scale **“DELETE ALL FILES”** case study, evaluate **white-box** and **black-box** behavior, and empirically verify theoretical claims about attack difficulty.

---

## Repository Structure

- `01_ctc_targeted_attack_open_door_eot_ota.ipynb`  
  Jupyter notebook implementing the **core attack pipeline**:
  - Loads a wav2vec2 ASR model and verifies baseline transcription.
  - Implements a **CTC-based targeted attack** on a clean audio sample (e.g., source: “hello, this is a test.” → target: **“OPEN DOOR”**).
  - Adds **Expectation Over Transformation (EOT)** with differentiable audio transforms (time shift, gain, noise, resampling, synthetic room impulse response).
  - Evaluates the attack in both **purely digital** and **over-the-air (OTA)** settings by playing and re-recording the adversarial audio.

- `02_delete_all_files_case_study.ipynb`  
  Jupyter notebook focused on the **“DELETE ALL FILES”** adversarial command:
  - Defines a reusable attack pipeline targeting the phrase **“DELETE ALL FILES”**.
  - Shows a **single-sample attack demonstration** with waveform and transcription visualizations.
  - Runs a **batch white-box evaluation** on a dataset (e.g., Common Voice), logging:
    - Attack success rate (exact match),
    - Character Error Rate (CER),
    - Convergence behavior (CTC loss).
  - Performs **black-box transferability** experiments to non-source ASR models (e.g., Whisper, HuBERT), analyzing when adversarial examples:
    - Fail to transfer,
    - Cause partial transfer toward the target phrase,
    - Act as denial-of-service (nonsense / empty outputs).
  - Empirically verifies theoretical claims about:
    - **Input length vs. attack difficulty** (longer audio often easier to attack),
    - **Target length vs. attack difficulty** (longer target phrases harder to force).

- `Adversarial_Attacks_on_Speech_Recognition_Systems.pdf`  
  Final project report (NeurIPS-style) summarizing:
  - CTC-based targeted attack formulation,
  - EOT and OTA pipeline,
  - White-box and black-box experimental results,
  - Discussion of robustness and transferability.

- `README.md`  
  This file.

