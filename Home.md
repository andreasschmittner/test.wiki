```mermaid
graph LR
    A[Raw ESM fields<br/>(3‑D, T, q, u, v …)] --> B[Pre‑process<br/>• Detrend<br/>• Normalise<br/>• Spherical‑harmonic transform]
    B --> C[Encoder<br/>ResNet‑style 1‑D Conv. blocks<br/>Latent vector (L = 1024)]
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

    style A fill:#E3F2FD,stroke:#1976D2,stroke-width:2px
    style B fill:#FFF9C4,stroke:#FBC02D,stroke-width:2px
    style C fill:#E1BEE7,stroke:#7B1FA2,stroke-width:2px
    style D fill:#C8E6C9,stroke:#388E3C,stroke-width:2px
    style D1 fill:#C8E6C9,stroke:#388E3C,stroke-dasharray: 5 5
    style D2 fill:#C8E6C9,stroke:#388E3C,stroke-dasharray: 5 5
    style E fill:#FFCCBC,stroke:#E64A19,stroke-width:2px
    style F fill:#BBDEFB,stroke:#0D47A1,stroke-width:2px
    style G fill:#F0F4C3,stroke:#AFB42B,stroke-dasharray: 4 4
    style H fill:#D7CCC8,stroke:#5D4037,stroke-dasharray: 4 4
```
