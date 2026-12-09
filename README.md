## What I build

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

**tyba** — [app](https://github.com/marcosfariasdevops/tyba) · [extensions](https://github.com/marcosfariasdevops/tyba-official-extensions)
One app to view many kinds of media, on desktop and mobile from a single Kotlin codebase. Sources come in as extensions; the official ones stick to self-hosted servers and public-domain content.

**Linux GUIs** — [kanata-gui](https://github.com/marcosfariasdevops/kanata-gui) · [usbguard-gui](https://github.com/marcosfariasdevops/usbguard-gui)
Great CLI tools deserve a friendly face. Each project has one Rust core and a native front-end per desktop (KDE with Kirigami, GNOME with libadwaita), so it feels at home wherever you run it.

**podcastificator** — [repo](https://github.com/marcosfariasdevops/podcastificator)
A personal project born from making a podcast: transcribe with Whisper, cut, order and render episodes with FFmpeg.

**claude-dev-skills** — [repo](https://github.com/marcosfariasdevops/claude-dev-skills)
The Claude Code skills I use on all of the above: KDE/GNOME/Material 3 compliance, Flatpak and native packaging, repo workflow.

## Toolbox

Rust · Kotlin Multiplatform · Python · C · Qt/Kirigami · GTK/libadwaita · Linux (Arch Linux, Fedora)
