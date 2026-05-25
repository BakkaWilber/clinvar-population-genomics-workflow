# Environment setup log

## System
Ubuntu (WSL)

## Python
Python 3.10.12

## Virtual environment
Created using:
```bash
python3 -m venv venv
source venv/bin/activate

## Installed Python packages

```bash
pip install pandas jupyter matplotlib requests scipy
```

Packages installed:
- pandas → data wrangling
- jupyter → exploratory notebooks
- matplotlib → visualization
- requests → API/data retrieval
- scipy → statistical analysis

## Installed CLI bioinformatics tools

```bash
sudo apt install python3.10-venv
sudo apt install bcftools tabix wget unzip
```

Tools installed:
- bcftools → variant/VCF processing
- tabix → indexing compressed genomic files
- wget → dataset download
- unzip → file extraction