# Affinity Vertical

Created by lbvoros@gmail.com for [space](https://mantisdev.csail.mit.edu/space/eebd3c20-033e-47c6-96f6-cbb5de5d8bcb/)

## Description

This code snippet contains a PyTorch implementation for building neural network models focused on drug-target affinity prediction and molecular reconstruction. It includes various distance metrics (cosine, Euclidean) and model architectures (Logistic Activation, DeeperProjector, Improved Morgan Reconstruction, CrossAttentionBlock) designed to optimize feature extraction and coordinate mapping for drug and target embeddings.

The `SimpleCoembedding` model integrates these architectures to process drug and target data, utilize cross-attention for enhanced feature interaction, and produce affinity outputs. The model is trained using a combined loss of reconstruction and embedding loss, facilitating the generation of molecular fingerprints from drug representations.

The code also handles data preparation, including converting SMILES strings into Morgan fingerprints, and sets up batching for efficient processing of affinity predictions. Additionally, a user interface component is defined in React for visual exploration of molecular data and affinities. The code is structured for extensibility and rigorous evaluation, making it suitable for applications in cheminformatics and drug discovery.

### Note
notebook.ipynb isn't a valid ipynb. We append the extension for GitHub rendering purposes.