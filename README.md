# BMEN-619-Computer-Models-in-Neuroimaging-Final-Project-

# EEG Spectral and EMD–Hilbert Features and CBCL Psychopathology Dimensions in Youth: An Exploratory Association Study

Research Question: how do EEG spectral features, EMD-Hilbert features and their shifts between resting state and movie watching state relate to CBCL psychopathology dimensions (P, INT and EXT) in a youth cohort from the Healthy Brain Network?

**Result:** no association survived FDR correction or the permutation test, so there is no evidence of a reliable
link in this small sample.

## What is here
The full analysis run top to bottom 

## Data

The data are not included. Download the HBN-EEG dataset (Release 10) from
[NEMAR](https://nemar.org/dataset/on005515) (accession `on005515`, CC BY-SA 4.0). You need the participants in
`subjects.txt`: the `RestingState` and `DespicableMe` recordings (`.set` files) and `participants.tsv`.
Please cite Shirazi et al. (2024) and Alexander et al. (2017) if you use the data.

## How to run

All analyses were performed in Python using MNE-Python and run on Google Colab. Initial steps included installing MNE, importing all necessary libraries including scikit-learn, numpy, pandas, and PyEMD. 

1. Put the downloaded files in a folder called `nemar_subset` in your Google Drive.
2. Open the notebook in Google Colab and run all cells from top to bottom.

## References

- Shirazi et al. (2024). HBN-EEG: The FAIR implementation of the Healthy Brain Network (HBN) electroencephalography dataset. *bioRxiv*. https://doi.org/10.1101/2024.10.03.615261
- Alexander et al. (2017). An open resource for transdiagnostic research in pediatric mental health and learning disorders. *Scientific Data, 4*, 170181. https://doi.org/10.1038/sdata.2017.181
