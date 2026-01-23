# ML-assisted Engineering of Substrate-Specific β-Lactamases

Machine learning-assisted workflow for engineering substrate specificity in TEM β-lactamases.

## Overview

This repository contains code and data for engineering TEM-52 β-lactamase variants with altered substrate specificity using a CNN-based *in silico* negative filter.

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

### 1. One-hot Encoding

```python
import numpy as np

def one_hot_encode_sequences(seq_list, seq_length=6, total_width=12):
    """One-hot encode 6-mer amino acid sequences for CNN input."""
    bases = ['F','L','I','M','V','S','P','T','A','Y','H','Q','N','K','D','E','C','W','R','G']
    base_dict = dict(zip(bases, range(20)))
    
    n = len(seq_list)
    X = np.zeros((n, 20, total_width, 1), dtype=np.float32)
    
    for i, seq in enumerate(seq_list):
        for b in range(len(seq)):
            X[i, base_dict[seq[b]], 3 + b, 0] = 1.0
    return X
```

### 2. Load Model & Predict

```python
import json
import tensorflow as tf
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Conv2D, Dense, Dropout, Flatten

def load_cnn_model(model_dir, model_prefix='model_Amp_100_AA_CountCutoff5'):
    """Load saved CNN model."""
    with open(f'{model_dir}/{model_prefix}_arch.json', 'r') as f:
        config = json.load(f)
    
    model = Sequential()
    for layer_config in config['config']['layers']:
        class_name = layer_config['class_name']
        params = layer_config['config']
        
        if class_name == 'Conv2D':
            if 'batch_input_shape' in params:
                model.add(Conv2D(params['filters'], params['kernel_size'],
                                 activation=params['activation'], 
                                 input_shape=params['batch_input_shape'][1:]))
            else:
                model.add(Conv2D(params['filters'], params['kernel_size'],
                                 activation=params['activation']))
        elif class_name == 'Dense':
            model.add(Dense(params['units'], activation=params['activation']))
        elif class_name == 'Dropout':
            model.add(Dropout(params['rate']))
        elif class_name == 'Flatten':
            model.add(Flatten())
    
    model.load_weights(f'{model_dir}/{model_prefix}_weights.h5')
    model.compile(loss='mean_squared_error', optimizer='adam')
    return model

# Example usage
model = load_cnn_model('models/')

# Predict ES_AMP for variants
# Input: 6 amino acids at positions [Y105, N170, V216, A237, E240, R244]
sequences = ['YNVAGR', 'WNVAMR', 'YNVAHR']  # TEM-52 WT and variants
X = one_hot_encode_sequences(sequences)
predictions = model.predict(X)

for seq, pred in zip(sequences, predictions.flatten()):
    status = 'AMP-active' if pred >= 2.0 else 'AMP-inactive'
    print(f'{seq}: ES_AMP = {pred:.2f} ({status})')
```

### 3. Output

```
YNVAGR: ES_AMP = 4.60 (AMP-active)
WNVAMR: ES_AMP = 6.07 (AMP-active)
YNVAHR: ES_AMP = 5.19 (AMP-active)
```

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
College of Advanced Bio-convergence Engineering, Ajou University
