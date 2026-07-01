# Data

This project uses publicly available biological datasets and databases. To keep this repository lightweight and avoid redistributing external resources, the raw data files are **not included**.

## Transcriptomic Dataset

**Source:** Gene Expression Omnibus (GEO)

- **Accession:** GSE213001
- **URL:** https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE213001

Download the following files from GEO:

- Normalized expression matrix
- Series matrix
- Raw counts (optional)

## Reactome Pathways

Download the latest GMT pathway file from the official Reactome website:

https://reactome.org/download-data

## Other Resources

This pipeline also utilizes the following public resources:

- ChEMBL
- g:Profiler
- UniProt

Please place any downloaded datasets inside the `data/` directory before running the notebook.