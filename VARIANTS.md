# Diagram variants (preview only, delete before merging)

## 1. Vaporwave (current, without the title)
```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "ui-monospace, SFMono-Regular, Menlo, Consolas, monospace", "primaryTextColor": "#ffffff", "lineColor": "#05ffa1", "edgeLabelBackground": "#0d0221", "clusterBkg": "#0d0221", "clusterBorder": "#ff71ce"}}}%%
flowchart LR
  subgraph frame[" "]
    direction LR
    subgraph tyba["📱 tyba · Kotlin Multiplatform"]
      T[tyba app] --> E[official extensions]
    end
    subgraph linux["🐧 Linux GUIs · Rust core"]
      K[kanata-gui]
      U[usbguard-gui]
    end
    subgraph tools["🛠️ Tooling"]
      S[claude-dev-skills]
    end
    subgraph personal["🎙️ Personal"]
      P[podcastificator]
    end
    S -. checks UI and packaging of .-> linux
  end

  classDef g1 fill:#062a3a,stroke:#01cdfe,stroke-width:2px,color:#ffffff
  classDef g2 fill:#3a0a2e,stroke:#ff71ce,stroke-width:2px,color:#ffffff
  classDef g3 fill:#25103f,stroke:#b967ff,stroke-width:2px,color:#ffffff
  classDef g4 fill:#06301f,stroke:#05ffa1,stroke-width:2px,color:#ffffff
  class T,E g1
  class K,U g2
  class P g3
  class S g4

  style frame fill:#0d0221,stroke:#ff71ce,stroke-width:3px
  style tyba fill:#120830,stroke:#01cdfe,stroke-width:2px,color:#01cdfe
  style linux fill:#1f0630,stroke:#ff71ce,stroke-width:2px,color:#ff71ce
  style personal fill:#1a0a33,stroke:#b967ff,stroke-width:2px,color:#b967ff
  style tools fill:#08201f,stroke:#05ffa1,stroke-width:2px,color:#05ffa1
  linkStyle 0 stroke:#01cdfe,stroke-width:2px
  linkStyle 1 stroke:#05ffa1,stroke-width:2px
```

## 2. Sober (GitHub dark, one blue accent)
```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "-apple-system, Segoe UI, Helvetica, Arial, sans-serif", "primaryTextColor": "#e6edf3", "lineColor": "#58a6ff", "edgeLabelBackground": "#0d1117", "clusterBkg": "#0d1117", "clusterBorder": "#30363d"}}}%%
flowchart LR
  subgraph frame[" "]
    direction LR
    subgraph tyba["📱 tyba · Kotlin Multiplatform"]
      T[tyba app] --> E[official extensions]
    end
    subgraph linux["🐧 Linux GUIs · Rust core"]
      K[kanata-gui]
      U[usbguard-gui]
    end
    subgraph tools["🛠️ Tooling"]
      S[claude-dev-skills]
    end
    subgraph personal["🎙️ Personal"]
      P[podcastificator]
    end
    S -. checks UI and packaging of .-> linux
  end

  classDef g1 fill:#21262d,stroke:#8b949e,stroke-width:1px,color:#e6edf3
  classDef g2 fill:#21262d,stroke:#8b949e,stroke-width:1px,color:#e6edf3
  classDef g3 fill:#21262d,stroke:#8b949e,stroke-width:1px,color:#e6edf3
  classDef g4 fill:#1c2a3a,stroke:#58a6ff,stroke-width:1px,color:#e6edf3
  class T,E g1
  class K,U g2
  class P g3
  class S g4

  style frame fill:#0d1117,stroke:#30363d,stroke-width:1px
  style tyba fill:#161b22,stroke:#8b949e,stroke-width:1px,color:#c9d1d9
  style linux fill:#161b22,stroke:#8b949e,stroke-width:1px,color:#c9d1d9
  style personal fill:#161b22,stroke:#8b949e,stroke-width:1px,color:#c9d1d9
  style tools fill:#161b22,stroke:#58a6ff,stroke-width:1px,color:#c9d1d9
  linkStyle 0 stroke:#8b949e,stroke-width:2px
  linkStyle 1 stroke:#58a6ff,stroke-width:2px
```

## 3. Synthwave sunset (yellow, pink, orange, violet)
```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "ui-monospace, SFMono-Regular, Menlo, Consolas, monospace", "primaryTextColor": "#fff3e0", "lineColor": "#a74cff", "edgeLabelBackground": "#1b0b2e", "clusterBkg": "#1b0b2e", "clusterBorder": "#ff8c42"}}}%%
flowchart LR
  subgraph frame[" "]
    direction LR
    subgraph tyba["📱 tyba · Kotlin Multiplatform"]
      T[tyba app] --> E[official extensions]
    end
    subgraph linux["🐧 Linux GUIs · Rust core"]
      K[kanata-gui]
      U[usbguard-gui]
    end
    subgraph tools["🛠️ Tooling"]
      S[claude-dev-skills]
    end
    subgraph personal["🎙️ Personal"]
      P[podcastificator]
    end
    S -. checks UI and packaging of .-> linux
  end

  classDef g1 fill:#3a2a05,stroke:#ffd319,stroke-width:2px,color:#fff3e0
  classDef g2 fill:#3d0a24,stroke:#ff2e88,stroke-width:2px,color:#fff3e0
  classDef g3 fill:#3d1f0a,stroke:#ff8c42,stroke-width:2px,color:#fff3e0
  classDef g4 fill:#2a0f45,stroke:#a74cff,stroke-width:2px,color:#fff3e0
  class T,E g1
  class K,U g2
  class P g3
  class S g4

  style frame fill:#1b0b2e,stroke:#ff8c42,stroke-width:3px
  style tyba fill:#241032,stroke:#ffd319,stroke-width:2px,color:#ffd319
  style linux fill:#2a0b30,stroke:#ff2e88,stroke-width:2px,color:#ff2e88
  style personal fill:#2a1228,stroke:#ff8c42,stroke-width:2px,color:#ff8c42
  style tools fill:#220c3a,stroke:#a74cff,stroke-width:2px,color:#a74cff
  linkStyle 0 stroke:#ffd319,stroke-width:2px
  linkStyle 1 stroke:#a74cff,stroke-width:2px
```

## 4. Retro terminal (green and amber phosphor)
```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "ui-monospace, SFMono-Regular, Menlo, Consolas, monospace", "primaryTextColor": "#b9ffcc", "lineColor": "#ffb000", "edgeLabelBackground": "#000000", "clusterBkg": "#000000", "clusterBorder": "#33ff66"}}}%%
flowchart LR
  subgraph frame[" "]
    direction LR
    subgraph tyba["📱 tyba · Kotlin Multiplatform"]
      T[tyba app] --> E[official extensions]
    end
    subgraph linux["🐧 Linux GUIs · Rust core"]
      K[kanata-gui]
      U[usbguard-gui]
    end
    subgraph tools["🛠️ Tooling"]
      S[claude-dev-skills]
    end
    subgraph personal["🎙️ Personal"]
      P[podcastificator]
    end
    S -. checks UI and packaging of .-> linux
  end

  classDef g1 fill:#001a08,stroke:#33ff66,stroke-width:1px,color:#b9ffcc
  classDef g2 fill:#001a08,stroke:#33ff66,stroke-width:1px,color:#b9ffcc
  classDef g3 fill:#1a1200,stroke:#ffb000,stroke-width:1px,color:#b9ffcc
  classDef g4 fill:#1a1200,stroke:#ffb000,stroke-width:1px,color:#b9ffcc
  class T,E g1
  class K,U g2
  class P g3
  class S g4

  style frame fill:#000000,stroke:#33ff66,stroke-width:2px
  style tyba fill:#050f07,stroke:#33ff66,stroke-width:1px,color:#33ff66
  style linux fill:#050f07,stroke:#33ff66,stroke-width:1px,color:#33ff66
  style personal fill:#0f0b02,stroke:#ffb000,stroke-width:1px,color:#ffb000
  style tools fill:#0f0b02,stroke:#ffb000,stroke-width:1px,color:#ffb000
  linkStyle 0 stroke:#33ff66,stroke-width:2px
  linkStyle 1 stroke:#ffb000,stroke-width:2px
```
