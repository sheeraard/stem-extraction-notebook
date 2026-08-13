# Stem Extraction Notebook

A Jupyter Notebook for separating audio into stems using Demucs.

## Features

- Separate vocals, drums, bass, and other instruments
- Extract left and right guitar channels from the `other` stem
- Convert guitar channels to centered mono files
- Preview stems directly inside Jupyter Notebook

## Requirements

- Python 3.12
- Demucs
- SoundFile
- Jupyter

## Installation

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
