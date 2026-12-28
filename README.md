# Credit-Card-Fraud-Detection-using-Autoencoder

Unsupervised credit card fraud detection using autoencoders in TensorFlow/Keras.

> **Status: planned.** The folder structure is in place, but the source files are still empty. There is no working code and there are no results yet.

## Planned architecture

```mermaid
flowchart TB
    D["Card transactions"] --> P["Load, scale and split"]
    P --> T["Train on normal<br/>transactions only"]
    T --> A1["Vanilla<br/>autoencoder"]
    T --> A2["Sparse<br/>autoencoder"]
    T --> A3["Denoising<br/>autoencoder"]
    A1 --> E["Reconstruction error<br/>per transaction"]
    A2 --> E
    A3 --> E
    E --> Q{"Above the<br/>threshold?"}
    Q -->|"yes"| F["Flag as possible fraud"]
    Q -->|"no"| N["Treat as normal"]

    classDef own fill:#dbeafe,stroke:#2563eb,color:#0f172a
    classDef other fill:#f1f5f9,stroke:#64748b,color:#0f172a
    class P,T,A1,A2,A3,E,Q own
    class D,F,N other
```

The idea: an autoencoder trained only on normal transactions learns to rebuild them well. Fraud looks different, so it should rebuild badly and stand out by its error.

## Planned layout

| Path | Purpose |
| --- | --- |
| `src/data` | Load and preprocess the dataset |
| `src/models` | Vanilla, sparse, and denoising autoencoders |
| `src/training` | Training and evaluation |
| `src/utils/metrics.py` | Evaluation metrics |
| `src/visualization/plots.py` | Loss, reconstruction error, and ROC/PR plots |

[`structure.text`](structure.text) has the full planned tree.
