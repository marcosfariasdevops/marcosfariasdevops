## What I build

```mermaid
flowchart LR
  subgraph tyba["📱 tyba · Kotlin Multiplatform"]
    T[tyba app] --> E[official extensions]
  end
  subgraph linux["🐧 Linux GUIs · Rust core"]
    K[kanata-gui]
    U[usbguard-gui]
  end
  subgraph personal["🎙️ Personal"]
    P[podcastificator]
  end
  subgraph tools["🛠️ Tooling"]
    S[claude-dev-skills]
  end
  S -. checks UI and packaging of .-> linux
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
