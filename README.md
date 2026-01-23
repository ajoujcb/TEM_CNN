# ML-assisted Engineering of Substrate-Specific β-Lactamases

Machine learning-assisted workflow for engineering substrate specificity in TEM β-lactamases.

## Overview

This repository contains code and data for engineering TEM-52 β-lactamase variants with altered substrate specificity using a CNN-based *in silico* negative filter.

![Workflow](docs/workflow.png)

## Key Features

- **CNN-based Negative Filter**: Predicts activity toward undesired substrate (AMP) from sequence
- **NGS Data Processing**: Pipeline for processing selection data from Illumina MiSeq
- **Enrichment Score Calculation**: Quantifies variant fitness under antibiotic selection

## Method

1. Construct a ~4×10⁸-member library by randomizing six active-site residues (Y105, N170, V216, A237, E240, R244)
2. Perform selection against undesired substrate (AMP) and train CNN model
3. Select library against target substrates (CAZ, CTX, CET)
4. Apply negative filter to identify orthogonal variants

## Results

Successfully engineered variants that:
- Hydrolyze target cephalosporins (CAZ, CTX, or CET)
- Show no detectable activity toward ampicillin (AMP)

## Requirements

```
python >= 3.8
tensorflow >= 2.3.0
keras >= 2.4.3
numpy
pandas
scikit-learn
```

## Usage

```python
# Load trained model
from model import load_negative_filter

model = load_negative_filter('models/amp_filter.h5')

# Predict AMP activity for a variant
# Input: 6 amino acids at positions [105, 170, 216, 237, 240, 244]
sequence = 'YNVAGR'  # TEM-52 wild-type
predicted_ES = model.predict(sequence)
```

## Data

- `data/amp_selection/`: NGS data from AMP selection rounds
- `data/caz_selection/`: NGS data from CAZ selection
- `data/ctx_selection/`: NGS data from CTX selection  
- `data/cet_selection/`: NGS data from CET selection

## Citation

```
Park YS*, Jeong CB*, Kim M, Kim D, Park D*, Yoo TH*. 
Machine learning-assisted engineering of substrate-specific β-lactamases.
```

## License

MIT License

## Contact

- Ye Seop Park (wizard309@ajou.ac.kr)
- Daechan Park (dpark@ajou.ac.kr)
- Tae Hyeon Yoo (taehyeonyoo@ajou.ac.kr)

Department of Molecular Science and Technology, Ajou University
