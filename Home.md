```mermaid
graph LR
    A --> B[Pre‑process• Detrend• Normalise• Spherical‑harmonic transform]
    B --> C[Encoder<br/>ResNet‑style 1‑D Conv. blocks<br/>Latent vector (L eq 1024)]
    C --> D[Latent dynamics]
    D -->|Neural ODE| D1[Continuous‑time ODE integrator]
    D -->|Transformer| D2[Self‑attention (2 layers, 8 heads)]
    D1 --> D
    D2 --> D
    D --> E[Decoder<br/>Transposed Conv. → spectral coeffs → Inverse spherical harmonic<br/>Physical projection (mass, energy, non‑negativity)]
    E --> F[Emulated ESM output<br/>(gridded climate fields)]

    %% Optional uncertainty path
    D --> G[Monte‑Carlo Dropout / Latent noise]
    G --> D
    D --> H[Ensemble statistics<br/>Mean & variance]
    H --> F


```
